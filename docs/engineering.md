# Orbi engineering proposal

Terraform and the [internal architecture](architecture.md#internal-architecture) are approved. The [development workflow](#development-workflow) is the current working agreement. Revisit it when the owner shares their work environment conventions. Other proposals remain under review. The [architecture](architecture.md), [domain](domain.md) and [API contract](api.md) remain the baseline. These choices apply to Orbi only. No tooling, cloud resources or application code have been created by this proposal.

## 1. Workspace

Use one pnpm workspace and one lockfile. Pin Node.js LTS and pnpm at the root. Start with pnpm scripts and filters. Add a build orchestrator only if measured CI times justify it.

| Path | Ownership |
| --- | --- |
| `apps/api` | Fastify, domain logic, PostgreSQL schema and migrations, Lambda entry points |
| `apps/web` | React PWA, organized by user flow |
| `packages/contracts` | Browser-safe Zod request, response and error schemas, inferred types and OpenAPI generation |
| `infra` | Terraform configuration and infrastructure checks |
| `e2e` | Playwright journeys and test data builders |
| `docs` | Product decisions, technical rationale and operating instructions |

Keep the firmware in its existing repository. Neither app imports the other. Share only the public contract. Keep database records, credentials and eligibility checks server-side. Use local imports within a feature and explicit exports across features.

## 2. Internal architecture and integration examples

Use a modular monolith. Start with tasks, recurrence, queue and access. Keep history writes in the same transaction as the action. Add a separate history reader when its screen needs one.

- Fastify routes authenticate, validate and translate results into HTTP. A use case owns the transaction. Pure TypeScript functions decide recurrence, availability and ordering using an explicit clock and time zone.
- Keep Drizzle queries near the feature that owns them. Put boundaries around external effects such as Google login. Avoid a generic repository layer over Drizzle.
- Example: completing an occurrence checks its version and availability, writes the completion, history, successor and revision atomically, then returns the committed result. Reuse the same use case for both clients.
- On the web, keep fetched state in TanStack Query and transient form state in React. A single API client handles cookies, CSRF, errors and retries. Never silently repeat a write with a new idempotency key. Keep UI layout open until design review.

## 3. Local development and tests

Run Node.js locally and PostgreSQL in Docker Compose using the production major version. Use isolated local databases for development and tests. Seed deterministic examples with one command. Local test identity runs only in development or tests. Production must refuse to start with it enabled. Use real HTTP and PostgreSQL for integrated journeys.

| Check | Tools and cases |
| --- | --- |
| Domain | Vitest with a controlled clock. Cover 04:59/05:00, month ends, leap years, travel, accumulation, conversion, undo and intraday cutoffs. |
| API and database | Fastify inject and real PostgreSQL. Run migrations from empty and from the previous release. Race two completions, retry after undo and verify rollback, ownership and token revocation. |
| Contract | Validate example payloads and generated OpenAPI. Review breaking changes against both consumers, including older firmware. |
| UI | Vitest and Testing Library for interactive states. Playwright on mobile viewports for capture, completion, undo and recurrence against the local API. Use fixtures for design exploration and exceptional states. |
| Deployment | Temporary AWS stack with synthetic data for OIDC, cookies, polling, reconnection, cold starts and crash recovery. Verify on the physical ESP32 with the PWA closed and more than 16 items. |

Start with regression cases for product rules, without a global coverage threshold. Record a failing test before fixing a reproducible bug. Keep cloud checks out of the default local suite.

## 4. Delivery and operations

- Run Terraform through GitHub Actions with OIDC. Bootstrap a private, versioned S3 backend with native state locking. Keep state and saved plans out of Git. Keep vendor-specific code in infrastructure and adapters. Use Vercel for the PWA and Neon for PostgreSQL. Document initial external account setup separately.
- On pull requests, install from the frozen lockfile, run formatting, lint, type checks, tests, production builds, OpenAPI checks, `terraform fmt -check` and `terraform validate`. Run the main Playwright journey. Do not expose production credentials to pull requests.
- On green `master`, build immutable artifacts tagged by commit. Start production releases manually from a passing commit. Authenticate with [GitHub OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) and a narrowly scoped deployment role. Serialize releases. Disable independent automatic production deploys on Vercel.
- Review the Terraform plan and migration SQL. Verify a restorable backup before destructive changes. Run additive migrations once per release, deploy the API, smoke-test it, then promote the web build. Keep the previous API image and web deployment for rollback. Remove old columns only after older clients stop depending on them. Never run migrations on Lambda startup.
- Use local development and production by default. Create temporary cloud environments only for integration checks and tear them down afterwards. Never point previews at production data.
- Start with structured logs, request IDs, error rates, cold-start duration and refresh failures. Exclude task text and secrets. Retain logs for 14 days and prune old ECR images while retaining rollback targets. Set AWS billing alerts at USD 1 and USD 5. Alerts do not cap charges. Track Neon compute and egress separately.
- Measure actual spending before accepting the deployment. Include HTTP requests, logs, retained artifacts and Neon wakeups in the estimate. Avoid an always-on staging stack and a dedicated NAT gateway.

### Neon diagnostics (approved)

Use Neon Monitoring for compute and connection metrics. Check query frequency and duration with PostgreSQL’s `pg_stat_statements` extension, enabling it if needed. Configure Lambda permissions and CloudWatch Logs retention. Use the Fastify logger to emit structured request logs. Record UTC time, total request duration, request ID, route template, authenticated client type, response status, SQL call count and cumulative database latency. For queue reads include a client-reported refresh reason (timer, wake, scheduled change, action or retry) for diagnostics only. Exclude SQL parameters and user content.

Compare Neon usage and compute size with the timeline of database activity. Check whether frequent short calls prevent suspension before investigating expensive queries. Look for direct database clients if activity has no matching application requests. Use Neon query statistics for frequency and duration. Confirm suspected causes by changing one variable and comparing equivalent periods. Shared active windows prevent exact per-request CU attribution. Avoid monitoring probes that wake PostgreSQL.

## 5. Working conventions

Use strict TypeScript, ESLint, Prettier and English throughout the repository. Keep tests beside the code they exercise. Use short-lived branches and small pull requests with one observable outcome. Keep commit subjects imperative and specific.

Proposed root commands, to implement during setup

| Command | Expected outcome |
| --- | --- |
| `pnpm setup:local` | Check prerequisites, start PostgreSQL and apply migrations without deleting data |
| `pnpm db:seed` | Add repeatable local fixtures |
| `pnpm dev` | Start the API and PWA |
| `pnpm check` | Run format checks, lint, type checks, unit and integration tests |
| `pnpm test:e2e` | Run browser journeys against isolated local data |
| `pnpm build` | Build deployable artifacts and generate OpenAPI |

## Development workflow

The owner focuses on product decisions and the delivered experience. Use a short-lived branch and a pull request for implementation. The workflow is independent of locally installed skills.

1. **Specify.** Describe the observable outcome, affected clients, acceptance scenarios and expected results. Identify anticipated architecture changes, business rules and significant dependencies with their rationale. Resolve decisions here. Use the existing requirement or issue when it already covers the work.
2. **Implement.** Carry out approved decisions without requesting approval again. If an unforeseen architecture change is necessary, consult the owner before making it and continue independent work. For newly discovered business rules or significant dependencies within scope, proceed and document the choice, reason and impact for final review. Flag departures from the specification explicitly. These choices cannot override an explicit user instruction.
3. **Test.** Write and run automated tests for changed behavior, including regressions and boundary cases. For a reproducible defect, start with a failing regression test.
4. **Verify the running product.** Follow the [local verification procedure](#local-verification) for every affected interface. Passing automated checks alone does not complete this step.
5. **Review and deliver.** Check the diff against the specification, correct confirmed issues and repeat affected checks. In the PR and handoff, summarize the result, list every added or changed business rule and significant dependency, distinguish unplanned changes, and report automated tests separately from observed behavior and remaining gaps. Leave merge and production deployment to the owner's approval.

## Local verification

During initial setup, establish a reproducible local environment before feature work. Document the tested startup commands, local URLs, test identity, fixture reset, device connection procedure and shutdown here. The commands above are planned until verified on a clean checkout.

Before changing code, choose the applicable paths below and record the starting state, action and expected outcome for normal use, a relevant boundary and a failure or retry. Start the actual local services with isolated PostgreSQL data. Exercise the changed behavior through the same entry point a user or client uses.

| Affected surface | How to verify | Evidence |
| --- | --- | --- |
| PWA | Open the running app in a mobile browser viewport with the real local API. Use visible controls, reload and revisit the result. | Observed UI state and persistence. Capture screenshots for visual changes. |
| HTTP API | Send authenticated HTTP requests to the listening server. Include invalid or repeated input as relevant. Read back the resulting state through a separate request. | Redacted request, status, relevant response fields and observed side effects. |
| ESP32 and synchronization | Connect the physical device to the test environment. Exercise the button, display, focus, reconnection and updates with the PWA closed as applicable. Check the reverse direction from the phone when both clients are affected. | Device observations and the corresponding queue state. Record simulated checks separately. |

For example, complete an occurrence, resend the same request after a simulated lost response, then fetch the queue and history. Expect exactly one completion and no accidental completion of its successor.

Compare expected and actual outcomes before diagnosing discrepancies. Reproduce mismatches, fix the cause, add regression coverage where appropriate and repeat the original scenario. If hardware or another prerequisite is unavailable, run the remaining checks and identify exactly what is still unverified. Never report a simulated run as physical verification.

## Next review

Explore mobile flows with disposable fixtures before production implementation. Revisit the API against those flows. Then validate the delivery path with one small feature: create a title-only task on the phone, see it on the display, complete it there and verify the phone reflects one completion on refresh.
