Repository model

- single monorepo
  TypeScript app layer + Go gateway
- Next.js frontend
- TypeScript API
- Go realtime gateway
  JS/TS package manager
- pnpm workspaces, which are explicitly supported for multi-project repositories and are still a strong fit for workspace-based monorepos.
  JS/TS task runner
- Turborepo initially
- reconsider Nx if repo governance needs become stronger later
  Go
- native Go tooling
- optional go.work
- CI jobs scoped by path
  NATs JetStream
  CI/CD
- changed-path / affected-project pipelines
- separate service images and deployments
- integration test stage spanning web + API + gateway
  Shared contracts
- schema-first in /proto or /contracts
- generated TS and Go artifacts
