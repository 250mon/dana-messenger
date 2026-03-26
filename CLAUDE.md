# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

This project is in the **design/planning phase**. The architecture is documented in `PLAN.md`. No implementation code exists yet. `TODOs.md` is available for task tracking.

## Repo Structure

Single **monorepo**. Shared contracts live in `/proto` or `/contracts` (schema-first; generated TS and Go artifacts committed or generated at build time).

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (TypeScript) |
| Core API | TypeScript — NestJS |
| Realtime Gateway | Go |
| Database | PostgreSQL 18 (source of truth) |
| Cache / ephemeral state | Redis 8 |
| Message bus | NATS JetStream 2.12 |
| Object storage | S3-compatible / Azure Blob / GCS / MinIO |
| Observability | OpenTelemetry Collector 0.147.x + backend |
| Auth | OIDC (preferred) / SAML enterprise SSO |
| Desktop (future) | Tauri 2 (Windows, reuses the web frontend) |

## Tooling

| Concern | Tool |
|---|---|
| JS/TS package manager | pnpm workspaces (v10 line) |
| JS/TS task runner | Turborepo (reconsider Nx if governance needs grow) |
| Go | Native Go tooling on Go 1.26; optional `go.work` for multi-module layout |
| CI/CD | Changed-path / affected-project pipelines; separate service images and deployments; integration test stage spanning web + API + gateway |

## Architecture

### Critical Design Decision

The realtime gateway is a **separate Go service**, not embedded in Next.js or the TypeScript API. This is the single most important architectural constraint:
- Next.js handles the web UI and BFF patterns
- The Go gateway handles persistent WebSocket connections, fan-out, presence, typing indicators, and delivery events
- Decoupling the UI delivery plane from the messaging control plane is intentional

### Service Decomposition

1. **Frontend / BFF** — web UI, session bootstrap, aggregate read APIs
2. **Realtime Gateway (Go)** — WebSocket connections, presence, typing, delivery acks; subscribes to NATS JetStream and fans out to connected clients
3. **Messaging Core API (TypeScript)** — conversations, memberships, message history, permissions, file metadata
4. **File Service** — upload permissions, virus scanning, thumbnail generation, downloads
5. **Notification Service** — browser/desktop/email push, DND logic
6. **Admin / Audit Service** — retention policies, exports, moderation, compliance
7. **Bot Orchestrator** (future) — LLM integration, safety policy enforcement

### Shared Contracts

Schema-first. Both the TypeScript API and Go gateway consume generated artifacts — never hand-write the wire format in each service independently.

| Format | Used for |
|---|---|
| Protobuf (`/proto`) | Internal RPC, async NATS events, future bot orchestration events |
| JSON Schema (`/contracts`) | Browser/API validation, admin & config payloads, plain JSON endpoints |

### Message Send Flow

1. Client generates a UUIDv7 `client_message_id` for idempotency
2. Core API validates identity, conversation membership, and attachments
3. Message written to PostgreSQL inside a transaction; per-conversation `sequence_no` assigned
4. Domain event emitted to NATS JetStream
5. Realtime gateway consumes the event and fans out to connected recipients
6. Sender receives an ack with the server-assigned `message_id` and `sequence_no`

Delivery semantics: **at-least-once fan-out**. Clients must deduplicate on `client_message_id`.

### Key Domain Rules

- Message ordering is **per-conversation** (not global)
- `client_message_id` is the idempotency key for message sends
- Soft deletes for messages (edit history preserved)
- Authorization is checked on every operation server-side — never trust client-provided membership state
- Bots are first-class actors (`actor_type: bot`) in the same model as users
- Redis holds only ephemeral state; PostgreSQL is the durable source of truth

### Database Schema Highlights (PostgreSQL)

Core tables: `organization`, `user`, `user_identity`, `device_session`, `conversation` (types: direct/group/channel/system/bot), `conversation_member` (roles: owner/admin/member), `message`, `message_delivery`, `message_read`, `attachment` (with `scan_status`, `preview_status`), `audit_event`, `notification_preference`.

### MVP Scope (Phase 1)

SSO login, direct & group chat, message history, delivery acks, unread counts, file upload/download, browser/desktop notifications, admin user/group management, audit logging, bot-compatible actor model.

### Phase 2

Message edit/delete, replies/quotes, presence/typing indicators, search, retention policies, mentions, desktop wrapper (Tauri).

### Phase 3

Bot orchestration & LLM integration, compliance exports/legal hold, DLP, mobile apps.
