<p align="center">
  <img src=".github/assets/quark.svg" alt="Quark" width="200" />
</p>

<h1 align="center">Quark</h1>

<p align="center">
  Next.js apps with Quark Core infrastructure for auth, queues and security.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@usequark/quark-core"><img src="https://img.shields.io/npm/v/@usequark/quark-core?label=Quark%20Core" alt="Quark Core version" /></a>
  &nbsp;
  <a href="https://www.npmjs.com/package/@usequark/quark-create-app"><img src="https://img.shields.io/npm/v/@usequark/quark-create-app?label=Quark%20Create" alt="Quark Create version" /></a>
  &nbsp;
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/Node.js-24-brightgreen?logo=node.js&logoColor=white" alt="Node.js 24" /></a>
  &nbsp;
  <a href="https://nextjs.org"><img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js&logoColor=white" alt="Next.js 16" /></a>
  &nbsp;
  <a href="https://www.prisma.io"><img src="https://img.shields.io/badge/Prisma-7-4B60E2?logo=prisma&logoColor=white" alt="Prisma 7" /></a>
  &nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" /></a>
</p>

---

## Overview

Quark is a **Core-Only Registry** framework that provides:
- **Centralized infrastructure** via `@usequark/quark-core` (auth, queues, validation, errors)
- **Local business logic** (database schema, UI components, job handlers)
- **Zero-config scaffolding** via `@usequark/quark-create-app`
- **Monorepo structure** with Turborepo, Next.js 16, Prisma 7, and BullMQ

## Architecture

**Container view** — one diagram of the runtime, with the user and external dependencies:

![Container view: a Quark application — web, worker, Redis, PostgreSQL, S3-compatible storage and email provider](.github/assets/architecture.svg)

**Containers:** Web App (Next.js 16) · Worker (Node.js + BullMQ) · Redis · PostgreSQL · S3-compatible storage — plus the user actor and the external e-mail provider.

**Notation:** C4 — solid arrows are synchronous calls, dashed arrows are asynchronous queue flows; grey boxes are external systems.

Published packages come from npm; everything else is scaffolded source you own. Full rationale: [Architecture docs](./docs/ARCHITECTURE.md).

---

## Quick Start

All Quark packages are published on **npmjs.org** - no authentication required.

### 1. Create a project

```bash
npx @usequark/quark-create-app@latest my-project
```

The CLI will:
- Scaffold the project
- Generate secure `.env` secrets automatically
- Run `pnpm install`

**CLI Options:**

| Flag | Description |
|------|-------------|
| `--packages ui,jobs,pwa` | Optional packages to include at create time. `db`, `config`, and `ui` are always scaffolded. Mobile is post-creation: `npx quark add mobile` |
| `--signup enabled\|disabled` | Control public self-service signup |
| `--prompt "brief"` | Set the product brief for MAIN.md |
| `--harness <harness>` | Where embedded skills land: `opencode` (default), `claude`, or `copilot` |
| `--skip-install` | Skip pnpm install and Prisma generate |
| `--skip-docker` | Skip Docker orphan-volume cleanup |

Providing any config option automatically skips interactive prompts. `--no-prompts` is deprecated: options now skip prompts on their own.

### 2. Run development

```bash
cd my-project
docker compose up -d
pnpm db:migrate
pnpm dev
```

🎉 **Open http://localhost:3000**

### Deployment note

Quark's generated web app uses a Next.js standalone deploy path for container platforms. For Docker, Railway, and other self-hosted container deployments, the web process must bind `HOSTNAME=0.0.0.0` so it listens on the container interface instead of `localhost`.

Scaffolded projects already include this in the generated web Dockerfile, `.railway/railway.ts`, and `.env.railway.example`. If a deploy starts but is unreachable externally, check `HOSTNAME` first and let the platform provide `PORT`.

---

## This site runs on Quark

**Live: <https://usequark.dev>**

`usequark.dev` is not a hand-written site. It is a Quark project, scaffolded from
the published CLI and deployed on Railway — the same `web` + `worker` pair, the
same Prisma schema, the same auth, that you get:

```bash
npx @usequark/quark-create-app quark-site
```

What that proves, and what it does not:

- **It runs the published tarball**, not this monorepo. `apps/web` here depends on
  `@usequark/quark-core` via `workspace:*`, so deploying this repo would test the
  source tree instead of what you install.
- **Postgres and Redis are real**, provisioned by `railway add --database`, with
  migrations running as a `preDeploy` step before traffic switches.
- **A cold clone is the whole pitch.** `rm -rf && npx @usequark/quark-create-app@latest`
  is the proof the CLI works; the site is that proof, running.

---

## Start Here

- **[Start Here](./docs/START_HERE.md)** - the current onboarding path for creating, running, and learning a Quark project
- **[First Feature Guide](./docs/FIRST_FEATURE.md)** - add your first domain model, query helper, and page without reverse-engineering the scaffold
- **[Documentation Index](./docs/INDEX.md)** - the full map of reference docs, feature guides, and planning docs

## UI References

- **[UI package README](./packages/ui/README.md)** - the supported component surface and props
- **[Landing page](./apps/web/src/app/page.js)** - the production-style public route built from the shared UI package

---

## What Quark Gives You

**Always scaffolded:** `db` (Prisma), `config` (env validation), `ui` (Tailwind primitives)

**Optional packages:** `jobs` (pulls in `apps/worker`), `pwa`, `mobile`

**Built on demand:** Domain systems are not scaffolded packages. Every project ships embedded skills that teach your AI tool to build them. Bundled skills cover `payment`, `ecommerce` (catalog, cart, checkout), and `i18n`, plus the `add-model`, `add-endpoint`, and `add-dashboard` workflow skills.

Skills land in the harness directory you chose with `--harness`: `.opencode/skills/`, `.claude/skills/`, or `.github/skills/`.

---

## Deploy

```bash
npx quark deploy railway
```

Generates a Railway IaC file at `.railway/railway.ts`, provisions PostgreSQL and Redis, applies the config, and deploys the `web` and `worker` services with migrations running before traffic switches.

```bash
npx quark deploy status     # current service state
npx quark deploy inspect    # applied config per service
```

📖 **See [Deploying to Railway](./docs/DEPLOY_RAILWAY.md)** for the full guide.

---

## Security Features

Quark includes production-ready security features:

- 🔒 **CSRF Protection** - Token-based protection for state-changing requests
- 🚦 **Rate Limiting** - Redis-backed when `REDIS_URL` is set (shared budget across instances), in-memory otherwise; the shipped proxy wires the core limiter in and fails closed
- 📏 **Request Size Limits** - Configurable payload restrictions (2MB API, 10MB uploads)
- 🛡️ **Security Headers** - HSTS, X-Frame-Options, CSP, X-Content-Type-Options
- 🌐 **CORS** - Environment-based origin control
- 🔐 **Bcrypt** - Password hashing with 12 rounds
- ✅ **Zod** - Input validation on all endpoints

📖 **Read more**: [Security Guide](./docs/SECURITY_FEATURES.md)

---

## Using Quark Packages (CLI and Local Packages)

Quark ships infrastructure through the registry and keeps business logic local:

- **Registry:** `@usequark/quark-core` (auth, queues, validation, errors)
- **Local packages:** `packages/db`, `packages/ui`, `packages/jobs`, `packages/config`

**Database:** Quark provides core models (User, Account, Session, VerificationToken, Job, File, AuditLog) but **does not include domain models**. You define your own: products (ecommerce), posts (CMS), contact forms (brochure sites), workspaces (SaaS), etc.

📖 **See [Domain Model Examples](./docs/EXAMPLES.md)** for reference patterns (blog posts, products, contact forms, workspaces)

Example usage in your app:

```javascript
import { authOptions } from "@usequark/quark-core";
import { prisma } from "@yourapp/db";
```

To update infrastructure in a project:

```bash
pnpm update @usequark/quark-core
npx @usequark/quark-create-app update --scaffold-check
npx @usequark/quark-create-app update --scaffold-check --fail-on-drift
```

---

## Maintainers

```bash
cp .env.example .env

# Install dependencies
pnpm install

docker compose up -d
pnpm db:generate
pnpm dev
```

## Development

- **Cleanup check**: `pnpm clean:check`
- **Cleanup build artifacts**: `pnpm clean`
- **Cleanup build artifacts + temp workspaces**: `pnpm clean:deep`
- **Dev auto-clean opt-out**: `QUARK_SKIP_AUTO_CLEAN=1 pnpm dev`
- **Linting**: `pnpm lint`
- **Testing**: `pnpm test`
- **Building**: `pnpm build`

### Publishing Updates

This project uses [Changesets](https://github.com/changesets/changesets) for automated versioning, changelogs, and npm publishing.

#### Adding a changeset

After making changes to publishable packages (`@usequark/quark-core`, `@usequark/quark-create-app`):

```bash
pnpm changeset
```

This creates a `.changeset/<hash>.md` file describing the change and bump type (patch/minor/major). Commit it with your code.

#### Release flow

1. Push to `main` with a changeset → the Release workflow opens a **"Version Packages"** PR that bumps versions and updates `CHANGELOG.md`
2. Merge the PR → packages are published to npm, git tags and GitHub Releases are created automatically

#### No-release changes

For changes that don't need a release (docs, CI, tests):

```bash
pnpm changeset --empty
```

#### Available scripts

- `pnpm changeset` - add a changeset
- `pnpm version-packages` - bump versions & update changelogs (local)
- `pnpm release` - publish changed packages to npm (local)

> **Note:** Publishing is handled automatically by CI. The local scripts are for debugging only.

## Documentation

- **[Start Here](./docs/START_HERE.md)** - Current onboarding path for new Quark projects
- **[First Feature Guide](./docs/FIRST_FEATURE.md)** - End-to-end walkthrough for adding a real domain feature
- **[Documentation Index](./docs/INDEX.md)** - Start here to navigate all documentation
- **[Developer Guide](./copilot-instructions.md)** - Setup, conventions, and workflows
- **[Architecture](./docs/ARCHITECTURE.md)** - Core design patterns and distribution model
- **[API Reference](./docs/API.md)** - API documentation and endpoints
- **[Security Guide](./docs/SECURITY_FEATURES.md)** - Security features, checklists, and incident response
- **[Security Policy](./SECURITY.md)** - How to report a vulnerability
- **[Usage Guide](./docs/QUARK_USAGE.md)** - Full development and CLI workflow
- **[Maintainability Guide](./docs/MAINTAINABILITY.md)** - Code style and best practices
- **[Design Notes](./docs/DESIGN_NOTES.md)** - Accepted architectural direction and design decisions
- **[Ecosystem report](./docs/ECOSYSTEM.md)** - Design review, competitive landscape, and where Quark fits

## Contributing

Quark is open source and contributions are welcome.

- **[Contributing Guide](./CONTRIBUTING.md)** - Setup, conventions, and the change workflow
- **[Code of Conduct](./CODE_OF_CONDUCT.md)** - Expected behaviour in all project spaces
- **[Security Policy](./SECURITY.md)** - Report vulnerabilities privately, not as a public issue
- **[Support](./SUPPORT.md)** - Where to ask questions and how to report bugs

A changeset is required for any change that affects a published package:

```bash
pnpm changeset
```

Run `pnpm lint` and `pnpm test` before opening a pull request. Note that
`packages/cli/templates/` is **generated** from monorepo source — edit the source
file, then run `pnpm --filter @usequark/quark-create-app sync-templates`. See
[AGENTS.md](./AGENTS.md) for the full set of project rules.

## License

MIT — see [LICENSE](./LICENSE).
