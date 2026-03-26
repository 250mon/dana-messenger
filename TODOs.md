# TODOs

## Decisions outstanding

- [x] TypeScript API framework — **NestJS**
- [x] Contract format — **Protobuf** for internal RPC + async events + bot orchestration events; **JSON Schema** for browser/API validation, admin/config payloads, plain JSON endpoints
- [x] Monorepo layout — use `apps/` (web, API), `services/` (gateway and other standalone services), `packages/` (shared TS libraries), plus `proto/` and `contracts/` for schema-first shared contracts
- [x] Local dev orchestration — **Docker Compose**
- [ ] Object storage provider for dev/staging

---

## Phase 0 — Repo & infrastructure scaffolding

- [ ] Init monorepo: `pnpm-workspace.yaml`, root `package.json`, `.npmrc`
- [ ] Configure Turborepo: `turbo.json` with build/lint/test pipelines
- [ ] `go.work` for Go multi-module layout (if needed)
- [ ] ESLint + Prettier config (shared, consumed by all TS packages)
- [ ] Docker Compose for local dev: PostgreSQL, Redis, NATS JetStream, MinIO
- [ ] `/.env.example` with all required variables
- [ ] CI skeleton: GitHub Actions workflows scoped by changed path
- [ ] OpenTelemetry collector config (local dev)

---

## Phase 0 — Shared contracts

- [ ] Choose and set up codegen toolchain (protoc / json-schema-to-ts / etc.)
- [ ] Define core event envelope schema (event type, producer, trace ID, timestamp)
- [ ] Define NATS subject naming convention
- [ ] Define message send / delivery / read / presence event schemas
- [ ] Define WebSocket client-server event contracts for gateway fan-out and acks
- [ ] Generate TS types and Go structs from contracts
- [ ] Wire codegen into Turborepo pipeline

---

## Phase 0 — Database

- [ ] Choose migration tool (e.g. Atlas, Flyway, golang-migrate)
- [ ] Initial schema migration: `organization`, `user`, `user_identity`, `device_session`
- [ ] Conversations schema: `conversation`, `conversation_member`
- [ ] Messaging schema: `message`, `message_delivery`, `message_read`
- [ ] Attachments schema: `attachment` (with `scan_status`, `preview_status`)
- [ ] Audit schema: `audit_event`, `notification_preference`
- [ ] Conversation-level read cursor model (`last_read_sequence_no`)
- [ ] Idempotency constraint for `(conversation_id, sender, client_message_id)`
- [ ] Monotonic per-conversation `sequence_no` allocation strategy and uniqueness constraint
- [ ] Indexes for conversation access patterns
- [ ] Seed script for local dev

---

## Phase 1 — Auth

- [ ] OIDC integration (provider-agnostic)
- [ ] Session model: device/session binding, short-lived access tokens, refresh rotation
- [ ] Token revocation support
- [ ] SAML fallback (can follow OIDC)

---

## Phase 1 — Core API (TypeScript)

- [ ] Project scaffold (`apps/api`)
- [ ] Health check endpoint
- [ ] Conversation CRUD (direct, group)
- [ ] Conversation membership management
- [ ] Message send (validate, write to PG, assign `sequence_no`, emit to NATS)
- [ ] Idempotent message send handling keyed by `client_message_id`
- [ ] Message history (paginated, per-conversation)
- [ ] Delivery ack endpoint
- [ ] Read cursor update endpoint / mark-as-read flow
- [ ] Unread count queries
- [ ] File metadata endpoints (upload permission, download)
- [ ] Per-operation authorization middleware (never trust client membership state)
- [ ] OpenTelemetry instrumentation

---

## Phase 1 — Realtime Gateway (Go)

- [ ] Project scaffold (`services/gateway`)
- [ ] WebSocket upgrade + connection lifecycle
- [ ] Auth token validation on connect
- [ ] NATS JetStream consumer — fan-out to connected clients
- [ ] Delivery ack path back to Core API
- [ ] Heartbeat / ping-pong
- [ ] Reconnect replay from last seen `sequence_no`
- [ ] Session resumption support after transient disconnects
- [ ] Graceful shutdown + drain
- [ ] OpenTelemetry instrumentation

---

## Phase 1 — Frontend (Next.js)

- [ ] Project scaffold (`apps/web`)
- [ ] OIDC login flow
- [ ] Conversation list
- [ ] Message thread view
- [ ] Message send (generate UUIDv7 `client_message_id`, optimistic UI)
- [ ] WebSocket client (connect to gateway, handle fan-out events)
- [ ] Deduplication on `client_message_id`
- [ ] Read cursor / mark-as-read behavior
- [ ] Unread badge / counts
- [ ] File upload UI
- [ ] Browser notifications

---

## Phase 1 — File Service

- [ ] Upload permission + pre-signed URL generation
- [ ] Virus scan integration (async, update `scan_status`)
- [ ] Thumbnail generation for images
- [ ] Download endpoint (auth-gated)

---

## Phase 1 — Notification Service

- [ ] Browser push (Web Push API)
- [ ] Desktop notifications
- [ ] Email fallback notifications
- [ ] DND / preference model

---

## Phase 1 — Admin

- [ ] User management (list, deactivate)
- [ ] Group management
- [ ] Audit event write path (from Core API)
- [ ] Basic audit log read API

---

## Phase 1 — CI/CD

- [ ] Per-service Docker images
- [ ] Changed-path triggers (skip unaffected services)
- [ ] Integration test stage (web + API + gateway running together)
- [ ] Secrets management approach documented

---

## Phase 2

- [ ] Message edit / delete (soft delete, edit history)
- [ ] Replies / quotes
- [ ] Presence indicators (Redis-backed)
- [ ] Typing indicators (ephemeral, Redis-backed)
- [ ] Local offline cache / reconnect recovery for recent conversations
- [ ] Full-text search
- [ ] Retention policies
- [ ] Mentions (`@user`)
- [ ] Tauri 2 Windows desktop wrapper

---

## Phase 3

- [ ] Bot orchestrator scaffold
- [ ] LLM integration + safety policy enforcement
- [ ] Compliance exports / legal hold
- [ ] DLP
- [ ] Search index service / dedicated indexing pipeline (if PostgreSQL FTS is no longer sufficient)
- [ ] Mobile apps
