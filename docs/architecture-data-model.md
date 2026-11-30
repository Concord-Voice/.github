# How Concord stores application data

PostgreSQL holds accounts, access rules, encrypted messages and the records that point to uploaded files.
An object store holds the file bytes.
Redis supports short-lived coordination. The media plane forwards live media.

The diagrams show selected relationships in the public server source.
For the complete schema, read the migrations in order. [Server migrations](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/migrations)

## Accounts and access

A server is a community. Its members can have different roles in each community they join.
A channel belongs to one server. A direct conversation has its own participant list.

```mermaid
erDiagram
    users ||--o| user_keys : has
    users ||--o{ public_keys : publishes
    users ||--o{ refresh_tokens : holds
    users ||--o| user_mfa_totp : enrolls
    users ||--o{ user_mfa_webauthn : registers
    users ||--o{ server_members : joins
    servers ||--o{ server_members : admits
    servers ||--o{ channels : contains
    servers ||--o{ roles : defines
    server_members ||--o{ member_roles : receives
    roles ||--o{ member_roles : grants
    channels ||--o{ channel_permission_overrides : scopes
    servers ||--o{ channel_groups : organizes
    channel_groups ||--o{ category_permission_overrides : scopes
```

The membership key contains both the server ID and the user ID.
An assignment joins that membership to a role in the same server.
The control plane checks role permissions and applicable overrides before it grants access.
The channel override catalog limits which permissions apply to a text or voice channel. [Role assignments](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000144_member_roles_server_composite_fk.up.sql) · [Override catalog](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000209_channel_override_catalog.up.sql) · [Permission checks](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/rbac)

A public key identifies key material clients can use to wrap a conversation key.
The account key record holds a wrapped private key and derivation parameters.
Device recovery records bind a request to the account, server origin and protocol transcript.

The separate account authority has its own store and migrations. [Device recovery protocol](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/devicerecovery) · [Account authority store](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/authority/store) · [Account authentication and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0046-account-authentication-and-recovery.md)

Refresh tokens rotate. The schema records their hashes, expiry, revocation and predecessor.
Login families group sessions so the server can track a revocation across related session IDs.
The login-family migration includes its own rollout state. [Refresh-token lineage](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000100_add_refresh_token_predecessor.up.sql) · [Login families](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000194_add_login_family_authority.up.sql)

## Messages, files and visibility

```mermaid
erDiagram
    channels ||--o{ messages : contains
    messages ||--o{ message_reactions : receives
    messages ||--o{ message_attachments : links
    media_files ||--o{ message_attachments : supplies
    dm_conversations ||--o{ dm_participants : admits
    users ||--o{ dm_participants : joins
    dm_conversations ||--o{ dm_messages : contains
    dm_messages ||--o{ dm_message_reactions : receives
    dm_messages ||--o{ dm_message_attachments : links
    media_files ||--o{ dm_message_attachments : supplies
    dm_conversations ||--o{ dm_message_hidden_ranges : scopes
```

| Record | What the application stores |
| --- | --- |
| User message | Ciphertext and a positive key version. Delivery also needs the conversation or channel ID, sender, message ID and time. |
| System event | The server writes typed call and expiration events with structured metadata. These rows have different content rules from user messages. |
| Attachment | The link table orders the files for a message. A media row identifies the conversation context, storage key, access tier and storage backend. |
| Profile image | The service decodes and re-encodes these server-readable images. The service can remove embedded camera metadata. |
| Feedback screenshot | A separate ledger tracks pending and retained screenshots. The upload is server-readable. Anyone with its public media URL can retrieve an available screenshot. |
| Message ID reservation | The database reserves IDs across channel and direct messages. The reservation survives when someone deletes the message. The database enforces limits on new reservations. |

The control plane resolves the object store from each media row when it reads or deletes a file.
Changing the destination for new objects does not move existing files.

Nullable format columns let older messages keep their original format. Clients can enable new writers after the schema changes. [Storage lookup](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/media/backend_store.go) · [Screenshot lifecycle](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/feedbackscreenshots) · [Format metadata](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000201_e2ee_format_metadata.up.sql) · [Reservation limits](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000208_bound_message_id_reservation_growth.up.sql)

A participant can hide a direct conversation or clear their own view of its history.
Hiding the conversation changes its place in that person's conversation list.
Clearing history records a cutoff for that participant.
The service can reclaim a cleared range once every current participant has cleared it.
Conversation retirement handles key removal. [Visibility rules](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/dmvisibility) · [Clear-history cleanup](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/purge/clear_reap.go)

Channels and direct conversations can have an expiration window.
The server stamps each affected message with its expiry time.
When a timer keeps pinned messages, the row retains its original deadline separately while the pin holds.
This lets the expiry worker use the same index for all eligible messages. [Pin-aware expiry](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000168_pin_aware_message_expiry.up.sql) · [Timer behavior](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/expiration)

## Conversation keys and rotation

```mermaid
erDiagram
    channels ||--o{ channel_keys : distributes
    channels ||--o{ pending_key_requests : queues
    channels ||--o{ key_revocations : rotates
    channels ||--o| channel_initial_key_distributions : initializes
    dm_conversations ||--o{ dm_channel_keys : distributes
    dm_conversations ||--o{ dm_pending_key_requests : queues
    dm_conversations ||--o{ dm_key_revocations : rotates
```

Each key row names the recipient and the key version. It holds the wrapped key.
If a recipient lacks a key, the control plane can record a pending request.
An eligible client wraps the key for that recipient. The control plane relays the result.

Each rotation record links the revoked key version to its successor.
The service checks the epoch before it accepts a write.
A marker identifies who can finish the first distribution for a new channel.
Read the protocol decision for the distinction between account credentials, key custody and message-format guarantees. [Initial distribution](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000102_add_channel_initial_key_distributions.up.sql) · [Rotation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/keyrotation) · [Credential and encryption domains](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0051-nonmedia-e2ee-context-and-credential-domains.md)

## Other persistent state

| Area | What survives a restart | Implementation |
| --- | --- | --- |
| Voice | Participant records, admission IDs and moderation commands. An outbox records work for delivery after the database commits. | [Voice command transport](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/voicecommand) |
| DM blocks | Reconciliation records and voice ejection records. Workers retry unfinished work. | [Block reconciliation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/dmblock) |
| Presence | User visibility choices, audience overrides and optional activity history. The history service handles stored entries separately from live presence. | [Presence history](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/presencehistory) |
| Subscriptions | Where billing is active, plan and seat records connect entitlements to purchases. Outboxes track work such as billing erasure. | [Billing](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/billing) · [Entitlements](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/entitlements) |
| Metrics | The collector writes samples and rollups to dedicated tables. The admin portal reads aggregate operational data. | [Metrics collection](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/opsmetrics) |

[Return to the architecture guide](architecture.md)
