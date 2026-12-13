# DOX framework

- DOX is highly performant AGENTS.md hierarchy installed here
- Agent must follow DOX instructions across any edits

## Core Contract

- AGENTS.md files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable AGENTS.md plus every parent AGENTS.md above it

## Read Before Editing

1. Read the root AGENTS.md
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every AGENTS.md found along each route
5. If a parent AGENTS.md lists a child AGENTS.md whose scope contains the path, read that child and continue from there
6. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done.

Update the closest owning AGENTS.md when a change affects:

- purpose, scope, ownership, or responsibilities
- durable structure, contracts, workflows, or operating rules
- required inputs, outputs, permissions, constraints, side effects, or artifacts
- user preferences about behavior, communication, process, organization, or quality
- AGENTS.md creation, deletion, move, rename, or index contents

Update parent docs when parent-level structure, ownership, workflow, or child index changes. Update child docs when parent changes alter local rules. Remove stale or contradictory text immediately. Small edits that do not change behavior or contracts may leave docs unchanged, but the DOX pass still must happen.

## Hierarchy

- Root AGENTS.md is the DOX rail: project-wide instructions, global preferences, durable workflow rules, and the top-level Child DOX Index
- Child AGENTS.md files own domain-specific instructions and their own Child DOX Index
- Each parent explains what its direct children cover and what stays owned by the parent
- The closer a doc is to the work, the more specific and practical it must be

## Child Doc Shape

- Create a child AGENTS.md when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Work Guidance must reflect the current standards of the project or user instructions; if there are no specific standards or instructions yet, leave it empty
- Verification must reflect an existing check; if no verification framework exists yet, leave it empty and update it when one exists

Default section order:
- Purpose
- Ownership
- Local Contracts
- Work Guidance
- Verification
- Child DOX Index

## Style

- Keep docs concise, current, and operational
- Document stable contracts, not diary entries
- Put broad rules in parent docs and concrete details in child docs
- Prefer direct bullets with explicit names
- Do not duplicate rules across many files unless each scope needs a local version
- Delete stale notes instead of explaining history
- Trim obvious statements, repeated rules, misplaced detail, and warnings for risks that no longer exist

## Closeout

1. Re-check changed paths against the DOX chain
2. Update nearest owning docs and any affected parents or children
3. Refresh every affected Child DOX Index
4. Remove stale or contradictory text
5. Run existing verification when relevant
6. Report any docs intentionally left unchanged and why

## User Preferences

When the user requests a durable behavior change, record it here or in the relevant child AGENTS.md

## Deployment Authorization

- `apps/ike-bot/main/vercel.json` owns the Vercel Git-deployment hold for the `apps/ike-bot/main` project root. Keep `git.deploymentEnabled` set to `false` until the owner explicitly authorizes resuming automatic deployments; this applies to all Git branches, including `main`.
- Merge authorization does not authorize deployment. The flag does not disable CLI/API deployments or GitHub deployment workflows; those routes retain their separate authorization gate.

## Dependency Maintenance

- The root `package.json` is a dependency-free command wrapper. Regenerate its lockfile from that manifest; do not restore obsolete dependencies from historical lockfile records.
- `web/package-lock.json` and `web/pnpm-lock.yaml` remain supported install graphs. Keep targeted security versions aligned and prove both clean/frozen installations. The `dependency-security` CI matrix runs the actual installed-consumer tests, frontend build, and lint for each manager.
- Root/frontend Node support is `20 || >=22`, matching the patched modern minimatch dependency. Scope the minimatch override to `@typescript-eslint/typescript-estree`; legacy minimatch consumers have a different export API and must not be globally overridden. Keep npm and pnpm override semantics equivalent.
- `scripts/ci/tests/test_dependency_security.py` checks manifest/lock consistency and the bounded advisory floors. `scripts/ci/tests/dependency_security.test.cjs` exercises synthetic loopback redirect credentials, typed ESLint project resolution, and Tailwind/PostCSS compilation. These are not a claim that all repository advisories are resolved.

- The nested `apps/sintraprime` app retains Node >=20 support. Keep its PAC chain on CommonJS-compatible `get-uri@6.0.5` with `basic-ftp@6.2.6` scoped beneath `pac-proxy-agent > get-uri`; do not replace it with ESM-only get-uri without validating the minimum supported Node runtime. `node --test pac-compat.test.cjs` and the SintraPrime PAC compatibility workflow guard the consumer boundary and installed FTP version.

## SintraPrime App Tests

- `apps/sintraprime` owns unit tests in `tests/unit` and integration tests in `tests/integration`. `npm test` runs the unit suite; `npm run test:integration` runs the integration suite. Runners discover `.test.js`, `.test.mjs`, and `.test.cjs` JavaScript wrappers, reject missing or empty suites, and propagate test failures. Load TypeScript modules from wrappers with `createRequire` and the preloaded `tsx/cjs` hook so Node 20.0 does not depend on the later ESM registration API. These checks cover selected monitoring behavior and do not certify the full app.

## SintraPrime Runtime Contracts

- `apps/sintraprime` must pass `npm run typecheck` and `npm run build`. The scoped runtime-contract CI runs those commands plus explicit confidence, Notion and monitoring JS-wrapper tests on Node 20.0 and 24; all transport tests use fake fetch, never live Notion writes.
- Confidence is fail-closed until explicit valid operator policy and state exist. The example at `apps/sintraprime/config/confidence-policy.example.json` is deny-only and is not loaded automatically. Do not grant a positive baseline, auto-clear penalties or synthesize success evidence to make a check pass; see the confidence child contract.
- Notion writes retain the existing validated runtime approval path. Raw plan flags cannot create authority; unbound legacy, pending, failed and uncertain replay records require reconciliation. This does not add a separate human PR-review requirement; follow the configured repository policy.
- Legacy monitoring `classify`, `alert` and `report` use the function-based monitoring APIs. The CLI only prints classification, Markdown or a recent-input report; it does not send Slack messages or write a ledger.

## Security Regression CI Contract

- The `ci.yml` workflow applies a workflow-wide `GITHUB_TOKEN` ceiling of `contents: read` to every job, including same-repository pull requests. Any broader job-level override requires a separately reviewed, specifically authorized action/API need; do not expose repository/app secrets or privileged credentials to candidate-controlled code.
- Keep collection counts distinct from execution outcomes. For the current security-critical regression lanes, preserve collection/pass floors of 58 / 64 / 73, require zero failures, skips, xfails, xpasses, and deselections, and bind receipts to the tested commit/tree. Any exception requires explicit Principal authorization naming the affected tests and limits.
- Missing, malformed, incomplete, stale, or internally inconsistent evidence fails closed. Independent certification is separate from CI success.
- The governance policy workflow must always publish the required `gov-001a-regression`, `governance-security-regression (gov001a, governance/tests/test_gov001a_fail_closed.py, 37)`, and `governance-security-regression (governance, governance/tests/test_governance.py, 100)` contexts with explicit job/matrix names.
- Portal and Docker applicability is a three-state contract: applicable runs the substantive lane; not-applicable requires machine-checkable diff proof; unknown or failed evaluation fails closed. Manual dispatch is treated as applicable.
- Applicability consumes NUL-delimited Git filenames without whitespace or separator normalization; incomplete, empty, or undecodable path records fail closed. Shared applicability helper and helper-test changes apply to both Portal and Docker lanes.

## Child DOX Index

| Path | Scope | Controls |
|---|---|---|
| `apps/sintraprime/src/adapters/AGENTS.md` | Live Notion reads, approved writes and request-bound replay | Transport origin, redaction, opaque authority and reservation contracts |
| `apps/sintraprime/src/confidence/AGENTS.md` | Confidence policy, immutable penalties and decay evidence | Fail-closed state, concurrency, precision and explicit operator authority |
| `ws8_cmrd/AGENTS.md` | WS8-CMRD-001 standalone scenario arithmetic and replay | Phase 1 contract, manifest, export and authority boundary |
| `portal/AGENTS.md` | Client portal (FastAPI) | Auth, models, routes, services, middleware, SSO, WebSocket, DB schema, portal-level tests |
| `portal/routers/AGENTS.md` | API route handlers | Router modules and their tests; delegates business logic to `services/` |
| `agents/AGENTS.md` | Autonomous agent system | Nova, Sigma, Zero, Chat, Howard agents (Howard is approval-gated — evidence-intake only) |
| `intake_templates/AGENTS.md` | Evidence intake template library | JSON template definitions and usage guide |
| `tests/AGENTS.md` | Root-level tests | Scheduler tests, agent unit tests, security tests (not portal-level tests)
| `legal_authority/AGENTS.md` | Legal authority and jurisdiction rules | Normalized legal authority records, jurisdiction rules, conflicts, effective-date evaluation, provenance |
| `.mesh/AGENTS.md` | Agent Mesh coordination | Ledger, registry, protocol messages, and transport status |
| `governance/blackstone/AGENTS.md` | Blackstone Governance Library | Constitutional charter, standards, knowledge core, architecture, certification, registry, casebook |
| `voice_concierge/governed/AGENTS.md` | SP-VOICE-001 Governed Voice Operations | Voice command envelope, risk classifier, policy decision, session state machine, confirmation, receipts, feature flags |
| `docs/orchestration/AGENTS.md` | Adaptive orchestration documentation | Architecture, provider, routing, security, governance, and certification contracts |
| `decision/AGENTS.md` | SP Decision Fabric (SP-SYSTEM-ONE-DECISION-FABRIC-001) | Vendor-neutral decision plane: canonical primitives (choice/score/boolean), provider protocol (mock/Jev), semantic contract hashing, JCS canonicalization, hash-chained receipts, fail-closed policy, untrusted-input boundary |
