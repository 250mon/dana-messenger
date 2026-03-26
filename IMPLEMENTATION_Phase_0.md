# Implementation — Phase 0: Repo & Infrastructure Scaffolding

Phase 0 produces no application business logic. Its output is a fully wired monorepo skeleton that every subsequent phase builds on top of. Everything here is a prerequisite for Phase 1.

Version baseline for this document, as of March 26, 2026:
- Node.js 24 LTS
- Go 1.26
- PostgreSQL 18
- Redis 8
- NATS 2.12
- OpenTelemetry Collector 0.147.x
- Next.js 16

---

## Directory Layout (target state after Phase 0)

```
dana-messenger/
├── apps/
│   ├── web/                  # Next.js frontend (scaffold in Phase 1)
│   └── api/                  # NestJS core API (scaffold in Phase 1)
├── services/
│   └── gateway/              # Go realtime gateway (scaffold in Phase 1)
├── packages/
│   ├── eslint-config/        # Shared ESLint config
│   ├── contracts-ts/         # Generated TS types from JSON Schema
│   ├── tsconfig/             # Shared TypeScript base configs
│   └── otel-config/          # Shared OTel bootstrap helpers (TS)
├── proto/                    # Protobuf source files
├── contracts/                # JSON Schema source files
├── infra/
│   ├── db/
│   │   ├── migrations/
│   │   └── seed.sql
│   └── otel/
│       └── otel-collector-config.yaml
├── scripts/
│   └── codegen.sh
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── integration.yml
├── docker-compose.yml
├── docker-compose.override.yml   # local developer overrides (gitignored)
├── .env.example
├── pnpm-workspace.yaml
├── package.json              # root workspace package
├── .npmrc
├── turbo.json
├── go.work                   # Go workspace file
├── .eslintrc.js              # root ESLint config (delegates to packages/eslint-config)
├── .prettierrc.js
└── CLAUDE.md
```

---

## 1. Monorepo Bootstrap

### 1.1 `pnpm-workspace.yaml`

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### 1.2 Root `package.json`

```json
{
  "name": "dana-messenger",
  "private": true,
  "engines": {
    "node": ">=24",
    "pnpm": ">=10"
  },
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev --parallel",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "test:integration": "turbo run test:integration",
    "typecheck": "turbo run typecheck",
    "codegen": "./scripts/codegen.sh",
    "format": "prettier --write \"**/*.{ts,tsx,js,json,md}\" --ignore-path .gitignore"
  },
  "devDependencies": {
    "turbo": "latest",
    "prettier": "^3.0.0",
    "typescript": "^5.0.0"
  }
}
```

### 1.3 `.npmrc`

```ini
auto-install-peers=true
strict-peer-dependencies=false
shamefully-hoist=false
```

---

## 2. Turborepo

### `turbo.json`

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "outputs": []
    },
    "typecheck": {
      "dependsOn": ["^build"],
      "outputs": []
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": ["coverage/**"]
    },
    "test:integration": {
      "dependsOn": ["build"],
      "cache": false,
      "outputs": []
    },
    "codegen": {
      "inputs": ["proto/**", "contracts/**"],
      "outputs": [
        "apps/*/src/generated/**",
        "packages/contracts-ts/src/**",
        "services/gateway/gen/**"
      ]
    }
  }
}
```

The `codegen` task is declared here so all packages that emit generated artifacts can depend on it via `"dependsOn": ["codegen"]`.
Use repo-relative paths in `inputs` and `outputs`; Turbo does not resolve `../../` globs from the repo root.

---

## 3. Shared TypeScript Packages

### 3.1 `packages/tsconfig`

Provides base `tsconfig` files consumed by `apps/` and `packages/`.

**`packages/tsconfig/package.json`**
```json
{
  "name": "@dana/tsconfig",
  "private": true,
  "version": "0.0.0",
  "files": ["*.json"]
}
```

**`packages/tsconfig/base.json`**
```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

**`packages/tsconfig/nextjs.json`** — extends base for Next.js apps.

**`packages/tsconfig/nestjs.json`** — extends base, adds `"emitDecoratorMetadata": true`, `"experimentalDecorators": true`.

### 3.2 `packages/eslint-config`

Shared ESLint rules consumed by all TS packages.

```json
{
  "name": "@dana/eslint-config",
  "private": true,
  "version": "0.0.0",
  "main": "index.js",
  "peerDependencies": {
    "eslint": "^8.0.0",
    "typescript": "^5.0.0"
  },
  "dependencies": {
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "eslint-config-prettier": "^9.0.0"
  }
}
```

`index.js` exports a base config object. Each app/package's `.eslintrc.js` does:
```js
module.exports = { extends: ['@dana/eslint-config'] };
```

---

## 4. Go Workspace

Create `go.work` at the repo root once the Go service directories exist:

```
go 1.26

use ./services/gateway
```

At Phase 0 the gateway directory may not yet exist. Initialize `go.work` as a placeholder and add the `use` directive when `services/gateway/go.mod` is created in Phase 1.

---

## 5. Docker Compose — Local Development

### `docker-compose.yml`

Defines the four infrastructure dependencies that all services rely on. Application services themselves are added in Phase 1 as Dockerfiles are created.

```yaml
version: '3.9'

services:
  postgres:
    image: postgres:18.3-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: dana
      POSTGRES_PASSWORD: dana_dev_password
      POSTGRES_DB: dana_messenger
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U dana']
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:8-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    ports:
      - '6379:6379'
    volumes:
      - redis_data:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 5s
      timeout: 5s
      retries: 10

  nats:
    image: nats:2.12-alpine
    restart: unless-stopped
    command: '-js -m 8222'
    ports:
      - '4222:4222'   # client
      - '8222:8222'   # monitoring
    healthcheck:
      test: ['CMD', 'wget', '--spider', '-q', 'http://localhost:8222/healthz']
      interval: 5s
      timeout: 5s
      retries: 10

  minio:
    image: minio/minio:latest
    restart: unless-stopped
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin_dev_password
    ports:
      - '9000:9000'   # S3 API
      - '9001:9001'   # console
    volumes:
      - minio_data:/data
    healthcheck:
      test: ['CMD', 'curl', '-f', 'http://localhost:9000/minio/health/live']
      interval: 10s
      timeout: 5s
      retries: 5

  migrate:
    image: migrate/migrate:latest
    profiles: ['tools']
    volumes:
      - ./infra/db/migrations:/migrations:ro
    entrypoint:
      [
        'migrate',
        '-path',
        '/migrations',
        '-database',
        'postgresql://dana:dana_dev_password@postgres:5432/dana_messenger?sslmode=disable'
      ]
    depends_on:
      postgres:
        condition: service_healthy

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.147.0
    restart: unless-stopped
    volumes:
      - ./infra/otel/otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro
    ports:
      - '4317:4317'   # OTLP gRPC
      - '4318:4318'   # OTLP HTTP
      - '8888:8888'   # collector metrics
    depends_on:
      - postgres

volumes:
  postgres_data:
  redis_data:
  minio_data:
```

`docker-compose.override.yml` is gitignored and allows developers to override ports or bind-mount local binaries without touching the shared file.
The `migrate` service is a tooling container, so keep it behind a Compose profile and invoke it explicitly with `docker compose --profile tools run --rm migrate up`.

---

## 6. Environment Variables

### `.env.example`

```dotenv
# --- PostgreSQL ---
DATABASE_URL=postgresql://dana:dana_dev_password@localhost:5432/dana_messenger

# --- Redis ---
REDIS_URL=redis://localhost:6379

# --- NATS ---
NATS_URL=nats://localhost:4222

# --- Object Storage (MinIO in dev, S3-compatible) ---
OBJECT_STORAGE_ENDPOINT=http://localhost:9000
OBJECT_STORAGE_ACCESS_KEY=minioadmin
OBJECT_STORAGE_SECRET_KEY=minioadmin_dev_password
OBJECT_STORAGE_BUCKET=dana-attachments
OBJECT_STORAGE_REGION=us-east-1
OBJECT_STORAGE_FORCE_PATH_STYLE=true

# --- Auth (OIDC) ---
OIDC_ISSUER=https://your-idp.example.com
OIDC_CLIENT_ID=dana-messenger
OIDC_CLIENT_SECRET=changeme

# --- JWT / Session ---
JWT_SECRET=dev-jwt-secret-change-in-production
JWT_ACCESS_TOKEN_TTL=900          # 15 minutes
JWT_REFRESH_TOKEN_TTL=604800      # 7 days

# --- Core API ---
API_PORT=3001
API_BASE_URL=http://localhost:3001

# --- Realtime Gateway ---
GATEWAY_PORT=3002
GATEWAY_BASE_URL=ws://localhost:3002

# --- Frontend ---
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_GATEWAY_URL=ws://localhost:3002

# --- OpenTelemetry ---
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=dana-messenger
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=development
```

Commit `.env.example`. Never commit `.env` or `.env.local`.

---

## 7. OpenTelemetry Collector — Local Dev

### `infra/otel/otel-collector-config.yaml`

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024

exporters:
  # Print traces and logs to stdout in dev — replace with real backends in staging/prod
  debug:
    verbosity: detailed

  # Prometheus metrics endpoint for local scraping
  prometheus:
    endpoint: '0.0.0.0:8889'

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus, debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

In staging/production, swap the `debug` exporter for the chosen backend (Jaeger, Tempo, Datadog, etc.) without changing application code.

---

## 8. Shared Contracts

### 8.1 Decision: Protobuf for internal events, JSON Schema for HTTP/browser

| Boundary | Format | Rationale |
|---|---|---|
| NATS JetStream events | Protobuf | Compact, versioned, strongly typed; both Go and TS consume generated code |
| Internal gateway RPC | Protobuf | Same toolchain, same guarantees |
| HTTP REST API | JSON + JSON Schema validation | Easier browser integration; human-readable for debugging |
| WebSocket frames (gateway<->client) | JSON (JSON Schema validated) | Browser clients; no Protobuf in the browser transport layer |
| Admin / config payloads | JSON Schema | Flexible, schema-validated |

### 8.2 Codegen Toolchain

Install at the repo root:

```
protoc                         # Protobuf compiler
protoc-gen-go                  # Go structs + gRPC
protoc-gen-go-grpc
protoc-gen-ts_proto            # TypeScript (ts-proto, NestJS-compatible output)
```

For JSON Schema to TypeScript: `json-schema-to-typescript` (`json2ts`).

Wire codegen into a root-level `scripts/codegen.sh` and into the Turborepo `codegen` pipeline task.

### 8.3 Core Event Envelope (`proto/common/envelope.proto`)

```protobuf
syntax = "proto3";
package dana.common;
option go_package = "github.com/your-org/dana-messenger/services/gateway/gen/common";

import "google/protobuf/timestamp.proto";

message EventEnvelope {
  string event_id        = 1;  // UUIDv7
  string event_type      = 2;  // e.g. "message.created"
  string producer        = 3;  // service name
  string trace_id        = 4;  // OTel trace ID
  string span_id         = 5;  // OTel span ID
  google.protobuf.Timestamp occurred_at = 6;
  string schema_version  = 7;  // semver string, e.g. "1.0.0"
  bytes  payload         = 8;  // serialized inner event proto
}
```

Every NATS message carries this envelope. The `payload` field contains the serialized inner message (e.g., `MessageCreatedEvent`). Consumers decode the envelope, check `event_type`, then decode `payload` into the specific event type.

### 8.4 NATS Subject Naming Convention

```
dana.<org_id>.<domain>.<event_type>
```

Examples:
```
dana.*.message.created          # wildcard org — gateway consumer pattern
dana.org_abc123.message.created
dana.org_abc123.conversation.created
dana.org_abc123.member.added
dana.org_abc123.attachment.scanned
```

JetStream stream config:
- Stream name: `DANA_EVENTS`
- Subjects: `dana.>`
- Storage: file
- Retention: limits (7 days by default, overridable per org for compliance)
- MaxDeliver: 5 (retry budget for consumers before DLQ)

Ephemeral events (presence, typing) use Redis or gateway-local fan-out — they are **not** published to JetStream.

### 8.5 Core Event Schemas to Define in Phase 0

Define only the schemas required for Phase 1/MVP delivery in Phase 0. Do not pull Phase 2 edit/delete or Phase 3 bot-specific events into the initial contract set yet.

**Durable (Protobuf → JetStream):**
- `MessageCreatedEvent`
- `ConversationCreatedEvent`
- `MemberAddedEvent`
- `MemberRemovedEvent`
- `AttachmentScannedEvent`

**WebSocket client frames (JSON Schema → `contracts/`):**
- Client → Gateway: `SendMessageCommand`, `MarkReadCommand`, `SubscribeCommand`
- Gateway → Client: `MessageFanoutEvent`, `DeliveryAckEvent`, `ErrorFrame`

### 8.6 Generated Artifact Locations

```
proto/                          # source .proto files
contracts/                      # source JSON Schema files

apps/api/src/generated/         # ts-proto output for NestJS
services/gateway/gen/           # Go structs from protoc-gen-go
packages/contracts-ts/src/      # json-schema-to-typescript output
```

Commit generated files. Regenerate by running `pnpm codegen` from the root. The CI pipeline must verify generated files are up to date (`git diff --exit-code gen/` step).
The CI check should use a plain `git diff --exit-code` after regeneration because generated files live in multiple directories, not one shared `gen/` root.

---

## 9. Database — Migration Toolchain

### 9.1 Tool Selection

Use **`golang-migrate`** (`migrate` CLI + library):
- Single binary, no JVM dependency
- Works with PostgreSQL natively
- Integrates cleanly with both Go services and the TypeScript API (run as a sidecar or init container)
- Sequential numeric migrations (`000001_init.up.sql`, `000001_init.down.sql`)

Migrations live at `infra/db/migrations/`.

### 9.2 Migration Execution Strategy

- In local dev: `docker compose --profile tools run --rm migrate up`
- In CI: run migrations against the test database before integration tests
- In production: run migrations as a Kubernetes Job / ECS Task before deploying new API pods

### 9.3 Schema Migrations

Implement in order. Each is a separate migration file.

#### Migration 001 — Organizations & Users

```sql
-- 000001_org_user.up.sql

CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE organization (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name             TEXT NOT NULL,
  slug             TEXT NOT NULL UNIQUE,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  is_active        BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE "user" (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id  UUID NOT NULL REFERENCES organization(id),
  display_name     TEXT NOT NULL,
  email            TEXT NOT NULL,
  avatar_url       TEXT,
  is_active        BOOLEAN NOT NULL DEFAULT TRUE,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (organization_id, email)
);

CREATE INDEX user_org_idx ON "user"(organization_id);

CREATE TABLE user_identity (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID NOT NULL REFERENCES "user"(id),
  provider         TEXT NOT NULL,       -- e.g. 'oidc', 'saml'
  subject          TEXT NOT NULL,       -- IdP subject claim
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (provider, subject)
);

CREATE TABLE device_session (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID NOT NULL REFERENCES "user"(id),
  device_id        TEXT NOT NULL,
  refresh_token_hash TEXT NOT NULL,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at       TIMESTAMPTZ NOT NULL,
  revoked_at       TIMESTAMPTZ,
  last_seen_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  user_agent       TEXT
);

CREATE INDEX device_session_user_idx ON device_session(user_id);
```

#### Migration 002 — Conversations & Memberships

```sql
-- 000002_conversations.up.sql

CREATE TYPE conversation_type AS ENUM ('direct', 'group', 'channel', 'system', 'bot');
CREATE TYPE member_role       AS ENUM ('owner', 'admin', 'member');
CREATE TYPE visibility_type   AS ENUM ('private', 'public', 'org');

CREATE TABLE conversation (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id     UUID NOT NULL REFERENCES organization(id),
  type                conversation_type NOT NULL,
  title               TEXT,
  created_by          UUID REFERENCES "user"(id),
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_message_id     UUID,             -- FK added after message table
  last_activity_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  is_archived         BOOLEAN NOT NULL DEFAULT FALSE,
  visibility          visibility_type NOT NULL DEFAULT 'private'
);

CREATE INDEX conversation_org_activity_idx
  ON conversation(organization_id, last_activity_at DESC);

CREATE TABLE conversation_member (
  conversation_id     UUID NOT NULL REFERENCES conversation(id),
  user_id             UUID NOT NULL REFERENCES "user"(id),
  role                member_role NOT NULL DEFAULT 'member',
  joined_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  left_at             TIMESTAMPTZ,
  mute_state          BOOLEAN NOT NULL DEFAULT FALSE,
  notification_policy TEXT NOT NULL DEFAULT 'all',   -- 'all' | 'mentions' | 'none'
  PRIMARY KEY (conversation_id, user_id)
);

CREATE INDEX conversation_member_user_idx
  ON conversation_member(user_id, conversation_id);
```

#### Migration 003 — Messages

```sql
-- 000003_messages.up.sql

CREATE TYPE actor_type   AS ENUM ('user', 'bot', 'system');
CREATE TYPE message_type AS ENUM ('text', 'file', 'image', 'system', 'reply', 'bot');
CREATE TYPE message_status AS ENUM ('active', 'edited', 'deleted');

CREATE TABLE message (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id     UUID NOT NULL REFERENCES organization(id),
  conversation_id     UUID NOT NULL REFERENCES conversation(id),
  sender_actor_type   actor_type NOT NULL,
  sender_actor_id     UUID NOT NULL,
  client_message_id   UUID NOT NULL,
  message_type        message_type NOT NULL DEFAULT 'text',
  body                TEXT,
  rich_body_json      JSONB,
  reply_to_message_id UUID REFERENCES message(id),
  sequence_no         BIGINT NOT NULL,
  status              message_status NOT NULL DEFAULT 'active',
  metadata_json       JSONB,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  edited_at           TIMESTAMPTZ,
  deleted_at          TIMESTAMPTZ,

  -- Idempotency: one server message per (conversation, sender, client_message_id)
  UNIQUE (conversation_id, sender_actor_id, client_message_id),
  -- Ordering guarantee: sequence_no is unique and monotonic per conversation
  UNIQUE (conversation_id, sequence_no)
);

CREATE INDEX message_conversation_seq_idx
  ON message(conversation_id, sequence_no DESC);

CREATE INDEX message_sender_idx
  ON message(sender_actor_id, conversation_id);

-- Sequence counter table for conversation-local monotonic sequence_no
CREATE TABLE conversation_sequence (
  conversation_id     UUID PRIMARY KEY REFERENCES conversation(id),
  last_sequence_no    BIGINT NOT NULL DEFAULT 0
);

-- Add FK from conversation to last_message_id now that message table exists
ALTER TABLE conversation
  ADD CONSTRAINT fk_last_message
  FOREIGN KEY (last_message_id) REFERENCES message(id)
  DEFERRABLE INITIALLY DEFERRED;
```

**Sequence allocation function** (call inside the same transaction as the INSERT):

```sql
CREATE OR REPLACE FUNCTION next_conversation_sequence(p_conversation_id UUID)
RETURNS BIGINT
LANGUAGE plpgsql AS $$
DECLARE
  v_seq BIGINT;
BEGIN
  INSERT INTO conversation_sequence(conversation_id, last_sequence_no)
    VALUES (p_conversation_id, 1)
  ON CONFLICT (conversation_id)
    DO UPDATE SET last_sequence_no = conversation_sequence.last_sequence_no + 1
  RETURNING last_sequence_no INTO v_seq;
  RETURN v_seq;
END;
$$;
```

#### Migration 004 — Delivery & Read Cursors

```sql
-- 000004_delivery_read.up.sql

CREATE TYPE delivery_channel AS ENUM ('websocket', 'push', 'email');

CREATE TABLE message_delivery (
  message_id          UUID NOT NULL REFERENCES message(id),
  recipient_user_id   UUID NOT NULL REFERENCES "user"(id),
  delivered_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  delivery_channel    delivery_channel NOT NULL,
  PRIMARY KEY (message_id, recipient_user_id)
);

-- Conversation-level read cursor (not per-message rows)
CREATE TABLE message_read (
  conversation_id     UUID NOT NULL REFERENCES conversation(id),
  user_id             UUID NOT NULL REFERENCES "user"(id),
  last_read_sequence_no BIGINT NOT NULL,
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (conversation_id, user_id)
);
```

#### Migration 005 — Attachments

```sql
-- 000005_attachments.up.sql

CREATE TYPE scan_status    AS ENUM ('pending', 'passed', 'blocked', 'error');
CREATE TYPE preview_status AS ENUM ('pending', 'ready', 'failed', 'unsupported');

CREATE TABLE attachment (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  message_id          UUID REFERENCES message(id),  -- nullable until message is posted
  uploader_user_id    UUID NOT NULL REFERENCES "user"(id),
  organization_id     UUID NOT NULL REFERENCES organization(id),
  storage_key         TEXT NOT NULL UNIQUE,
  original_filename   TEXT NOT NULL,
  content_type        TEXT NOT NULL,
  size_bytes          BIGINT NOT NULL,
  checksum_sha256     TEXT NOT NULL,
  scan_status         scan_status NOT NULL DEFAULT 'pending',
  scan_completed_at   TIMESTAMPTZ,
  preview_status      preview_status NOT NULL DEFAULT 'pending',
  preview_key         TEXT,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX attachment_message_idx ON attachment(message_id);
CREATE INDEX attachment_scan_status_idx ON attachment(scan_status)
  WHERE scan_status = 'pending';
```

#### Migration 006 — Audit & Notification Preferences

```sql
-- 000006_audit_notifications.up.sql

CREATE TABLE audit_event (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id  UUID NOT NULL REFERENCES organization(id),
  actor_type       actor_type NOT NULL,
  actor_id         UUID NOT NULL,
  action           TEXT NOT NULL,       -- e.g. 'message.deleted', 'member.removed'
  resource_type    TEXT NOT NULL,
  resource_id      UUID,
  metadata_json    JSONB,
  ip_address       INET,
  occurred_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX audit_event_org_idx ON audit_event(organization_id, occurred_at DESC);
CREATE INDEX audit_event_actor_idx ON audit_event(actor_id, occurred_at DESC);

CREATE TABLE notification_preference (
  user_id            UUID PRIMARY KEY REFERENCES "user"(id),
  dnd_enabled        BOOLEAN NOT NULL DEFAULT FALSE,
  dnd_start_time     TIME,             -- e.g. 22:00
  dnd_end_time       TIME,             -- e.g. 08:00
  push_enabled       BOOLEAN NOT NULL DEFAULT TRUE,
  email_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
  mention_always     BOOLEAN NOT NULL DEFAULT TRUE,
  updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 9.4 Local Dev Seed Script

`infra/db/seed.sql` — inserts one organization, a handful of users, and a direct conversation to make local development immediately usable. Never run in production.

---

## 10. CI Skeleton

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      web:     ${{ steps.filter.outputs.web }}
      api:     ${{ steps.filter.outputs.api }}
      gateway: ${{ steps.filter.outputs.gateway }}
      proto:   ${{ steps.filter.outputs.proto }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            web:
              - 'apps/web/**'
              - 'packages/**'
            api:
              - 'apps/api/**'
              - 'packages/**'
              - 'proto/**'
              - 'contracts/**'
            gateway:
              - 'services/gateway/**'
              - 'proto/**'
            proto:
              - 'proto/**'
              - 'contracts/**'

  lint-typecheck:
    needs: changes
    if: ${{ needs.changes.outputs.web == 'true' || needs.changes.outputs.api == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint typecheck

  test-ts:
    needs: changes
    if: ${{ needs.changes.outputs.web == 'true' || needs.changes.outputs.api == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run test

  test-go:
    needs: changes
    if: ${{ needs.changes.outputs.gateway == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: services/gateway/go.mod
      - run: cd services/gateway && go test ./...

  codegen-check:
    needs: changes
    if: ${{ needs.changes.outputs.proto == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      # Regenerate and fail if tracked files changed
      - run: pnpm codegen
      - run: git diff --exit-code
```

### `.github/workflows/integration.yml`

Runs on `main` and on PRs that touch the full stack. Spins up Docker Compose, runs migrations, and exercises the API + gateway together.

```yaml
name: Integration Tests

on:
  push:
    branches: [main]
  pull_request:
    paths:
      - 'apps/api/**'
      - 'services/gateway/**'
      - 'proto/**'
      - 'contracts/**'
      - 'infra/db/**'
      - 'docker-compose.yml'
      - '.github/workflows/integration.yml'

jobs:
  integration:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
      - run: docker compose up -d postgres redis nats minio
      - run: pnpm install --frozen-lockfile
      - name: Run DB migrations
        run: docker compose --profile tools run --rm migrate up
      - name: Run integration tests
        run: pnpm turbo run test:integration
        env:
          DATABASE_URL: postgresql://dana:dana_dev_password@localhost:5432/dana_messenger
          REDIS_URL: redis://localhost:6379
          NATS_URL: nats://localhost:4222
```

---

## 11. Phase 0 Completion Checklist

- [ ] `pnpm-workspace.yaml`, root `package.json`, `.npmrc` committed
- [ ] `turbo.json` with build / lint / typecheck / test / codegen pipelines
- [ ] `packages/tsconfig` with base, nextjs, nestjs configs
- [ ] `packages/eslint-config` with shared TS rules
- [ ] `docker-compose.yml` with postgres, redis, nats, minio, otel-collector
- [ ] `.env.example` with all required variables documented
- [ ] `infra/otel/otel-collector-config.yaml` (dev: debug exporter)
- [ ] `go.work` at repo root, or explicitly deferred until `services/gateway/go.mod` exists
- [ ] Protobuf toolchain installed and `scripts/codegen.sh` runnable
- [ ] `proto/common/envelope.proto` with `EventEnvelope` defined
- [ ] NATS subject convention documented and enforced in codegen output
- [ ] Core Phase 1 durable event schemas defined in `proto/`
- [ ] WebSocket frame schemas defined in `contracts/`
- [ ] Generated TS and Go artifacts committed under their target directories
- [ ] `infra/db/migrations/` with all six migration files
- [ ] `next_conversation_sequence()` PG function in migration 003
- [ ] `infra/db/seed.sql` for local dev
- [ ] `.github/workflows/ci.yml` with changed-path filters
- [ ] `.github/workflows/integration.yml` for full-stack tests
- [ ] `docker-compose.yml` includes a `migrate` service for CI and local dev
- [ ] All dev infra starts cleanly with `docker compose up -d`
- [ ] `pnpm codegen` runs cleanly from repo root
- [ ] `pnpm lint && pnpm typecheck` pass on empty packages
