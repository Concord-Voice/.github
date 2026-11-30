# Concord Voice architecture

A desktop client records a voice frame, encrypts it and sends it to the media plane. The media plane selects recipients and forwards the frame. A separate control plane decides who can join the room. The same division applies to chat. Clients encrypt the text. The control plane owns membership, storage and delivery.

This guide describes the public design across repositories. It distinguishes the implementation on `main` from release availability. Use the narrower guides for [server operation][server-guide], [desktop design][desktop-guide] and [mobile design][mobile-guide].

## System map

```mermaid
flowchart LR
    D[Desktop] -->|HTTPS and WebSocket| CP[Go control plane]
    M[Mobile DM client] -->|HTTPS and WebSocket| CP
    A[Admin Portal] -->|HTTPS and admin session| CP
    D -->|Socket.IO and WebRTC| MP[mediasoup media plane]
    D -->|Restricted network| TR[coturn]
    TR -->|Relay| MP
    MP -->|Room authorization| CP
    CP --> PG[(PostgreSQL)]
    CP --> RD[(Redis)]
    MP --> RD
    CP <--> BUS[NATS and JetStream]
    MP <--> BUS
    CP --> S3[(Object storage)]
```

| Component | What it owns | Source |
| --- | --- | --- |
| Desktop | Electron shell, connection profiles, renderer, encrypted chat, call controls and media transforms | [Desktop source][desktop-src] |
| Mobile | React Native screens, account session, existing DM conversations and native cryptography | [Mobile source][mobile-src] |
| Control plane | REST, WebSocket, identity, memberships, policy, message envelopes, key distribution and storage access | [Route registration][router] |
| Media plane | Socket.IO signaling, media workers, room admission, transports and media policy | [Media service][mp-src] |
| PostgreSQL | Durable identities, grants, keys wrapped for recipients, ciphertext, audit records and work queues | [Schema migrations][migrations] |
| Redis | Presence, temporary admission and call state, sessions, limits and permission caches | [Service configuration][compose] |
| NATS | Events between services. JetStream supplies the durable voice command stream. | [Voice publisher][vcmd] · [Media subscriber][mp-nats] |
| Object storage | Encrypted attachments and server-readable profile media. PostgreSQL records which backend owns each object. | [Storage registry][storage] |
| coturn | TURN relay for clients whose network cannot reach the media server directly | [Compose services][compose] |
| Admin Portal | Browser UI for platform administrators. The control plane serves its built assets at `/admin/`. | [Portal source][admin-ui] · [Portal design][admin-adr] |

The Go service uses Gin for HTTP and its own hub for WebSocket events. The Node.js media service uses Socket.IO for signaling and mediasoup workers for RTP. The control plane and media plane each connect to Redis and NATS. PostgreSQL remains the authority for grants and membership. A media worker handles packets. It does not write messages or decide which accounts hold a grant.

## Clients and service discovery

### Connecting to a server

A desktop BaseWindow hosts CVNet and approved self-hosted connections. Each connection has a WebContentsView and a service identity. The shell supports up to four live views. An independent Electron session isolates each self-hosted connection's cookies, cache and local UI storage. The main process associates saved credentials, encryption material and the machine identity with the selected service.

Before sign-in, the main process probes the proposed origin without credentials. A remote server requires HTTPS and a certificate that the client trusts. The shell validates discovery before it grants the connection access to service-specific storage. A restored connection must still appear in the approvals file. A stale renderer cannot use one connection's privileges in another. [Connection design][connections] · [Connection isolation][isolation]

| Discovery request | What the client learns |
| --- | --- |
| `GET /api/v1/server/capabilities` | Instance type, server version, supported sign-in methods, entitlement mode, encryption policy and upload capabilities |
| `GET /api/v1/client/config` | Minimum client version, GIF availability, media endpoint, TURN configuration and optional renderer update stream |
| Authenticated REST or WebSocket | The client declares its platform and version. The server can enforce a separate minimum for desktop, iOS or Android. |

The version declaration controls compatibility. Attestation has a separate verification path. Self-hosted mode offers password sign-in and the unlocked entitlement set. Managed instances can offer configured Google or Apple sign-in. The server capability contract defines the advertised methods and the limits of each mode. [Capabilities][caps] · [Client configuration][client-config]

### Desktop process boundaries

The main process owns windows, service sessions, OS integration, secure storage and binary updates. The renderer owns navigation, chat, local search, voice controls and media transforms. The service views use a sandbox and context isolation, with Node integration disabled. A preload bridge exposes named operations. Main-process handlers check the sender before granting access to privileged operations. [Window settings][windows] · [Preload bridge][preload] · [Main-process IPC][ipc]

Each service renderer holds its active access token. With **Remember Me**, the main process protects saved refresh and encryption material through the OS storage facility. Without it, that material stays in main-process memory for the session. Credential changes and account switches invalidate old work. In particular, a delayed response from an earlier sign-in must not replace a later account's credentials. [Token manager][tokens-client] · [Secure storage][secure-storage]

Microphone, camera and display capture follow a lease tied to the active service connection. The shell arbitrates capture across views. Native application-audio capture uses an Electron utility process on supported systems. Its control port connects to the main process. Its sample port connects to preload, which validates audio blocks before passing them to the renderer. The renderer constructs an audio track. OS support and permission determine whether the picker offers application audio for a source. [Capture lease][capture] · [Process-audio design][audio]

### Renderer and binary updates

Self-hosted views always load the desktop app's bundled renderer through `app://`. A self-hosted endpoint cannot select remote renderer code. For CVNet, discovery can advertise a compatible remote renderer and its IPC contract. The shell checks the contract before loading an update. The desktop cache verifies its manifest and file contents. Relative asset paths keep an installed renderer independent of the URL that originally served it. [Renderer loader][spa] · [Cache verification][spa-cache] · [Discovery fields][client-config]

A binary update replaces the shell itself. Packaged clients fetch update manifests from the Desktop repository’s GitHub Releases feed. The updater waits for a download request. It checks the package under the platform's signing policy before installation. The Windows path checks Authenticode and publisher identity. The Linux path verifies the signed artifact. Update-safety checks protect active work during installation. A renderer update cannot add a privileged operation to an older shell. [Update endpoint][endpoint] · [Binary updater][updater] · [Release guide][desktop-release]

### Mobile application

Mobile uses a React Native shell and native cryptography on iOS and Android. A signed-in user can read and reply in existing DMs. The client loads recent history, unwraps the required key epochs and merges live messages as they arrive. A row that fails decryption stays visible with an error. If the newest row is unreadable, the client withholds the read receipt. Code-based MFA protects sign-in. Biometrics unlock the local identity key when resuming a saved session. Mobile can unlock Argon2id accounts and reports an error for older key derivation formats. [Application shell][mobile-app] · [Conversation state][mobile-conv] · [Session state][mobile-session]

Native code holds private key material and returns handles to JavaScript. JavaScript selects operations and recipients, so it remains inside the trust boundary. Native attachment downloads and decryption write to the app's cache. Sign-out clears the cache. A user gesture opens the system share or save flow. iOS offers file preview through QuickLook. Android uses a system picker to save a file. [Mobile technical overview][mobile-readme] · [iOS crypto][mobile-ios] · [Android implementation][mobile-android]

The mobile client declares its platform and uses the fixed socket origin `app://concord-mobile`. A server must allow that origin to admit the socket. iOS supports App Attest on eligible physical devices. Android sends platform and version information, without an equivalent attestation implementation. Mobile remains in development. Servers and Alerts are placeholders. Mobile calls, starting a new DM and attachment upload are outside the current UI. A dropped DM socket requires reopening the conversation. [Mobile capabilities and limits][mobile-readme]

## Identity, permissions and recovery

### Authentication and sessions

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Control plane
    participant DB as PostgreSQL
    participant H as WebSocket hub
    C->>A: Discover instance and authentication methods
    C->>A: Submit credentials
    opt Additional factor required
        A-->>C: MFA challenge
        C->>A: Complete challenge
    end
    A->>DB: Create refresh session
    A-->>C: Access JWT and opaque refresh token
    C->>A: Request single-use WebSocket ticket
    C->>H: Upgrade using ticket
    H-->>C: Authorized events and initial state
```

The control plane verifies credentials and account state before it mints a session. An access JWT authorizes API requests for up to 15 minutes. The longer-lived refresh token is random. The database holds its hash. The API can return the refresh token and set an HttpOnly cookie. Desktop and Mobile submit the token in the refresh header. Refresh rotates the token. The service tracks the session family and credential generation across rotations. Revocation reaches REST, WebSocket and voice admission. A lost refresh response can leave the client holding the token it just rotated. For 30 seconds, the service can recover that session through its live successor. The request must match every recorded client signal, with at least one signal present. The service also checks the session family and account state. Revoking the family prevents this recovery. [Refresh handler][refresh] · [Grace recovery checks][grace] [Token implementation][tokens] · [Session-family checks][login-family] · [Credential generation][cred-epoch]

The API supports verified registration, TOTP, WebAuthn and backup codes. Configuration and enrollment determine which methods a particular account can use. A backup code is single-use. A password or MFA step-up can authorize a specific sensitive operation. Managed SSO first establishes the provider identity. Link and MFA challenges bind the continuation to the original account and operation. Self-hosted mode suppresses provider sign-in and retains password login. [MFA][mfa] · [Account policy][auth-adr] · [Deployment policy][caps]

A short-lived ticket authorizes the application WebSocket at `/api/v1/ws`. The hub consumes the ticket and checks the account, session and applicable attestation policy. The media socket has a separate admission path. A successful WebSocket upgrade alone does not admit the user to a voice room. [WebSocket handler][ws-handler] · [Media authentication][mp-auth]

### Permission decisions

A server membership links one user to one community. Roles grant permissions within that server. Channel overrides adjust the effective permissions for that channel. The control plane calculates the effective set before it authorizes reads, sends, joins or moderation. A client's visible controls do not grant authority. The same check applies when a client returns after a disconnect. [Permission resolver][rbac] · [Channel handlers][channels] · [Membership handlers][members]

DM membership and block relationships use separate checks. Removing a participant affects future message delivery, key distribution and call admission. Durable cleanup lets the service finish a block or revocation after a restart. Checks on the current login and credential generation prevent older sessions from reactivating revoked access. [DM service][dm] · [Block reconciliation][dmblock]

### Community, invitations and personal settings

A server groups channels, roles and members. An invite opens a path to membership. A friend code starts a relationship between accounts. Neither grants access to an unrelated channel or DM. Friend requests, blocks and DM privacy settings affect who can contact a user. Joining a community also starts any required key delivery. It does not immediately give the new device a usable key for every channel. [Invites][invites] · [Friends][friends] · [Membership][members]

A server owner can delegate roles and transfer ownership. The service checks the acting membership and role hierarchy when it changes a grant. It updates affected reads and voice permissions after the change. An ordinary server owner and a platform administrator hold different credentials. Notification choices affect which events a client presents. They do not change the membership check on the data behind a notification. [Ownership transfers][transfer] · [Channel permissions][rbac] · [Notifications][notifications]

### Key custody and access recovery

Clients generate an account encryption key pair and use RSA-OAEP to wrap conversation keys for eligible recipients. New accounts use Argon2id to derive key material from the account password. The desktop engine retains PBKDF2 support for legacy accounts. The client protects its account private key before storing the wrapped copy. The control plane serves the public-key directory and the wrapped copies. It never needs a plaintext conversation key to relay normal chat. [Encryption design][always] · [Client encryption engine][e2ee-engine]

A passive copy of message storage contains ciphertext. An active service controls membership and supplies directory responses. The existing password protocol also sends the sign-in password to the service. These boundaries matter when interpreting claims about operator access. The proposed credential separation and new non-media envelope design require a separate rollout. Reader code, test vectors and format columns do not activate new writers. [Public threat model][threat] · [Non-media protocol proposal][credential-domains]

The separate account-authority binary has its own database and signing boundary. The optional deployment overlay provisions that service independently. It does not replace the normal control-plane login path. Availability of that overlay alone establishes neither a trusted client directory nor a deployed authority. [Authority implementation][authority] · [Authority overlay][authority-compose]

Trusted-device recovery transfers existing account-key material from a signed-in device to the requesting device. Each device derives a fingerprint from the same context and ephemeral keys. The user compares the fingerprints. The responder confirms before it wraps the material. The requester confirms before it imports it. A rejected or expired request cannot complete. An ordinary email reset and recovery with an existing trusted device have different effects on encrypted history. Getting access to an account does not itself recreate a lost key. [Recovery protocol][recovery] · [Recovery state store][device-recovery]

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Offered: Responder publishes ephemeral key
    Offered --> Approved: Responder confirms fingerprint
    Approved --> Complete: Requester confirms and imports
    Pending --> Rejected
    Offered --> Rejected
    Pending --> Expired
    Offered --> Expired
    Approved --> Expired
```

## Messages, files and user data

### Channel and DM delivery

```mermaid
sequenceDiagram
    participant S as Sender
    participant C as Control plane
    participant DB as PostgreSQL
    participant R as Recipient
    S->>S: Encrypt text under current conversation key
    S->>C: Send ciphertext and key version
    C->>C: Validate envelope, access and epoch
    C->>DB: Commit message and associated metadata
    C-->>R: Deliver event to authorized subscribers
    R->>R: Check event and decrypt locally
    R->>R: Publish if the conversation and session still match
```

Channels and DMs have different membership and history tables. Both require encrypted user-authored text. The server validates envelope shape, size and key version. It rejects writes under a revoked epoch. Server-generated call and expiration events use distinct event types. The service owns those event types and their structured fields. It also handles pinning, reactions and read state. A pinned encrypted message still requires the reader's key. [Message handlers][messages] · [Socket message handlers][ws-msg] · [DM handlers][dm]

Concurrent edits, deletes and key revocations must produce a consistent row. The service coordinates those decisions in the database. Current source also reserves message IDs and bounds reservation growth. This gives repeated creates a common identity while protecting storage capacity. The durable shape and compatibility rules live with the migration and fingerprint specification. [Create fingerprint][fingerprint] · [ID reservations][reservations] · [Migrations][migrations]

Desktop validates incoming event data before updating its stores. History reads and live edits share message-level invalidation checks. A deleted message must stay deleted if a previous decrypt finishes late. Account switches and room exits also invalidate unfinished work. The same rule applies to pinned batches, DM previews and search results. [Desktop messaging services][desktop-msg] · [Desktop encryption service][desktop-e2ee] · [Event schemas][protocol]

### Socket lifecycle and reconnect

The control-plane hub tracks account, server, channel and DM subscriptions. It validates an incoming event before dispatch to its handler. When enabled, the event-budget layer limits work per socket and per authenticated account. An allowance lets the handler check the event. It cannot grant room or message access. The server can reject one operation or close an overloaded connection with code 1013. [Hub][hub] · [Event-budget contract][ws-budget]

Desktop refreshes state when it reconnects. The client rebuilds subscriptions and reconciles active views with fresh history or snapshots. A delayed frame from the old connection cannot supply the new connection's authority. A dropped or rejected send needs explicit handling because delivery may be uncertain. Mobile applies its own retry delay, then waits for the user to reopen the conversation. [Desktop socket][desktop-ws] · [Mobile conversation][mobile-conv]

### Key delivery and rotation

An epoch is a version of a conversation's symmetric key. The initial writer generates an AES-256 key. It wraps one copy for each eligible recipient. The service records wrapped copies under the context, recipient and epoch. A channel and its linked voice-text chat each need the proper key records. A DM uses its own context and recipient list.

| Event | Server action | Client action |
| --- | --- | --- |
| Create a channel | Accept the initial wrapped keys for eligible viewers | Generate the first key and distribute recipient copies in batches |
| Add a member | Record pending delivery and notify an eligible key holder | Wrap the required key for the new member's public key |
| Deliver a key | Record the wrapped copy and notify the recipient | Fetch the copy for the requested context and epoch |
| Revoke access or request rotation | Record the issued successor epoch and reject further writes under the revoked epoch | Generate and distribute a new key to remaining members |
| Read older history | Return ciphertext and eligible historical key records | Decrypt each row with its own epoch |

For a large group, distribution can span several requests. Each batch must refer to the same key and eligible recipient set. A fingerprint ties continuation batches to that key. The database serializes revocation and distribution against the relevant context. Revocation limits future access. It cannot erase plaintext or keys that a former participant already received. [Rotation implementation][rotation] · [Distribution transactions][distribution] · [Desktop key handling][desktop-e2ee]

### Search, sync and retention

Desktop searches decrypted message content in memory. It fetches authorized history in bounded pages and decrypts it locally. The local index has message and memory limits. It stops or yields during backfill, handles rate limits and removes deleted or invalidated rows. Selecting a result can page the chat view back to the message. Search covers history for which that device has both access and keys. User-directory and GIF searches use separate server endpoints. [Desktop search][search] · [Message history][messages]

Preferences, saved GIFs and friend organization can sync as encrypted documents. A version announces a change without disclosing the document. A signed-in client fetches and decrypts the latest revision. Password changes rewrap populated preference domains and use their versions to detect concurrent changes. Logout stops outstanding account-specific work before another account can reuse the client. [Account documents][users] · [Desktop blob transport][blobs]

Hiding a DM removes it from one participant's list. Clearing history can hide message ranges from that participant. Global deletion, expiration and account erasure have different effects. An expiration rule sets the lifetime of eligible messages. The server schedules expiry, applies pin policy and sends the removal event. The purge worker and reaper reclaim eligible records. Future activity can restore a hidden conversation subject to its participants' current visibility rules. [DM visibility][dmvis] · [Expiration service][expiry] · [Purge and reap][purge]

### Media storage and metadata

| Class | What enters storage | Who can inspect content |
| --- | --- | --- |
| Chat attachment | Client-encrypted object, storage location and routing metadata | Authorized clients with the correct key |
| Avatar, banner or group icon | A processed, server-readable image | The service. Profile images and server icons have public read routes. Group DM icons require membership. |
| Feedback screenshot | An image submitted to the feedback flow | The service and anyone with a live screenshot URL. [Public media routes][router] · [Screenshot delivery][delivery] |
| Voice, camera or screen share | Live frames passing through the SFU or TURN relay | Participating clients after frame decryption |

Desktop strips identifying metadata from supported image attachments before encryption. Format detection uses the file bytes. JPEG, PNG, GIF, WebP and supported HEIF containers have format-specific handling. This preserves features such as animation where possible. If a recognized image format fails inspection, the client refuses the upload. Video does not inherit an image parser's protection. Server-readable uploads use a separate validation and image-processing path. [Desktop image parser][image-parser] · [Upload handlers][media] · [Feedback images][feedback-images]

For a large chat attachment, the client checks chunked-upload discovery, opens a session and sends encrypted chunks. The server checks membership, size and quota. Object bytes go to the selected S3-compatible backend. PostgreSQL records their location and the encryption details needed by a reader. Downloads use the saved location even if the default for new writes changes. Failure to reach that backend does not authorize reading the same key from another store. [Storage registry][storage] · [Attachment handlers][media] · [Client chunk format][chunked]

Profile files use a live metadata record to identify the current object. A replacement gets its own physical key. Pending upload records and durable deletion obligations handle replacement, late uploads and interrupted cleanup. A stable avatar URL resolves only when a live metadata record authorizes it. Shared icons follow their own lifecycle. [Media service][media] · [Profile and attachment schema][migrations]

A GIF search sends the query to the control plane's configured Klipy integration. The proxy keeps the provider credential on the server and returns media through approved destinations. Saved GIF collections can sync in an encrypted preference document. The search provider and the proxy still process each search request. Disabling the integration also changes the advertised GIF capability. [GIF proxy][klipy] · [Client configuration][client-config]

### Presence and account erasure

The service filters presence by relationship, privacy settings and available state. A user can share a custom status with a restricted audience. The service can see the status it delivers and the recipient IDs it must exclude. Friend organization can remain encrypted while the server applies those exclusions. Channel voice and private call activity use separate categories and detail settings. A reconnect asks for a fresh authorized snapshot. A hidden account or missing presence record must not disclose a user's activity. [Presence handlers][presence] · [WebSocket projection][ws-presence]

Activity History is a separate, opt-in, server-readable record. Its retention policy governs stored intervals. A category in the database does not imply that a client already produces it. The current custom-text recorder writes the supported payload. A pending privacy change suppresses delivery until reconciliation. The capability advertisement also checks the service's topology before offering the feature. [History recorder and reconciliation][activity] · [Discovery conditions][caps]

Account erasure coordinates visibility cleanup, session invalidation and a database transaction. Foreign keys remove dependent user data. An audit record can outlive the account without its user ID. Object storage has a separate lifecycle. The service captures object references before deleting their metadata. After commit, workers reclaim eligible objects and retry unresolved profile deletions. If the database outcome is uncertain, the service checks durable state before deleting bytes. [Account service][users] · [Media reclamation][media] · [Erasure notifications][erasure]

Other replicas can receive targeted presence clears for a deleted sender. Reconnecting viewers derive their current audience again. Core NATS fan-out has at-most-once delivery. It has different guarantees from durable voice commands. Erasure from the service also cannot retract a file that a recipient exported. [Erasure notifications][erasure] · [Voice and presence subscriber][voice]

## Calls and screen sharing

### Joining a channel

A channel call uses two control paths. HTTPS authorizes the user's room access. Socket.IO negotiates media capabilities and transports. WebRTC carries encoded audio and video. A selective forwarding unit (SFU) chooses which incoming streams to forward. It can select a layer without opening the encrypted content.

```mermaid
sequenceDiagram
    participant D as Desktop
    participant C as Control plane
    participant M as Media plane
    participant W as Media worker
    D->>C: Request a channel voice join
    C->>C: Check account, membership and channel permissions
    C-->>D: Reservation, media URL, ICE servers and moderation state
    D->>M: Authenticate socket and present reservation
    M->>C: Recheck exact reservation and current authority
    C-->>M: Confirm admission or reject
    M->>M: Promote candidate and apply server policy
    M-->>D: Room capabilities and authorized participant state
    D->>M: Negotiate send and receive transports
    D->>W: Send encrypted frames over WebRTC
    W-->>D: Forward selected remote streams
```

A provisional join is private to the service. Only promotion adds the participant to the active roster. The media plane binds identity to verified credentials. It rechecks the same room, session and reservation before promotion. A stale join must not displace a valid participant on reconnect. The server supplies short-lived TURN credentials when required. Candidate selection determines whether media goes directly to the SFU or through coturn. [Voice admission][voice] · [Admission activation][admission] · [Media authentication][mp-auth]

A worker hosts mediasoup routers. Each router forwards producers to consumers through send and receive transports. The desktop checks that a receive operation still belongs to the current media session before attaching its track. A peer leaving during a pending consume cancels that operation. Local previews and server roster updates have different lifecycles. [Room manager][rooms] · [Desktop voice service][desktop-voice]

### Transport and frame encryption

WebRTC uses DTLS-SRTP between each client and its media endpoint. The client adds end-to-end frame encryption above that link. It derives sender-specific keys from the conversation key, then encrypts encoded audio or video before transmission. The receiver selects the matching epoch and decrypts locally. The SFU can observe routing information, timing and size. It forwards encoded payloads without the conversation key. [Frame encryption][frames] · [WebRTC service][mediasoup]

The desktop derives frame keys with HKDF-SHA256 and protects media with AES-256-GCM. The client and media plane check the frame format during admission. Format v6 supports codec-specific framing for Opus, VP8, VP9, H.264 and AV1. Some framing information stays visible so the transport can packetize and forward the stream. The receive transform verifies authentication before releasing the recovered encoded frame to the decoder. When keys change, the receiver bounds its catch-up work. It can request a new video keyframe after key recovery. [Frame format][frame-header] · [Transforms][transforms] · [Codec decision][codec]

The receiver reports which video it displays, its target size and the layers it can use. The SFU checks that the receiver owns the consumer. Camera demand affects the room's camera layering policy. Screen-share demand can affect only that sharer's policy. A hidden video need not consume bandwidth at its visible quality. The selection depends on codec, negotiated capabilities and available layers. [Camera layer governor][camera] · [Screen layer governor][screen] · [Simulcast decision][simulcast]

ICE uses UDP for direct media by default. Operators who need an alternative must distinguish TURN over TCP or TLS from a direct ICE-TCP listener on the SFU. Enabling a listener without matching network ingress cannot make a candidate reachable. [ICE transport decision][ice] · [Self-host network layout][self-compose]

### Private calls and ringing

A DM call starts with a ring tied to a conversation and call identity. Only eligible participants receive a ring. A competing ring can resolve to an existing call. Joining the call rechecks DM membership and the call identity. The service promotes the exact pending participant after authorization. A stale cancel, failed join or delayed disconnect must not end a later call. [DM call state][dm] · [Room lifecycle][rooms]

On the final participant's departure, the service reconciles call state and can write a structured call event to DM history. The event identifies the call and its outcome. User-authored text still follows the encrypted message path. Group membership removal must revoke call access even when a device disconnects during admission. [DM call events][dm-call] · [DM admission][voice]

### Moderation and delivery guarantees

A server moderator can mute, deafen, move or disconnect a participant within the moderator's effective scope. Moves check the source and destination. A temporary grant can admit a user to a destination under the documented role hierarchy. The service checks both the moderator's authority and the target's exact session. Server-wide mute and deafen persist across appropriate channel changes. The media plane applies the restriction to relevant producers or consumers. [Moderation authority][mod] · [Temporary grants][grants]

| Stage | What the system can confirm |
| --- | --- |
| Authorize and commit | PostgreSQL records the policy change and ordered command together. A response can report queued enforcement. |
| Publish | The outbox worker publishes the next command to JetStream. It records the broker receipt before advancing the cursor. |
| Apply | The media owner checks the target session and command revision. It applies the restriction or terminates the exact native media resources. |
| Acknowledge | The consumer acknowledges only after it can confirm the required result. Retries must preserve a newer session. |
| Recover | The service retains unresolved work across restarts. If ownership or history is uncertain, admission stops until reconciliation. |

Some commands require proof that the native worker stopped forwarding. Clearing a JavaScript map or closing a Socket.IO connection cannot prove that result. The media service checks worker or router state before releasing ownership. During shutdown it drains the exact release obligations. Readiness depends on the required subscriptions, a valid owner and consumer continuity. [Control-plane outbox][vcmd] · [Consumer][dispatcher] · [Native service lifecycle][mediasoup]

## Administration and operations

### Administrator identity

The Admin Portal has a separate identity domain. An end-user JWT or a server owner role cannot start a platform-admin session. The control plane keeps local admin identities and enrolled WebAuthn credentials in PostgreSQL. Redis holds the admin session. `ADMIN_CONSOLE_ENABLED` gates the surface. The portal serves its shell and enrollment pages separately from protected administration APIs. [Admin handlers][admin] · [Portal design][admin-adr]

Bootstrap and recovery commands run at the host boundary. Admin sign-in checks the password and hardware-backed WebAuthn assertion under the configured enrollment policy. Creating another administrator also requires a fresh step-up tied to that action. Session generations allow revocation of earlier admin sessions. Audit records distinguish a denied action from a completed change. [Admin session and enrollment][admin] · [Admin UI][admin-ui]

The self-hosted Server area communicates with a host agent through a local socket. The agent exposes defined operations for status, backup, update and setup. An admitted job has its own result. A successful request to start a job does not establish backup integrity or update success. A browser session does not gain an arbitrary host shell. [Host agent][agent] · [Operator interface][agent-doc]

### Health, metrics and logs

Service liveness asks whether a process responds. `/readyz` asks whether its required dependencies and runtime state support traffic. The control plane probes dependencies and drain state. The media plane includes worker, bus subscription and command ownership state in its decision. A host-local probe cannot verify DNS, an external firewall, the TURN relay or an end-to-end call. [Control-plane health][health] · [Media entry point][mp-main] · [Acceptance scope][acceptance]

The optional operations metrics path accepts a fixed catalog of aggregate values. A dedicated agent reads Docker state where the deployment permits it. The agent and the media plane publish signed snapshots through NATS. The control plane checks the envelope and stores raw samples for 24 hours and hourly rollups for eight days. The portal uses a separate read path. It displays counts and health without fetching raw messages, room names or audio. Self-hosted single-host operation does not require that agent. [Metrics implementation][metrics] · [Admin metrics contract][metrics-api]

The application emits a closed `security-event.v1` record for selected outcomes. The control and media services write to separate streams. Generic request logs, error dumps and message bodies stay outside this interface. The applications own event production. The external monitoring system owns collection, normalization and response. A local emission test establishes only the producer behavior. [Control-plane event contract][events] · [Media event contract][mp-events]

Logs should identify the operation and a bounded error category. Keep passwords, tokens, private keys, decrypted content and raw client payloads out of logs. A schema error can report a known issue code without retaining the rejected frame. Desktop redacts errors before it exposes diagnostic details. Presence and account records belong in their designated stores. [Socket logging][ws-log] · [Desktop logging][desktop-log]

### Self-hosted topology and release boundary

The single-host controller composes the base, production and self-hosted overlays in order. An installation chooses bundled MinIO or an external S3-compatible store. The host proxy reaches the control plane on loopback port 8080 and media signaling on loopback port 3000. PostgreSQL, Redis and NATS have no published host ports in this selection. TURN and WebRTC use their own public paths. [Base services][compose] · [Self-host overlay][self-compose] · [Storage overlay][byo]

| Public path in the self-host design | Role |
| --- | --- |
| HTTPS and secure WebSocket through nginx | Application API, event delivery and media signaling |
| UDP 40000–41999 | Direct media to the SFU |
| TCP or UDP 3478, TCP 5349 | TURN listener and TLS listener |
| UDP 49152–49252 | TURN relay allocation |

The controller checks the rendered port posture and validates the exact proxy gateway. The TLS path must cover each service that actually consumes its certificate. Installation or a green local health check alone cannot establish external reachability. The Self-Hosted guide covers the variables, secrets and release-specific evidence an operator needs. [TLS guide][tls] · [Port posture][port] · [Server design][server-guide] · [Self-Hosted wiki][sh-wiki]

As of November 30, 2026, v0.3.0 is the published bundle. The original v0.4.0 candidate passed the installer step on a fresh VM, then failed during startup. A separate archive from corrected source passed installation, startup, health, HTTPS, signaling and guest-side TURN checks on Ubuntu. Those results apply to that local rehearsal archive. The earlier official draft remains on hold for release-specific acceptance. Consult the exact release record before choosing an installation procedure. [Published releases][sh-releases] · [Corrected source check][corrected] · [Draft publication record][candidate] · [Acceptance tracker][tracker]

### Backup and restore

A self-host backup combines a PostgreSQL dump, configuration and a manifest. In bundled mode it also copies the MinIO data. In external storage mode the operator owns the bucket backup. The archive includes secrets and needs confidential storage. The database and a live object store can have different capture times. Validate a restore against the intended storage mode, release and keys. [Backup and restore contract][backup]

An update must match the source release, target archive, verified artifacts and migration state. `control-plane migrations status` compares the database with the binary's migrations without applying them. The server's normal migration path and its verify-only startup mode have different effects. A backup file's existence cannot establish a usable restore point. [Archive update and recovery][update-guide] · [Migration guidance][development]

### Managed deployment design

The managed service uses the same application contracts. Operators provide deployment-specific networking, object storage, identity providers, monitoring and release orchestration. Configuration can select a backend for new attachments. Existing rows keep their original storage location. An instance can also expose billing, subscriptions and seat management when the relevant service is configured. Self-hosted mode resolves the maximum current entitlement set locally. The optional account-key authority serves a different purpose. The application does not require a separate licensing plane. [Instance capabilities][caps] · [Storage placement][storage] · [Entitlement resolver][entitlements] · [Billing registration][router]

Public deployment code includes an optional control-plane blue-green path. It starts a temporary instance against a matching schema, moves traffic, rebuilds the primary and returns traffic to it. The temporary process verifies migrations without applying them. State markers and readiness checks govern recovery after an interrupted switch. Some audience and event handlers assume a single active process. Before enabling overlap, the deployment must satisfy the associated process and reconnect requirements. Single-host self-hosted operation selects the single-process profile. [Deployment controller][ctl] · [Migration and profile contract][development]

The media plane has separate ownership rules. Optional room placement records the process selected for a room. A replacement must establish that the previous owner released its work. The service cannot treat overlapping media processes as interchangeable owners of the same durable consumer. An available deployment profile describes a source capability. Production activation and external testing require separate evidence. [Room placement][room-placement] · [Consumer ownership][owner]

## Database design and implementation index

The public backend lives in Self-Hosted. It owns two shared source packages for WebSocket schemas, media policy and client cryptography. Desktop also has in-tree schema and encryption code. Mobile uses its native implementations and shared-format fixtures. Follow the implementation that a client actually builds when checking interoperability. [Shared protocol][protocol] · [Encryption package][e2ee-engine] · [Desktop source][desktop-src] · [Mobile overview][mobile-readme]

The [relational data model](architecture-data-model.md) shows how accounts, memberships, messages, wrapped keys and obligations fit together. The [runtime behavior reference](architecture-behavior.md) follows these records through user actions, delivery and recovery. PostgreSQL migrations define the schema that readers and writers must support. Redis holds short-lived coordination and caches. Object storage holds bytes. A stored object may outlive a failed database transaction, so cleanup needs durable records. [Schema migrations][migrations] · [Server startup and workers][cp-main]

| Design question | Implementation and contract |
| --- | --- |
| Which REST and WebSocket operations exist? | [Route registration][router] · [OpenAPI contract][openapi] · [Shared protocol][protocol] |
| Where do login, step-up and epoch checks run? | [Authentication][auth] · [Step-up][stepup] · [Credential generation][cred-epoch] · [Server-side budgets][budgets] |
| Which limits apply before a socket operation mutates state? | [WebSocket hub][hub] · [WebSocket event budgets][ws-budget] · [Media admission][mp-auth] |
| Who can change a community or transfer it? | [Servers][servers] · [Roles and overrides][rbac] · [Membership][members] · [Ownership transfer][transfer] |
| How do users connect outside a server? | [Friends][friends] · [Invitations][invites] · [Direct messages][dm] · [Notifications][notifications] |
| Where do expiration, pins and deletion interact? | [Expiration policy][expiry] · [Message handlers][messages] · [Purge engine][purge] |
| How does a client identify an acceptable build? | [Server attestation][attestation] · [Desktop attestation][d-attest] · [Mobile platform boundary][mobile-readme] |
| Where do clients keep cross-version crypto compatible? | [TypeScript engine][e2ee-engine] · [Non-media vectors][vectors] · [Mobile native module][mobile-ios] |
| What governs features by deployment or by account? | [Capabilities][caps] · [Subscriptions][subscriptions] · [Entitlements][entitlements] · [Redemption][redemption] |
| Where are actual runtime versions pinned? | [Control-plane Go module][gomod] · [Media lockfile][mp-lock] · [Desktop lockfile][d-lock] · [Mobile lockfile][m-lock] · [Compose images][compose] |

The November 30, 2026 source audit found Electron 45.4.1, React 19.3.1 and mediasoup 3.32.2 in the lockfiles. The base server configuration selects PostgreSQL 16, Redis 8 and NATS 2. Desktop's IPC contract has its own version. It can advance independently of Electron, the app version or the server's minimum client version. [Desktop lockfile][d-lock] · [Media lockfile][mp-lock] · [Compose services][compose] · [Shell contract][ipc-contract]

### Limits and design status

Desktop remains the public client for calls, video and screen sharing. The embedded desktop renderer and browser-based Admin Portal serve different users. They do not establish a standalone end-user web client. Mobile has implemented encrypted DM flows. Its design decision and repository describe which screens, native services and device tests exist. [Desktop client][desktop-src] · [Admin Portal][admin-ui] · [Mobile overview][mobile-readme]

Platform capability, codec support and release state each affect what a person can use. A codec admitted in principle still needs a compatible negotiated codec, encryption framing and supported encoder. A proposed native screen-share engine is distinct from the implemented Electron/WebRTC path. The current capabilities contract also marks LDAP and SAML unavailable. Per-host benchmarks and the selected release determine capacity. This architecture makes no general latency, multi-region failover or availability guarantee. [Codec policy][codec] · [Capabilities][caps] · [Self-host release guidance][quickstart]

[acceptance]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-public-acceptance.md
[activity]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/presencehistory
[admin]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/admin
[admin-adr]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0031-admin-portal-frontend.md
[admin-ui]: https://github.com/Concord-Voice/Self-Hosted/tree/main/client/admin
[admission]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/channelAdmissionActivation.ts
[agent]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/cmd/concord-agent
[agent-doc]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md
[always]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0003-e2ee-always.md
[attestation]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/attestation
[audio]: https://github.com/Concord-Voice/Desktop/blob/main/docs/adr/0043-per-process-screen-share-audio-capture.md
[auth]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/auth
[auth-adr]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0046-account-authentication-and-recovery.md
[authority]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/cmd/account-authority
[authority-compose]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docker-compose.authority.yml
[backup]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-backup-restore.md
[blobs]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/e2eeBlobTransport.ts
[budgets]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/authenticated-step-up-budget.md
[byo]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docker-compose.byo-s3.yml
[camera]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/cameraLayerGovernor.ts
[candidate]: https://github.com/Concord-Voice/Self-Hosted/pull/468
[caps]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/server-capabilities.md
[capture]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/captureLease.ts
[channels]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/channels
[chunked]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/utils/crypto/attachmentChunkedCrypto.ts
[client-config]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/clientconfig/handlers.go
[codec]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0044-codec-admission-policy.md
[compose]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docker-compose.yml
[connections]: https://github.com/Concord-Voice/Desktop/blob/main/docs/self-hosted-client.md
[corrected]: https://github.com/Concord-Voice/Self-Hosted/pull/471
[cp-main]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/cmd/server/main.go
[cred-epoch]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/credepoch
[credential-domains]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0051-nonmedia-e2ee-context-and-credential-domains.md
[ctl]: https://github.com/Concord-Voice/Self-Hosted/blob/main/infrastructure/deploy/concord-ctl.sh
[d-attest]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/attestationService.ts
[d-lock]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/package-lock.json
[delivery]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/media/handlers.go
[desktop-e2ee]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/e2eeService.ts
[desktop-guide]: https://github.com/Concord-Voice/Desktop/blob/main/docs/architecture.md
[desktop-log]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/utils/runtime/redactError.ts
[desktop-msg]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/renderer/services/messaging
[desktop-release]: https://github.com/Concord-Voice/Desktop/blob/main/docs/release.md
[desktop-src]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src
[desktop-voice]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/renderer/services/voice
[desktop-ws]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/messaging/websocketService.ts
[development]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/development.md
[device-recovery]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/devicerecovery
[dispatcher]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/voiceCommandDispatcher.ts
[distribution]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/superpowers/specs/2026-11-18-179-key-distribution-tx-bounds-design.md
[dm]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/dm
[dm-call]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/dm/call_events.go
[dmblock]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/dmblock
[dmvis]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/dmvisibility
[e2ee-engine]: https://github.com/Concord-Voice/Self-Hosted/tree/main/packages/e2ee-client
[endpoint]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/shared/updateEndpoint.ts
[entitlements]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/entitlements
[erasure]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/erasureclear
[events]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/securityevent
[expiry]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/expiration
[feedback-images]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/feedbackscreenshots
[fingerprint]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/message-v1-create-fingerprint.md
[frame-header]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/mediaFrameMiniHeader.ts
[frames]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/mediaEncryption.ts
[friends]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/friends
[gomod]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/go.mod
[grace]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/auth/grace_recovery_test.go
[grants]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0023-temporary-sbac-and-move-hierarchy-exception.md
[health]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/health
[hub]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/hub.go
[ice]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0040-ice-tcp-ingress-posture.md
[image-parser]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/renderer/utils/ui/imageMetadata
[invites]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/invites
[ipc]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/main/ipc
[ipc-contract]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/ipcContract.ts
[isolation]: https://github.com/Concord-Voice/Desktop/blob/main/docs/adr/0051-connection-context-isolation.md
[klipy]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/klipy
[login-family]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/loginfamily
[m-lock]: https://github.com/Concord-Voice/Mobile/blob/main/package-lock.json
[media]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/media
[mediasoup]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/mediasoup.ts
[members]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/members
[messages]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/messages
[metrics]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/opsmetrics
[metrics-api]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/admin-metrics.openapi.yaml
[mfa]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/mfa
[migrations]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/migrations
[mobile-android]: https://github.com/Concord-Voice/Mobile/tree/main/android/app/src/main/java
[mobile-app]: https://github.com/Concord-Voice/Mobile/blob/main/App.tsx
[mobile-conv]: https://github.com/Concord-Voice/Mobile/blob/main/src/state/conversation.ts
[mobile-guide]: https://github.com/Concord-Voice/Mobile/blob/main/docs/architecture.md
[mobile-ios]: https://github.com/Concord-Voice/Mobile/tree/main/native/ConcordCrypto
[mobile-readme]: https://github.com/Concord-Voice/Mobile/blob/main/README.md
[mobile-session]: https://github.com/Concord-Voice/Mobile/blob/main/src/state/session.ts
[mobile-src]: https://github.com/Concord-Voice/Mobile/tree/main/src
[mod]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/voice/mod_authority.go
[mp-auth]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/middleware/auth.ts
[mp-events]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/securityEvent.ts
[mp-lock]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/package-lock.json
[mp-main]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/index.ts
[mp-nats]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/nats.ts
[mp-src]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/media-plane/src
[notifications]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/notifications
[openapi]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/openapi.yaml
[owner]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/voiceCommandOwner.ts
[port]: https://github.com/Concord-Voice/Self-Hosted/blob/main/infrastructure/deploy/selfhost-port-posture.py
[preload]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/preload
[presence]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/presence
[protocol]: https://github.com/Concord-Voice/Self-Hosted/tree/main/packages/protocol
[purge]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/purge
[quickstart]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-quickstart.md
[rbac]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/rbac
[recovery]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/trusted-device-recovery.md
[redemption]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/redemption
[refresh]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/auth/handlers.go
[reservations]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/reservationquota
[room-placement]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/roomplacement
[rooms]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/roomManager.ts
[rotation]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/keyrotation
[router]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/api/router.go
[screen]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/screenLayerGovernor.ts
[search]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/messaging/searchService.ts
[secure-storage]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/secureStorage.ts
[self-compose]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docker-compose.selfhost.yml
[server-guide]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md
[servers]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/servers
[sh-releases]: https://github.com/Concord-Voice/Self-Hosted/releases
[sh-wiki]: https://github.com/Concord-Voice/Self-Hosted/wiki
[simulcast]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0022-simulcast-under-e2ee.md
[spa]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/spaLoader.ts
[spa-cache]: https://github.com/Concord-Voice/Desktop/tree/main/desktop/src/main/spaCache
[stepup]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/stepup
[storage]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/storage/registry.go
[subscriptions]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/subscriptions
[threat]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/threat-model.md
[tls]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/self-hosted-tls.md
[tokens]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/auth/tokens.go
[tokens-client]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/tokenManager.ts
[tracker]: https://github.com/Concord-Voice/Self-Hosted/issues/74
[transfer]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/ownership
[transforms]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/e2ee/voiceE2eeTransforms.ts
[update-guide]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md
[updater]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/updater.ts
[users]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/users
[vcmd]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/voicecommand
[vectors]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/nonmedia-e2ee-v1-vectors.json
[voice]: https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/voice
[windows]: https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/shellWindow.ts
[ws-budget]: https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/ws-event-budgets.md
[ws-handler]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/handler.go
[ws-log]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/logsanitize.go
[ws-msg]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/messages.go
[ws-presence]: https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/websocket/richpresence.go
