# How Concord handles shared content and settings

A photo, a status update and a private message take different paths through Concord.
The file type, audience and purpose determine what the service can see.
The [system map](architecture.md) shows the boundaries between the clients and services. The [data model](architecture-data-model.md) shows their records.

## What happens to a photo

Desktop prepares a chat attachment before it encrypts and uploads the file.
It identifies image formats from their bytes. Renaming a JPEG does not change how Desktop processes it.
If a recognized image fails validation, the upload stops. The client also rejects a supported image type with unrecognized bytes.

An unsupported file can pass through without metadata removal. This includes video. [Attachment image parser](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/utils/ui/imageMetadata/index.ts)

| Chat attachment format | What Desktop changes | What the recipient gets |
| --- | --- | --- |
| JPEG | Removes identifying EXIF fields, XMP, IPTC and comments | The image retains orientation and the ICC color profile. |
| PNG and animated PNG | Removes EXIF, arbitrary text and the modification time | Color and animation chunks remain. |
| GIF | Drops comments, plain text and application extensions other than the supported loop extension | Animation timing and loop behavior remain. |
| WebP | Removes EXIF and XMP chunks and updates the container flags and size | Image and animation data remain. |
| HEIC, HEIF and AVIF | Clears metadata bytes and their lengths | Image data keeps its original offsets. |
| TIFF | Rebuilds the first image directory and copies its pixel data | The first page retains its orientation. Additional pages do not survive. |
| BMP | Recognizes the format and makes no metadata change | The original bytes remain. |

Each format has its own tests and parser. The same filename extension can cover several encodings.
Metadata removal also cannot hide a street sign or other identifying information in the picture itself. [Desktop format handlers](https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/renderer/utils/ui/imageMetadata)

A profile upload follows a different path. The server reads and re-encodes avatars, banners and icons.
Feedback screenshots use a separate server-readable upload purpose. The feedback service stages processed bytes before it attaches a screenshot to a report.

It expires abandoned pending uploads and tracks files that still need cleanup. Chat attachments bypass these server-side image processors. [Image processing](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/media/processing.go) · [Feedback screenshot lifecycle](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/feedbackscreenshots)

## What follows a user across devices

Desktop encrypts preferences, saved GIFs and friend organization before sending them to the control plane.
Each document has a version. When another device sees a change, it can fetch and decrypt the new document.

These ordinary saves use the latest write. They do not merge two concurrent edits to the same document. [Desktop sync services](https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/renderer/services/system) · [Encrypted document transport](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/e2eeBlobTransport.ts)

A password change also changes the key for password-derived preferences. Desktop reads each stored document and its version first.
The server checks the expected versions when it commits the password and wrapped keys. A version conflict cancels the transaction.

The client stops old sync work across account switches. An old session must never restore its settings into the next account. [Password change and sync](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/users) · [Desktop preference sync](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/preferencesSync.ts)

### Custom Status exceptions

Suppose you share a status with friends but exclude a group you organized on Desktop.
Desktop expands the group into individual account IDs when you save. The service stores the encrypted organization preference and the individual exclusions together.

It reads the status text and excluded account IDs to make delivery decisions. The group name, color and organization stay in the encrypted preference.
Edits to the visibility rules affect both live delivery and the next connection. [Exception sync](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/presenceOverrideSync.ts) · [Server exception handling](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/users/presence_overrides.go)

An excluded viewer who previously saw the status receives a clear event. A newly eligible viewer can receive the current status.
If recovery replaces keys and loses the exception document, the service turns off Custom Status and erases its old content.
This prevents a later visibility change from publishing the old status to a wider audience. [Presence policy](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/presence) · [Delivery and cleanup](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/richpresence.go)

```mermaid
sequenceDiagram
    participant U as Status owner
    participant C as Control plane
    participant V as Former viewer
    U->>U: Expand selected group into account IDs
    U->>C: Save encrypted preference and excluded account IDs
    C->>C: Commit both forms and the new version
    C-->>V: Clear previously visible status
    V->>C: Reconnect later
    C->>C: Check current tier and exclusions
    Note over C,V: Snapshot omits this status
```

### Live activity and Activity History

The master Rich Presence switch controls disclosure. Turning it off keeps the saved category choices.
Server Voice and Private Call have separate audience and detail settings. The server checks the audience again on reconnect.

With detail off, the voice payload can carry server and channel IDs and a start time.
The limited private-call payload can carry call type and a start time. It omits the names of other participants.
Each device negotiates live activity support on its WebSocket connection. [Audience policy](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/presence/policy.go) · [Fields by category](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/presence/minimize.go)

Activity History requires separate consent. The service reads and stores this history for the account that enabled it.
The signed-in user can choose retention or disable and delete the history. Reads remove expired entries before returning results.

The database has several category names. Currently only the Custom Status recorder stores a typed payload.
Pending privacy changes can suppress a sender's status until the service reconciles delivery. [History routes](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/presencehistory/handler.go) · [Recorder and retention](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/presencehistory)

## What changes a conversation

| Action | Effect on other participants |
| --- | --- |
| Hide a DM | Removes it from your conversation list. Your peer can still see their conversation and history. Later eligible activity can return the conversation to your list. |
| Clear a DM | Hides history through your cutoff, including your own messages. A peer retains their own view. |
| Pin a message | A DM participant can pin a visible message. A server channel requires the Pin Messages permission. Eligible readers see the pin and still need a key to read the text. |
| React to a message | The service tracks the emoji, message and reacting account. Repeating the same reaction from one account does not add a second copy. |
| Expire a message | The retention rule controls shared expiry. A rule that keeps pins holds the original deadline separately while the pin remains. |

The cleanup worker compares the clear cutoff for every current DM participant.
If one participant still sees the old history, another participant's clear cannot remove those shared records.
After all current participants clear, the earliest common cutoff limits which messages the worker can reclaim. [DM visibility](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/dm/visibility.go) · [Common cutoff](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/dmvisibility/clear_watermark.go)

Pins and reactions carry readable metadata next to encrypted text. A pinned view decrypts the message on the client.
If the account changes while a batch decrypts, Desktop discards the old result. [Pinning](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/messages/pinning.go) · [Reactions](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/messages/reactions.go) · [Message expiry](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/expiration)

### When a member needs a new key

Each channel or DM has a current key version, called an epoch. A reader needs a wrapped key for the message's epoch.
Joining a group can require key delivery. Removing access requires the server to issue a successor epoch for the affected context.

```mermaid
sequenceDiagram
    participant M as Eligible member
    participant C as Control plane
    participant R as Recipient
    R->>C: Request access to a conversation key
    C->>C: Check eligibility and record a pending request
    C-->>M: Notify key holder
    M->>M: Wrap conversation key for recipient
    M->>C: Submit wrapped copy and recipient key version
    C-->>R: Key available
    R->>C: Fetch wrapped copy for this epoch
    R->>R: Unwrap and decrypt locally
    Note over M,C: Later, a member loses access
    C->>C: Revoke old epoch and record successor
    C-->>M: Issue new epoch
    M->>M: Generate successor key
    M->>C: Submit wrapped copies for remaining recipients
```

A large group can need several distribution requests. The first batch establishes the key fingerprint for that epoch.
Later batches must use the same fingerprint. The server also checks the recipient's public-key version before accepting a wrapped copy.

These checks prevent inconsistent batches and delivery against a stale public key. They do not erase keys already on a former member's device. [Channel key handlers](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/channels/handlers.go) · [DM rotation](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/channels/dm_rotation.go) · [Revocation](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/keyrotation/rotator.go)

### GIF search and saved GIFs

The GIF picker asks the control plane for search results. The configured Klipy integration sends the search terms to the provider.
Desktop rewrites supported provider media URLs to use the control plane's proxy. The proxy checks each destination before it fetches the bytes.

The provider credential stays on the server. A saved GIF collection syncs as an encrypted document. [GIF proxy](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/klipy/handlers.go) · [Desktop GIF picker](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/messaging/gifProvider/klipyClient.ts) · [Saved GIF sync](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/savedGifsSync.ts)

```mermaid
sequenceDiagram
    participant D as Desktop GIF picker
    participant C as Control plane
    participant K as Klipy
    D->>C: Search for a term
    C->>K: Submit query with configured provider credential
    K-->>C: Results with media URLs
    C-->>D: Search results
    D->>D: Rewrite eligible media URL for the proxy
    D->>C: Request media from the proxy
    C->>C: Validate destination and any redirects
    C->>K: Fetch approved media
    K-->>C: Media bytes
    C-->>D: Display media
```

## When a moderator changes a call

A moderator can change a persistent server policy or request an action on a participant's current call.
The control plane checks authority and records the command in a PostgreSQL outbox. An outbox holds committed work until a worker publishes it.
Persistent changes commit the policy and the command together. A full queue refuses the change before commit. [Voice handlers](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/voice/handlers.go) · [Command outbox](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/voicecommand/outbox.go)

| Signal | What it establishes |
| --- | --- |
| HTTP 200 with a queued enforcement status | The service saved the persistent change and accepted work for delivery. |
| HTTP 202 for a transient action | The service accepted an action for the identified media session. |
| Broker publication | The ordered command reached the durable stream. A media consumer still has to apply it. |
| Consumer acknowledgement | The authoritative media effects and required server event sends finished. Individual devices can receive those events later. |

The worker retries an unfinished publication after a restart. The media consumer checks the target session before it changes a participant's transport.
A delayed command for an older session must not disconnect its replacement. Clearing a server mute also respects the participant's own mute choice.
A queued response can therefore reach the moderator before the call changes. [Voice command delivery](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/voicecommand) · [Media dispatcher](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/voiceCommandDispatcher.ts)

## What an operator can do in a browser

The control plane serves the Admin Portal when the deployment enables it.
Administrators enroll a hardware key and use a separate administrator identity and session. A community role cannot open this operational workspace.

The portal reads health and aggregate metrics through the admin API. The optional metrics collector uses a fixed catalog of scalar measurements.
Operators can inspect trends without a room list, message log or free-text Docker labels in those samples. [Portal design](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0031-admin-portal-frontend.md) · [Metric catalog](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/opsmetrics/catalog.go)

On self-hosted systems, the Server workspace can show host status and permitted actions when the host agent is available.
The agent accepts fixed operations for start, stop, restart, backup, restore and update.
It requires an action-specific hardware-key confirmation for host changes, checks the request and admits one job at a time.
The portal receives a job ID and polls for completion. Starting a backup does not establish that a restore succeeded. [Server workspace](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/ServerWorkspace.tsx) · [Job admission](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/hostagent/jobs.go)

The setup wizard runs separately, before a configured server exists. It talks to the host agent for preflight and setup.
Appliance-managed systems direct lifecycle changes to the appliance interface. Public release guidance identifies which install and update procedures have acceptance evidence. [Host-agent guide](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md) · [Release guidance](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-quickstart.md)
