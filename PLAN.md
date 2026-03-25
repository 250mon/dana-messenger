Below is a production-grade design for an **internal enterprise messenger** that supports:

- web first, with optional Windows desktop packaging
- low-latency real-time chat
- file transfer
- 1:1 and group chat
- future chatbot integration

Assuming:

- enterprise/internal deployment
- authenticated employees only
- moderate scale initially, but with a path to much higher concurrency
- text chat first; voice/video is out of scope for v1

## 1. Executive design choice

Recommended architecture:

- **Frontend**: Next.js web client
- **Desktop later**: Tauri wrapper for Windows, using the same web frontend codebase; Tauri 2 explicitly supports using an existing web stack and packaging for Windows. ([Tauri][1])
- **Realtime service**: dedicated WebSocket gateway/service
- **Core API service**: conversations, memberships, message history, admin APIs
- **Primary DB**: PostgreSQL
- **Ephemeral state / cache**: Redis
- **Object storage**: S3-compatible storage / Azure Blob / GCS / MinIO
- **Async/event backbone**: NATS JetStream first; Kafka only if scale and stream-processing requirements justify it
- **Observability**: OpenTelemetry + collector
- **Auth**: OIDC/SAML enterprise SSO

The critical architectural decision is this:

> **Do not use the web framework itself as the primary realtime transport engine.**
> Use a separate realtime service for persistent connections, fan-out, presence, typing, and delivery events.

That gives a cleaner scaling model and avoids coupling UI delivery concerns to the messaging control plane.

## 2. Why this stack

### Web + optional Windows desktop

A web-first product reduces deployment and update friction. If a native-feeling Windows client is later required, Tauri 2 supports packaging an existing web frontend into a Windows desktop app with installer support. ([Tauri][1])

### Next.js for frontend, not for the realtime core

Next.js remains a strong choice for the main web app and can support backend-for-frontend patterns, but its own docs still position custom server patterns as special cases rather than the default path. That is one reason to keep WebSocket-heavy infrastructure separate. ([Next.js][2])

### PostgreSQL

PostgreSQL remains the right primary system of record for transactional messaging metadata, memberships, permissions, and audits. Current PostgreSQL docs also continue to emphasize logical replication and modern replication options for HA and upgrade paths. ([PostgreSQL][3])

### Redis

Redis is well suited for ephemeral low-latency state such as presence, typing, session fan-out hints, and hot counters. Redis documentation explicitly distinguishes **Pub/Sub** for best-effort delivery from **Streams** for durability and replay, which is exactly the distinction you need in messaging design. ([Redis][4])

### NATS JetStream vs Kafka

NATS JetStream provides persistence and replay with lower operational overhead than Kafka for many internal messaging backplanes. Kafka remains excellent when you need very large-scale durable event streaming, long retention, complex consumer ecosystems, or heavy downstream analytics. JetStream��s official docs describe the persistence/replay model clearly; Kafka��s docs continue to frame it as a durable distributed event-streaming platform. ([NATS Docs][5])

Recommendation:

- **v1 to early scale**: NATS JetStream
- **move to Kafka only if** event volume, retention, analytics, and cross-domain event consumers become a major platform requirement

## 3. System context

At a high level, the system has five planes:

### A. Client plane

- Web app
- Optional Windows desktop app
- Notification layer
- Local cache / offline state

### B. Realtime plane

- WebSocket gateway
- Connection/session manager
- Presence/typing service
- Realtime event fan-out

### C. Application plane

- Auth/session service
- Conversation service
- Message service
- Membership/ACL service
- File metadata service
- Notification service
- Admin/audit service
- Bot integration service later

### D. Data plane

- PostgreSQL
- Redis
- Object storage
- Search index later if needed

### E. Platform plane

- Message bus
- Observability
- CI/CD
- Secret management
- WAF / ingress / service mesh as needed

## 4. Target service decomposition

Keep the number of services limited at first. I would start with **modular monolith + dedicated realtime service**, not a large microservice mesh.

### Service 1: Frontend/BFF

Responsibilities:

- serve web UI
- manage authenticated frontend session bootstrap
- fetch initial chat lists, profile, settings
- aggregate backend APIs when convenient

### Service 2: Realtime Gateway

Responsibilities:

- WebSocket connection termination
- token validation on connect
- room subscription
- typing, presence, delivery/read events
- event fan-out to online recipients
- reconnect/session resumption support

### Service 3: Messaging Core API

Responsibilities:

- send message command handling
- conversation creation
- group membership changes
- message history pagination
- edit/delete semantics
- unread state updates
- permission checks

### Service 4: File Service

Responsibilities:

- issue upload permissions / presigned URLs
- store file metadata
- trigger malware scan jobs
- authorize downloads
- preview generation hooks

### Service 5: Notification Service

Responsibilities:

- desktop/browser notifications
- email fallback
- mention-based alerts
- DND/quiet-hours logic

### Service 6: Admin/Audit Service

Responsibilities:

- retention
- admin policy
- exports
- moderation / investigation
- audit trail access

### Service 7: Bot Orchestrator

Later only.
Responsibilities:

- consume allowed conversation events
- invoke LLM/tooling
- emit bot messages
- enforce bot scopes and safety policy

## 5. Core domain model

### Tenancy

Even if you are starting for one company, design the schema so it can support multiple organizations later.

Entities:

- `organization`
- `user`
- `user_identity`
- `device_session`
- `conversation`
- `conversation_member`
- `message`
- `message_delivery`
- `message_read`
- `attachment`
- `audit_event`
- `bot_actor`
- `notification_preference`

### Conversation model

`conversation.type`

- `direct`
- `group`
- `channel` if you later need room-like behavior
- `system`
- `bot`

`conversation` fields:

- `id`
- `organization_id`
- `type`
- `title`
- `created_by`
- `created_at`
- `last_message_id`
- `last_activity_at`
- `is_archived`
- `visibility` (private/public/org)

### Membership model

`conversation_member`

- `conversation_id`
- `user_id`
- `role` (`owner`, `admin`, `member`)
- `joined_at`
- `left_at`
- `mute_state`
- `notification_policy`

### Message model

This should be explicit from day one:

`message`

- `id`
- `organization_id`
- `conversation_id`
- `sender_actor_type` (`user`, `bot`, `system`)
- `sender_actor_id`
- `client_message_id` for idempotency
- `message_type` (`text`, `file`, `image`, `system`, `reply`, `bot`)
- `body`
- `rich_body_json` optional
- `reply_to_message_id`
- `created_at`
- `edited_at`
- `deleted_at`
- `sequence_no`
- `status` (`active`, `edited`, `deleted`)
- `metadata_json`

`sequence_no` should be monotonic **within a conversation**, not globally. That materially simplifies pagination, ordering, read cursors, and replay.

### Attachment model

`attachment`

- `id`
- `message_id`
- `storage_key`
- `original_filename`
- `content_type`
- `size_bytes`
- `checksum_sha256`
- `scan_status` (`pending`, `passed`, `blocked`)
- `preview_status`
- `created_at`

### Delivery/read model

For enterprise chat, split transport delivery from read state:

`message_delivery`

- `message_id`
- `recipient_user_id`
- `delivered_at`
- `delivery_channel`

`message_read`

- `conversation_id`
- `user_id`
- `last_read_sequence_no`
- `updated_at`

Use conversation-level read cursors, not per-message read rows, unless you truly need message-by-message read tracing.

## 6. Realtime protocol design

### Connection model

Client connects to WebSocket gateway with:

- short-lived access token or session-bound token
- device/session identifier
- last known cursors
- supported protocol version

On connect:

1. validate token
2. load authorized conversation subscriptions
3. mark presence
4. push missed events since last acked cursor
5. begin heartbeats

### Message send flow

Recommended write path:

1. client generates `client_message_id` (UUIDv7 preferred)
2. client sends `SEND_MESSAGE` command over WebSocket or HTTPS
3. messaging core validates:
   - user identity
   - conversation membership
   - attachment references if any

4. core writes message transactionally to PostgreSQL
5. sequence number assigned within conversation
6. core emits `message.created` event to bus
7. realtime gateway fans out to currently connected recipients
8. sender receives authoritative ack with:
   - server `message_id`
   - `sequence_no`
   - accepted timestamp

This gives you:

- deduplication
- durable acceptance before fan-out
- deterministic ordering per conversation

### Delivery semantics

Do not promise ��exactly once.�� In practice you want:

- **durable write**
- **at-least-once fan-out**
- **idempotent client rendering**

That is the production-grade balance.

### Reconnect semantics

On reconnect:

- client presents last received event cursor and last sent pending client IDs
- gateway replays missed durable events
- server suppresses duplicates using `client_message_id`

## 7. Ordering model

This is one of the easiest areas to get wrong.

Recommended approach:

- strict ordering **per conversation**
- no attempt at global cross-conversation ordering
- `sequence_no` generated server-side per conversation

Why:

- direct chats and groups only need local conversation consistency
- global ordering is expensive and unnecessary
- sharding becomes tractable

Implementation options:

- DB-backed sequence table per conversation
- atomic increment in Redis plus DB reconciliation
- append-log partition keyed by conversation

For most teams, use PostgreSQL transaction-safe conversation sequencing first.

## 8. Presence and typing

Presence and typing are **ephemeral**, not canonical business records.

Store them in Redis with TTLs:

- `presence:user_id -> online/away/busy + last_heartbeat`
- `typing:conversation_id:user_id -> expires in 5?10s`

Do not spam PostgreSQL with typing indicators.

Presence model:

- heartbeats every 20?30s
- soft offline after heartbeat timeout
- hard offline on disconnect cleanup
- multiple sessions per user aggregated into a single user presence state

## 9. File transfer design

This area needs strong boundaries.

### Upload flow

1. client requests upload authorization
2. file service checks:
   - user permission
   - size limit
   - content-type allowlist

3. client uploads to object storage
4. file metadata created as `pending`
5. malware scan job triggered
6. after scan pass, attachment can be linked into a message
7. download requires authorization against conversation membership

### Security controls

- MIME sniffing plus extension validation
- file size ceilings by policy
- malware scanning
- encrypted object storage
- signed short-lived download URLs or proxy-download through file service
- no direct world-readable links
- DLP later if needed

### Retention controls

Attachments should inherit message or organization retention policy unless explicitly overridden.

## 10. Search design

For v1:

- PostgreSQL full-text search on message body
- limited filters by conversation and date

For v2+:

- dedicated search engine if:
  - message volume grows
  - fuzzy ranking matters
  - attachment OCR/indexing is required
  - admin/legal discovery expands

Do not introduce Elasticsearch/OpenSearch too early unless search is central to the product.

## 11. Security architecture

### Identity

Use enterprise SSO:

- OIDC preferred for modern app integration
- SAML if driven by corporate IdP constraints

### Session model

- short-lived access token
- refresh token rotation
- device/session binding
- revocation support
- optional step-up authentication for sensitive admin actions

### Authorization

Every operation must verify:

- organization membership
- conversation membership
- action-level authorization
- file access authorization

Never rely on client-side room membership state.

### Transport and application security

- TLS everywhere
- mTLS internal if required by org policy
- CSRF protection for browser-bound state-changing HTTP endpoints
- strict origin validation for WebSocket upgrades
- input validation and output encoding
- rate limiting per user, per IP, per org

OWASP��s guidance on WebSocket testing and the Cheat Sheet index remain relevant reminders that WebSocket traffic needs the same rigor as the rest of the application stack. ([OWASP][6])

### Secrets and keys

- no secrets in app config files
- managed secret store
- periodic key rotation
- KMS-backed encryption for storage credentials and service secrets

## 12. Bot-ready architecture

Design the bot as a first-class participant, not a special if-else.

### Actor abstraction

Support:

- human actor
- bot actor
- system actor

### Bot integration flow

1. allowed conversation event emitted
2. bot orchestrator subscribes
3. policy engine checks whether bot may access this conversation/message
4. orchestrator invokes model/tool pipeline
5. output moderated/policy-checked
6. bot message written through the same messaging core as any other actor

That last point matters. Bots should not bypass the normal message write path.

### Bot controls

- explicit opt-in per org or conversation
- message visibility scoping
- model/tool audit logs
- prompt injection defenses
- PII/secret redaction controls where needed
- token/cost quotas
- latency budget and cancellation behavior

## 13. Database design notes

### PostgreSQL schema strategy

Use:

- UUID primary keys
- partitioning only when needed
- proper compound indexes

Likely indexes:

- `message(conversation_id, sequence_no desc)`
- `conversation_member(user_id, conversation_id)`
- `conversation(organization_id, last_activity_at desc)`
- `attachment(message_id)`
- `message(client_message_id, sender_actor_id)` unique or partially unique

### Data integrity

Use foreign keys for:

- conversations �� organizations
- messages �� conversations
- attachments �� messages
- memberships �� users/conversations

Use soft delete for messages if the product requires edit/delete history and audit.

### Partitioning

Only add table partitioning once message volume and retention justify it. Premature partitioning complicates operations.

## 14. Eventing design

I would split events into two classes.

### Durable domain events

Examples:

- `message.created`
- `message.edited`
- `message.deleted`
- `conversation.created`
- `member.added`
- `attachment.scanned`
- `bot.reply.generated`

These should go through JetStream or Kafka.

### Ephemeral realtime events

Examples:

- `typing.started`
- `typing.stopped`
- `presence.changed`
- `cursor.updated`

These can stay in Redis / gateway-local + Redis fan-out.

This separation is important. Typing indicators do not deserve the same durability model as real messages.

## 15. Scaling strategy

### Horizontal scaling

The WebSocket gateway should scale horizontally. Because users connected to one gateway may need messages from events emitted elsewhere, you need a shared backplane:

- Redis Pub/Sub or NATS for online fan-out hints
- durable bus for persisted message events

### Sharding strategy

Do not shard users across services first. Shard by **conversation** or **organization** only if/when needed.

### Expected bottlenecks

At moderate scale, the bottlenecks are usually:

- WebSocket fan-out
- unread counter correctness
- attachment scanning/serving
- reconnect storms after gateway failure
- hot group chats

### Hot room mitigation

For very large groups:

- batch fan-out internally
- compress payloads where useful
- avoid sending full conversation snapshots repeatedly
- use incremental event payloads

## 16. Reliability model

### What ��sent�� means

A message is ��sent�� only after:

- authorization passed
- DB commit succeeded
- server ack returned

Not merely because the client emitted a WebSocket frame.

### Failure cases to design for

- gateway dies after DB commit but before sender ack
- duplicate retries from unstable network
- object uploaded but message not posted
- file scan fails after upload
- user removed from group during reconnect
- notification sent for a message later rolled back

### Mitigations

- idempotency via `client_message_id`
- outbox pattern for domain event publication
- compensation jobs for orphaned uploads
- transactional write of message + outbox
- replay-safe consumers

## 17. Observability

OpenTelemetry explicitly supports traces, metrics, and logs, with collector pipelines and correlation across telemetry types. That is the right baseline for this system. ([OpenTelemetry][7])

### Minimum instrumentation

Trace:

- connect handshake
- send message command
- DB commit
- bus publish
- gateway fan-out
- file upload authorization
- download authorization
- bot invocation

Metrics:

- connected sockets
- reconnect rate
- send-to-ack latency
- send-to-delivery latency
- unread counter drift incidents
- attachment scan pass/fail
- notification failure rate
- bot latency and token/cost metrics later

Logs:

- structured JSON logs
- correlation IDs
- actor, org, conversation IDs where safe
- security events
- admin actions

## 18. Deployment topology

### Initial production topology

- CDN / reverse proxy / ingress
- frontend service
- 2+ realtime gateway instances
- 2+ messaging API instances
- 2+ file service instances
- PostgreSQL primary + replica
- Redis HA deployment
- NATS cluster
- object storage
- OTel collector

### Cloud-native recommendation

A simpler managed container platform plus managed PostgreSQL/Redis/object storage is a good first production move.

## 19. Windows client strategy

Do not build a separate Windows-native UI first unless there is a hard enterprise requirement.

Recommended sequence:

1. build the web app
2. harden browser notifications and file handling
3. package with Tauri for Windows when the product stabilizes
4. add tray, startup, deep links, native notifications as wrapper capabilities

That minimizes duplicated frontend engineering.

## 20. Recommended MVP vs v2

### MVP

- SSO login
- direct chat
- group chat
- message history
- delivery ack
- unread counts
- file upload/download
- browser/desktop notifications
- admin user/group management
- audit logging
- bot-compatible actor model

### v2

- message edit/delete
- replies/quotes
- presence/typing
- search
- retention policies
- message pinning
- mentions
- desktop wrapper

### v3

- bot orchestration
- LLM integration
- advanced search
- compliance exports/legal hold
- DLP
- mobile apps
- voice/video if desired

## 21. Concrete build recommendation for the stack

- **Frontend**: Next.js
- **Desktop**: Tauri later
- **Backend language**: either
  - **TypeScript/NestJS or Fastify** if you want one-language productivity, or
  - **Go** if you prioritize lean high-concurrency services for the realtime plane

- **Realtime gateway**: Go or Node Fastify/ws stack
- **DB**: PostgreSQL 17/18 line
- **Cache/ephemeral**: Redis 8 line
- **Bus**: NATS JetStream
- **Object storage**: S3-compatible
- **Auth**: OIDC with enterprise IdP
- **Observability**: OpenTelemetry Collector + the chosen backend

My bias:

- **web app + API in TypeScript**
- **realtime gateway in Go**
- **shared protobuf or JSON schema contracts**

That is a very practical split when low-latency connection handling matters.

## 22. Architecture decision summary

The most important design decisions are:

1. **Web-first, desktop later**
2. **Dedicated realtime gateway**
3. **PostgreSQL as source of truth**
4. **Redis only for ephemeral/fast state**
5. **Object storage for attachments**
6. **Durable domain events separated from ephemeral UI events**
7. **Bot as a first-class actor**
8. **Conversation-local ordering and idempotent send semantics**
9. **Strong authorization on every message/file action**
10. **Operational observability from day one**

## 23. What I would build first, concretely

Phase 1:

- auth + org/user bootstrap
- conversation and membership schema
- send/receive text messages
- per-conversation ordering
- WebSocket gateway
- unread counters
- basic file upload pipeline
- structured logs and traces

Phase 2:

- retries, reconnect replay, idempotency hardening
- admin console
- notification service
- rate limiting
- message edits/deletes
- presence and typing

Phase 3:

- desktop wrapper
- retention policies
- search
- bot orchestration

## Bottom line

A production-grade internal messenger is not mainly a chat UI problem. It is a **distributed systems problem with strong security and lifecycle constraints**. The architecture should center on:

- a **durable transactional core**
- a **separate low-latency realtime plane**
- **strict authorization**
- **object-storage-based attachment handling**
- **clear event boundaries**
- a **first-class extension model for future bots**
