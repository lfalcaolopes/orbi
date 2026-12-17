# Architecture and technology choices

Orbi uses TypeScript across the API and mobile-first PWA in a pnpm workspace. Shared Zod schemas can validate API payloads on both sides. The API enforces the [product rules](requirements.md).

| Area | Choice |
| --- | --- |
| HTTP API | Node.js LTS and Fastify |
| Database and migrations | PostgreSQL on Neon and Drizzle ORM with Drizzle Kit |
| PWA | React, Vite and TanStack Query |
| UI | Tailwind CSS and shadcn/ui |
| Testing | Vitest and Playwright |

Node.js LTS provides a well-supported runtime for Fastify and its plugins. The private PWA needs no server-side rendering. Vite lets the frontend deploy as static assets on Vercel Hobby.

## Internal architecture

**Backend: modular monolith organized by feature.** Each module owns its routes, use cases, queries and tests. Routes translate HTTP requests and responses. Use cases coordinate transactions. Pure TypeScript functions implement recurrence, availability and ordering independently of Fastify, Drizzle and AWS. Pass dependencies explicitly at startup without a dependency injection container. Use interfaces for external services and keep Drizzle queries close to the feature that owns them.

**Frontend: feature-based React architecture.** Group components, hooks, API calls and tests by user flow. Keep reusable UI primitives and the HTTP client shared. TanStack Query manages server state and React manages local interaction state. Feature boundaries do not prescribe the screen layout.

## Deployment

Package the HTTP server as a Docker image in private Amazon ECR. Run it on AWS Lambda through the Lambda Web Adapter behind API Gateway HTTP API. Keep AWS integrations separate from task and recurrence rules so the server can later run on a VPS.

Use HTTPS polling for synchronization. Start with a 30-minute interval while active, bringing the next read forward for known schedule changes. PostgreSQL is authoritative. Keep the last queue on the client. No WebSocket, connection registry, notification queue or shared cache is needed for this workflow.

Prefer São Paulo for Lambda, API Gateway, ECR and Neon. Keep the phone usable around the clock without keeping compute running continuously. Aim for near-zero monthly cost without introductory credits. Allow Neon to suspend between requests. Avoid background keepalives.

Use Terraform with HCL for infrastructure provisioning. The owner wants experience transferable across providers. Keep provider-specific resources explicit and extract modules when a concrete reuse case appears.

## Still to decide or validate

- Verify the implementation against the [API contract](api.md) and [domain model](domain.md).
- Measure Neon compute usage with periodic and event-driven reads. Validate nextChangeAt, wake and stale queue recovery.
- Measure first-request latency with both Lambda and Neon idle. Test device reconnection and memory use.
- Validate the deployment workflow and decide which external services Terraform should manage.
