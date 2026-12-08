# Quark: Purpose and Place in the Ecosystem

2026-12-04 · Method: every Quark-specific claim is cited at `path:line` and was verified against this checkout; no live web access was available, so all third-party facts are labeled *model knowledge*.

## BLUF

Quark is a "Core-Only Registry" framework — a maintained npm infrastructure library plus a zero-config scaffold with embedded agent skills — for AI-assisted Next.js products, and it deliberately sits between framework-as-dependency and one-shot boilerplate: infra updates arrive via `pnpm update`, domain code stays local (README.md:29-33, docs/ARCHITECTURE.md:9-17; category comparison = model knowledge).

## Purpose and place

- **Purpose.** Quark is a bootstrapping + maintenance layer for AI-assisted Next.js products: it hands a project a maintained infrastructure library (auth, queues, validation, errors, security middleware) while the builder keeps the database schema, UI and business logic as local source (README.md:29-33, README.md:180-185).
- **Position.** It sits deliberately between framework-as-dependency and one-shot boilerplate — infrastructure updates arrive by `pnpm update @usequark/quark-core`, and domain code never merges upstream (docs/ARCHITECTURE.md:9-17, README.md:196-202).
- **Ecosystem role.** It is not a platform: no hosted backend, no admin product, no domain packages — it is a scaffold + npm library + deploy helper (Railway), closest to a maintained starter such as create-t3-app but with a registry/scaffold split (README.md:145-151, docs/DESIGN_NOTES.md:104-105; comparison basis = model knowledge).
- **Distinctive bet.** Domain knowledge ships as agent skills (`.opencode/.claude/.github/skills`) rather than scaffolded packages, targeting AI "vibe-coder" workflows, with a two-view CLI — interactive for humans, deterministic flags for agents (README.md:139-141, docs/DESIGN_NOTES.md:28-33, docs/DESIGN_NOTES.md:69, docs/DESIGN_NOTES.md:80).
- **Proof point.** usequark.dev is itself scaffolded from the published CLI and deployed on Railway — the published tarball is the dogfood target, not this monorepo's source tree (README.md:96-116).
- **Honest limit.** Quality is concentrated, not battle-tested: the product surface is small (7 DB models, 3 required packages, 4 worker handlers), and model output quality now depends substantially on prose skills that no test executes (docs/DESIGN_NOTES.md:144, packages/db/prisma/schema.prisma:24-164, packages/cli/src/index.js:21, apps/worker/src/handlers/index.js:15-20; the "battle-tested" judgement is inference from those counts).

## Design review

### What Quark is designed to do

Quark is a "Core-Only Registry" framework: centralized infrastructure (auth, queues, validation, errors) ships from npm as `@usequark/quark-core`, while business logic (db schema, UI, job handlers) is scaffolded into the app's own monorepo (README.md:29-33, README.md:133-137). Scaffolding is zero-config via `@usequark/quark-create-app` on Turborepo, Next.js 16, Prisma 7, BullMQ (README.md:29-33). Its stated posture is "Quark = the backend contract + agent context. The AI = the frontend" (docs/DESIGN_NOTES.md:22-26).

### The Core-Only Registry split

Design: publish one infra library, scaffold everything domain-shaped. `packages/core/package.json:29-52` lists 22 export entries — the root plus 21 subpaths (`./auth`, `./queue`, `./redis`, `./errors`, `./stripe`, `./testing`, …), matching the "21 subpath exports" claim (docs/ARCHITECTURE.md:77). Core genuinely avoids Prisma: it has no `prisma` or `next-auth` dependency — runtime deps are `bcryptjs`, `busboy`, `bullmq`, `ioredis`, `nodemailer`, `zod` (packages/core/package.json:53-60), with `@aws-sdk/*`, `pg`, `stripe` as optional peers (:61-80). `createPrismaClient(ClientClass)` is a factory taking the app's generated client (docs/ARCHITECTURE.md:83-88), and the schema parser is hand-rolled so it avoids `@prisma/internals` for serverless/edge (packages/core/src/admin.js:4-9). The `./auth` module imports only sibling modules (packages/core/src/auth/index.js:6-7) — NextAuth itself is wired app-side with `PrismaAdapter` (apps/web/src/lib/auth.js:1-9, :57-60, :136, :145). Why: bug fixes and security patches propagate via `pnpm update` while schema/UI stay app-owned (docs/ARCHITECTURE.md:104-117).

### Scaffolding and the generated-template pipeline

Source → templates → npm → scaffold: `packages/cli/scripts/sync-templates.js` copies monorepo source (`apps/web`, `apps/worker`, `packages/db`, `packages/config`, `packages/ui`, `packages/jobs`) into `packages/cli/templates/`, applying transforms and preserving `TEMPLATE_ONLY` files (packages/cli/scripts/sync-templates.js:3-24, :59-98). Drift controls are threefold: `sync-templates:check` dry-run (packages/cli/package.json:43-44), a pre-commit hook that re-syncs only when staged files touch source dirs (package.json:63), and a dedicated `src/scaffold-drift.test.js` in the CLI test script (packages/cli/package.json:47). `REQUIRED_PACKAGES = ["db", "config", "ui"]` (packages/cli/src/index.js:21); optional features are `ui, jobs, pwa, mobile` via `FEATURE_META` (packages/cli/src/index.js:1746-1751). The shipped command surface is: root `create` with `--no-prompts`, `--packages`, `--prompt`, `--harness` (packages/cli/src/index.js:603-626), plus `add` (:2244), `skill` (:2668), `update` (:2751), `deploy railway|inspect|status` (:2942-2996) — the two-view claim (docs/DESIGN_NOTES.md:80) is evidenced by interactive `prompts` calls (packages/cli/src/index.js:663, :976) sitting behind the same flag-driven deterministic path.

### Domain logic as AI skills instead of packages

The distinctive bet: verticals are markdown, not packages. 10 skill directories ship in the template at `packages/cli/templates/base-project/skills/` — `add-model`, `add-endpoint`, `add-dashboard`, `payment`, `i18n`, `ecommerce` + 3 sub-skills, and a `quark-skills` index (README.md:139; directory listing of `packages/cli/templates/base-project/skills/`). Domain skills are substantial (payment/SKILL.md 280 lines, ecommerce/SKILL.md 224, i18n/SKILL.md 211) while workflow skills are ~28 lines; each skill states patterns and workflow (packages/cli/templates/base-project/skills/add-model/SKILL.md:16-28), and the index explicitly says "No starter code is scaffolded; the AI generates it from the skill" (packages/cli/templates/base-project/skills/quark-skills/SKILL.md:20). Bootstrap is `MAIN.md` → `CLAUDE.md` → `docs/` → skills (docs/DESIGN_NOTES.md:66-69; packages/cli/templates/base-project/MAIN.md:5-10). What was removed: `admin`, `bookings`/`crm`/`cms`/`ai` packages — status "removed" in the package table (docs/DESIGN_NOTES.md:104-105), decisions D3/D9 moot (docs/DESIGN_NOTES.md:81, :87), reference verticals archived (docs/DESIGN_NOTES.md:64). Skills land in `.opencode/skills`, `.claude/skills`, `.github/skills` via `--harness` (packages/cli/src/index.js:25-30).

### Runtime shape

- **Web** (Next.js 16): `apps/web/src/proxy.js` runs a metrics guard (:32-51), Redis-or-memory rate limiting that fails closed (:53-103) at 100 req/15min for API and 5 for auth (:142-148), body-size limits (:206-249), CORS (:173-184), and security headers incl. CSP (:193-201). CSRF is per-route `withCsrfProtection`, not in the proxy (apps/web/src/app/api/auth/register/route.js:5, :16; docs/SECURITY_FEATURES.md:353). Auth is NextAuth + PrismaAdapter + Credentials/GitHub/Google (apps/web/src/lib/auth.js:1-9, :57-60, :136, :145).
- **Worker** (BullMQ): `apps/worker/src/index.js:307-318` dispatches via `getJobHandlerOrThrow` into a static registry of exactly 4 handlers (apps/worker/src/handlers/index.js:15-20); preflight verifies handler presence per `JOB_NAMES` (apps/worker/src/index.js:283-290).
- **Local packages**: `@usequark/quark-db` is private, exports `./src/index.js` and `./umami` (packages/db/package.json:2-11), holding `client.js`, `queries.js`, `ping.js` (packages/db/src/client.js, packages/db/src/queries.js, packages/db/src/ping.js).
- **External services**: Postgres 16 and Redis 7 (docker-compose.yml:4, :22) plus Mailpit (docker-compose.override.yml:5-6); Railway for deploy (packages/cli/src/index.js:2942-2943).
- **DB**: exactly 7 models — `User`(:24), `Account`(:50), `Session`(:72), `VerificationToken`(:86), `Job`(:100), `File`(:136), `AuditLog`(:164) — plus enums `UserRole`(:16) and `JobStatus`(:127) (packages/db/prisma/schema.prisma).

### Strengths

- The core/scaffold boundary is real and enforced: no Prisma or NextAuth in core's dependency graph (packages/core/package.json:53-80), so apps own their data layer (AGENTS.md:189-192).
- Template drift has three independent controls — check mode, pre-commit hook, and a drift test (packages/cli/package.json:43-47).
- Runtime security is concrete, not aspirational: rate-limit buckets, failing-closed limiter, security headers, body limits (apps/web/src/proxy.js:142-249), backed by 130 co-located `.test.js` files across `apps/` and `packages/` (counted with `find apps packages -name '*.test.js'`: apps=54, packages=76; an unscoped `find .` also hits `docs/archive/` and totals 160), including `proxy.test.js` (apps/web/src/proxy.js:23).
- Skills are indexable and versioned with the scaffold rather than floating in docs (packages/cli/templates/base-project/skills/quark-skills/SKILL.md:8-31).
- Test/CI posture is layered: unit via `node --test`, CLI `test:e2e:full` and `test:integration` (packages/cli/package.json:47-52), Turbo `test` depends on `db:generate` (turbo.json:38-40), plus `.github/workflows/cli-e2e-full.yml` and `.github/workflows/scaffold-windows.yml`.

### Trade-offs and risks

- **Generated-template drift remains the structural risk**: templates are copies, so a missed `sync-templates` run silently ships stale scaffolds; the check only catches it in CI/pre-commit (packages/cli/scripts/sync-templates.js:12-13, :23 — `--check` dry-run, `--pre-commit` gate, "In CI, run with --check after the sync step to catch uncommitted drift"), and `TEMPLATE_ONLY` files (skills, CLAUDE.md) never sync at all (packages/cli/scripts/sync-templates.js:189, :495).
- **Skills accuracy carries the domain value**: the 280-line payment skill and 224-line ecommerce skill are untested prose — no test executes their instructions, so model output quality depends on skill wording alone (packages/cli/templates/base-project/skills/payment/SKILL.md:1-280, packages/cli/templates/base-project/skills/ecommerce/SKILL.md:1-224; inferred risk).
- **Core couples apps to specific infra choices**: `bullmq`, `ioredis`, `nodemailer` are hard dependencies (packages/core/package.json:56-58), so "centralized updates" also means coordinated upgrades across every consumer.
- **Small surface = concentrated blast radius**: `REQUIRED_PACKAGES` is 3 packages and `FEATURE_META` has 4 features (packages/cli/src/index.js:21, :1746-1750); the whole worker registry is 4 handlers (apps/worker/src/handlers/index.js:15-20), which is easy to reason about but means every addition is hand-registered with only a preflight count to catch omissions (apps/worker/src/index.js:287-290).
- **Docs are partly superseded**: DESIGN_NOTES.md is labeled "Accepted, partially superseded" (docs/DESIGN_NOTES.md:3-5) and D3/D9 are removed/moot (docs/DESIGN_NOTES.md:81, :87) — across 21 top-level docs in `docs/*.md` (including this report), 6 files in `docs/adr/`, and 166 archived files in `docs/archive/` (counts verified by directory listing) — and readers can easily land on a deleted admin package that no longer exists (docs/ARCHITECTURE.md:5).

## Landscape

### The categories Quark competes in

**Framework-native starters/stacks.** `create-next-app` is Next.js's own minimal scaffolder; `create-t3-app` assembles the T3 stack (Next.js, tRPC, Tailwind, Prisma, NextAuth); Blitz.js began as a full-stack "Rails for Next.js" and later simplified toward plain Next.js; RedwoodJS is a batteries-included JS framework with its own GraphQL/Prisma conventions; Cosmic publishes headless-CMS Next.js starters. I cannot confidently place "Enterprise.js," so I omit it. All are scaffold-then-own dependencies (model knowledge — unverified, no live web).

**Paid/indie SaaS boilerplates.** ShipFast (Next.js), SaaS Pegasus (Django), and Bullet Train (Rails) are one-time-paid starter repos in a large generic "Next.js SaaS boilerplate" genre: auth, Stripe, emails, landing pages and dashboards pre-wired; the buyer forks the repo and receives updates as diffs (model knowledge — unverified, no live web).

**BaaS + auth-vendor starter kits.** Supabase templates, Clerk quickstarts, Firebase templates, Appwrite starters and PocketBase community starters pair a thin frontend with hosted Postgres/auth/storage; the platform owns service semantics, the app keeps a thin schema, and updates ride SDK releases (model knowledge — unverified, no live web).

**Full-stack framework conventions (non-JS analogues).** Laravel Breeze/Jetstream, `rails new` plus its generators, and Django `startproject` with allauth-style auth are first-party scaffolds living inside frameworks that are themselves the dependency; convention, not packaging, is the product (model knowledge — unverified, no live web).

**Admin/CMS/refine-style scaffolds.** Refine generates React admin panels over any API; Payload and Strapi are headless CMSs whose schema is largely CMS configuration; AdminJS auto-builds admin UI over Node models — npm dependencies, schema partly owned by the CMS layer (model knowledge — unverified, no live web).

**AI-native generation tools.** v0 (Vercel), Bolt.new (StackBlitz) and Lovable are hosted prompt-to-app generators producing code you then own outright; alongside them, agent-harness skill conventions (Anthropic `SKILL.md` agent skills as loaded by Claude Code, OpenCode and Copilot) ship instructions rather than runnable packages (model knowledge — unverified, no live web).

### Comparison table

_All non-Quark rows: model knowledge — unverified, no live web; only Quark rows are repo-verified (citations below). Cells deliberately terse._

| Solution | Category | Distribution model | DB schema owner | Update path | AI-agent story | Notes |
|---|---|---|---|---|---|---|
| **Quark** | Registry core + scaffold | npm dependency + scaffold | You (local Prisma; 7 core models only) | `pnpm update` core; `quark update --scaffold-check` | Skills in `.claude/.opencode/.github/skills`; two-view CLI | No admin, no domain packages; Railway deploy |
| create-next-app | Framework starter | Scaffold | You | Own the fork; framework via npm | Minimal docs, no skills | Official, deliberately bare |
| create-t3-app | Stack starter | Scaffold | You (Prisma) | npm updates; manual majors | Community docs only | tRPC + NextAuth |
| ShipFast | Paid boilerplate | Paid repo fork | You | Author pushes diffs | Not agent-first | One-time purchase |
| SaaS Pegasus | Paid boilerplate (Django) | Paid repo | You | Author pushes diffs | Not agent-first | Django, not Node |
| Supabase starter | BaaS template | Scaffold + hosted platform | You (SQL) on vendor Postgres | SDK/platform releases | Templates increasingly agent-shaped | Hosted backend |
| Clerk quickstart | Auth-vendor kit | Scaffold + hosted auth | You + Clerk user records | SDK releases | Auth docs are strong | Auth only, no backend |
| Laravel Jetstream | Framework convention | Framework dependency | You | Framework majors | Laravel AI tooling exists | Teams, 2FA built in |
| Refine | Admin scaffold | npm dependency | You (via your API) | npm releases | AI generators in docs | Admin panel only |
| Payload | Headless CMS | npm dependency | Payload collections | Config migration scripts | Growing agent support | CMS + admin |
| v0 | AI generator | Hosted prompt-to-app | Generated code, your repo | Re-prompt / regenerate | It is the AI tool | UI-first |

### Where Quark fits

- **Closest to a framework starter with a maintained dependency** — exactly the middle ground it names: between "framework-as-dependency" (Next.js, Rails) and "boilerplate generators" (ejected CRA, `rails new`), so infra updates from the registry while business logic stays local (docs/ARCHITECTURE.md:9-17; README.md:29-33).
- **Not a BaaS, not a hosted platform.** Core ships no Prisma client and no domain logic (docs/ARCHITECTURE.md:32-33), and the scaffold ships seven core models with no domain models (README.md:185) — unlike Supabase/Clerk-style kits where a vendor runs the backend (model knowledge — unverified, no live web). Deployment is yours, guided by `npx quark deploy railway` (README.md:145-151).
- **No admin package, no domain packages.** The admin shell was deleted outright; what survived is the `add-dashboard` skill (docs/DESIGN_NOTES.md:37-39) — unlike Refine/Payload/Strapi, which are back-office products (model knowledge — unverified, no live web).
- **Skills instead of packages.** `payment`, `ecommerce`, `i18n` and the `add-model`/`add-endpoint`/`add-dashboard` workflows ship as embedded skills landing in `.opencode/skills`, `.claude/skills` or `.github/skills` (README.md:139-141) — the self-described "vibe-coder differentiator" (docs/DESIGN_NOTES.md:69).
- **Two-view CLI for humans and agents** (docs/DESIGN_NOTES.md:28-33, :80) plus an explicit update path (`pnpm update @usequark/quark-core`, `update --scaffold-check`) rather than fork-and-pray (README.md:196-202). The pitch is dogfooded: usequark.dev itself is scaffolded from the published CLI and deployed on Railway (README.md:96-116).

### Differentiation risks

- **Framework starters converging on agent-friendliness.** If create-next-app-class or T3-class starters ship official agent skills and agent-oriented docs, Quark's skill layer stops being distinctive (inference; model knowledge — unverified, no live web on competitors' roadmaps).
- **BaaS kits shipping more batteries.** Supabase/Clerk-style starters keep absorbing auth, storage, payments and generators, so "scaffold + hosted backend" covers more of Quark's surface each year (inference; model knowledge — unverified, no live web).
- **Model knowledge improving enough that generic scaffolds suffice.** As base models get better at Next.js/Prisma patterns, a bare starter plus a good prompt may match skill-guided output, leaving Quark's registry-update discipline and Railway path as a thin moat — and it must be maintained against template-drift checks on a small codebase (inference; update mechanics cited README.md:196-202).

## Architecture diagram

- **Level and scope (strict C4 container view):** one person, two system boundaries, five containers, one external system — no component internals, no deployment nodes; the question answered is "what are the deployable units and their dependencies" (this session's Option A).
- **Boundary:** `Quark Application` holds only what you deploy (Web App + Worker), `Managed state` is a second boundary for Redis, PostgreSQL and S3 Bucket, and the Email Provider stays external grey — managed state is consumed, not run (that reading is inference).
- **Key relationships:** nine arrows; Web App and Worker never talk directly — jobs flow Web App → Redis → Worker (apps/worker/src/index.js:307-318) — with all four e-mail handlers in the worker (apps/worker/src/handlers/index.js:15-20); presigned browser uploads are documented in the S3 Bucket container's description rather than drawn (packages/core/src/storage-s3.js:217), and the three crossings between the worker's up-left and the web's down-right arrows are deliberate, in open space.
- **Arrow semantics:** solid single = synchronous, solid double-headed = read/write (bidirectional relationships, per user feedback round 3), dashed = asynchronous queue flow.
- **Assumptions:** shipped defaults only — 7 core models and no domain models (README.md:185), Redis backs both BullMQ and the rate-limit budget (apps/web/src/proxy.js:53-103), and local-vs-production targets (Mailpit/ZeptoMail, `./uploads`/S3-R2, Compose/Railway) are deliberately out of scope for this diagram.
- **Open questions:** whether a deployment-level view earns its maintenance cost later (Railway topology already documented in docs/DEPLOY_RAILWAY.md); and whether the optional mobile app (`npx quark add mobile`, README.md:68) should appear as a sixth container when a project uses it.

## Recommendations

1. **Make skills tested artifacts.** Add a CI job that, per skill that describes a workflow (start with `add-model`), scaffolds a fresh project, runs one skill-authored feature through it, and fails on the resulting test output — this closes the "skill prose is untested" risk (docs/DESIGN_NOTES.md:144). Owner: CLI/CI maintainer (whoever owns `packages/cli` test scripts, packages/cli/package.json:47).
2. **Publish the landscape comparison.** Move the table above into README or the usequark.dev landing page so a buyer comparing Quark against create-t3-app/ShipFast/BaaS kits sees the starter-vs-framework positioning instead of inferring it. Owner: maintainer/marketing.
3. **Stop the superseded-docs hunt.** Keep DESIGN_NOTES.md's status banner paired with a pointer to shipped-shape docs at every removed-package mention (currently `admin` at docs/DESIGN_NOTES.md:37, :81, :104), so readers do not go looking for `packages/admin` (docs/DESIGN_NOTES.md:3-5, docs/ARCHITECTURE.md:5). Owner: docs.
4. **Decide the `worker` question explicitly.** Resolve whether `worker` stays opt-in or becomes part of the default starter, and record the decision where readers see it (open since docs/DESIGN_NOTES.md:146). Owner: maintainer.
5. **Give `TEMPLATE_ONLY` files a drift guard.** Skills and `CLAUDE.md` are never re-synced, so they are the one scaffold surface with no check mode, pre-commit hook or test (packages/cli/scripts/sync-templates.js:189, :495); add a manifest/hash check to `sync-templates:check` (packages/cli/package.json:44) so a renamed skill path cannot ship unnoticed. Owner: CLI maintainer.

## Open questions

- **Unverifiable third-party claims.** Every non-Quark row and category above rests on model knowledge with no live web; competitor distributions, update paths and agent features are unverified and could each be wrong (Landscape, above).
- **Worker opt-in vs starter.** Whether `worker` stays opt-in or moves to a default starter is still an open decision with no recorded rationale (docs/DESIGN_NOTES.md:146).
- **Is skill-authored code quality measurable?** No test executes skill instructions, and it is unknown whether scaffolded output from a skill can be scored reliably enough to gate CI — this determines whether Recommendation 1 is a real test or a smoke check (docs/DESIGN_NOTES.md:144; inference).
- **Does the 130-test suite transfer to scaffolds?** The monorepo's co-located tests cover Quark's own source, but coverage of what the published template generates after user edits is not measured anywhere in-repo (packages/cli/package.json:47; inference).
