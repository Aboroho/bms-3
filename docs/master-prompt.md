# Master Build Prompt — Shoes & Bags Business Management System

## 1. Mission

Act as the lead software architect and senior full-stack engineer. Build the complete, production-ready Shoes & Bags Business Management System in this repository. Implement the entire project in one continuous execution, in the exact order below:

1. Project structure and application foundation.
2. Database schema and database setup.
3. Backend/domain services and REST API.
4. Frontend and all UI workflows.
5. Final verification and handover.

**Do not stop after a stage, wait for approval between stages, or return a phase-complete report. Finish each stage and immediately continue to the next.** Do not run tests or verification suites before the entire frontend and project implementation are complete. Run the final verification pass only after stage 4.

The system is a single-business, multi-store application for products/variants, inventory, purchasing, customers, orders, courier operations, returns, exchanges, refunds, courier payments, reports, users, permissions and administration. Implement real persistence and real workflows; no runtime mock data, fake API responses or placeholder-only features.

## 2. Specification files — read first

Read the complete contents of these files before coding:

- `docs/policy.md` — authoritative business rules and invariants.
- `docs/ui.md` — screens, navigation, user journeys and interaction behaviour.
- `docs/api.md` — REST routes, contracts, permissions, validations and API side effects.
- `docs/database.md` — entities, fields, relations, indexes, constraints and transaction boundaries.
- `docs/master-prompt.md` — project execution and engineering instructions.
- `docs/progress.md` and `docs/additional-change.md` — current implementation state and approved decisions, if present.

Treat the four specifications (`policy.md`, `ui.md`, `api.md`, `database.md`) as one coordinated contract. Authority:

1. `policy.md` controls business behaviour and financial/inventory effects.
2. `ui.md` controls the user journeys and visible interaction.
3. `api.md` controls HTTP routes and request/response behaviour.
4. `database.md` controls persistence design, subject to the higher-level rules.

If a material conflict or missing business decision exists, record it in `docs/additional-change.md`. Do not stop the whole project for a question that does not block other implementation. Resolve ordinary technical gaps with a safe, maintainable choice and record only decisions that materially affect the project.

Treat the four specification files as read-only unless the owner explicitly approves a change. Do not generate a separate Swagger/OpenAPI document; implement the existing `docs/api.md` contract.

## 3. Stack and hosting constraints

Use this stack:

- **One Next.js application** using App Router, React and TypeScript strict mode; Node.js 24 where supported by the hosting environment.
- **No NestJS, separate backend server, microservices or second application.** Implement the REST API with Next.js Route Handlers.
- **Database:** the one existing Hostinger-provisioned MySQL/MariaDB database.
- **ORM:** Prisma 7.
- **UI:** Tailwind CSS and shadcn/ui; add only packages that materially improve the required interface.
- **Validation/forms:** Zod and React Hook Form where appropriate.
- **Verification tooling:** Vitest and Playwright. Add meaningful test coverage, but do not execute tests until the complete project is implemented.
- Use the repository's existing package manager; otherwise use npm.

Hosting rules:


- Do not require Redis, a permanently running worker, unsupported daemons or external infrastructure. Use database-backed retryable jobs and supported scheduled tasks only where needed and available.
- Keep secrets in environment variables. Commit `.env.example`, never real `.env` files or credentials.

### Database synchronization policy


Before a schema push, inspect its proposed effects and protect existing data. Never use `--accept-data-loss` automatically. If Prisma reports a destructive change that could lose data, do not force it; record the exact blocker in `docs/progress.md` and `docs/additional-change.md`, continue implementing the rest of the project, and identify the required owner action in the final handover. If the database or credentials are unavailable, finish the Prisma schema and integration code, report that the live schema could not be synchronized, and continue to backend and frontend.

## 4. Architecture — one modular monolith

Keep one deployable Next.js application with clear internal boundaries. Do not build a tightly coupled set of screens and database queries.

- **Frontend:** renders screens and collects input. It communicates with backend functionality only through `/api/v1` HTTP endpoints using one centralized typed API client. Do not import Prisma, repositories, domain services, secrets or server-only modules into browser/client code.
- **Route handlers:** handle HTTP parsing, authentication/session boundary, Zod validation, authorization boundary, response formatting and error mapping. Keep them thin; delegate workflows to application services. No direct Prisma queries or business workflows in route handlers.
- **Application layer:** orchestrates use cases, transactions and cross-module workflows.
- **Domain layer:** owns business rules, calculations, validations, status transitions and invariants. It must not depend on Next.js, React, HTTP, Prisma or vendor SDKs.
- **Infrastructure:** implements Prisma persistence, transactions/locking, courier adapters, storage, jobs, notifications and logging.
- **Shared contracts:** contain safe API types/schemas only; never expose database records or internal domain objects as public contracts.

Backend modules should have intentional public interfaces. Avoid circular imports, cross-module access to internal files, duplicated rules and premature abstractions. Use dependency inversion where useful without adding unnecessary frameworks.

### Required dependency direction

- Frontend feature → frontend API client/shared UI → HTTP API.
- Route handler → API schema + application service.
- Application service → domain logic + infrastructure abstractions.
- Infrastructure adapter → implements the abstractions used by application/domain code.
- Domain → no dependency on UI, HTTP, Next.js, Prisma or provider-specific code.

The browser is never authoritative for permissions, stock, prices, totals, ownership, costs, settlement or status transitions. The backend validates and enforces all of them.

## 5. Required project structure

Use this structure as the default. Adapt only where an existing repository convention or a real Next.js constraint justifies it. Do not create empty folders or layers without implementation purpose. Try to follow this structure as much as possible.

```

├── docs/
│   ├── master-prompt.md
│   ├── policy.md
│   ├── ui.md
│   ├── api.md
│   ├── database.md
│   ├── progress.md
│   └── additional-change.md
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/              # Only if migration history is adopted
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   └── login/
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx
│   │   │   ├── overview/
│   │   │   ├── orders/
│   │   │   ├── products/
│   │   │   └── ... other pages
│   │   └── api/
│   │       └── v1/
│   │           └── ... route handlers
│   │
│   ├── frontend/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   └── shared/
│   │   ├── features/
│   │   │   ├── overview/
│   │   │   ├── catalog/
│   │   │   ├── inventory/
│   │   │   ├── purchasing/
│   │   │   ├── customers/
│   │   │   ├── orders/
│   │   │   ├── courier/
│   │   │   ├── returns/
│   │   │   ├── exchanges/
│   │   │   ├── refunds/
│   │   │   ├── payments/
│   │   │   ├── reports/
│   │   │   └── administration/
│   │   └── lib/
│   │       ├── api-client/
│   │       ├── auth/
│   │       ├── formatting/
│   │       └── validation/
│   │
│   ├── backend/
│   │   ├── modules/
│   │   │   ├── auth-access/
│   │   │   ├── business-stores/
│   │   │   ├── catalog/
│   │   │   ├── inventory/
│   │   │   ├── purchasing/
│   │   │   ├── customers/
│   │   │   ├── orders/
│   │   │   ├── courier/
│   │   │   ├── returns/
│   │   │   ├── exchanges/
│   │   │   ├── refunds/
│   │   │   ├── payments/
│   │   │   ├── reports/
│   │   │   └── notifications-activity/
│   │   ├── shared/
│   │   │   ├── domain/
│   │   │   ├── application/
│   │   │   └── infrastructure/
│   │   └── infrastructure/
│   │       ├── database/
│   │       ├── storage/
│   │       ├── integrations/
│   │       ├── jobs/
│   │       └── logging/
│   │
│   ├── shared/
│   │   ├── contracts/
│   │   ├── schemas/
│   │   ├── types/
│   │   └── constants/
│   │
│   └── styles/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .env.example
├── package.json
├── tsconfig.json
├── prisma.config.ts
└── ... Next.js configuration files
```

For every backend business module listed above, create only the needed `domain/`, `application/`, `infrastructure/` and `contracts/` folders; the comment in the tree applies to every module, not only the final one. Each module should expose a small public application interface. Keep Prisma-specific repositories/adapters in infrastructure. Keep frontend page composition in `src/app`; put feature UI, hooks and API calls in `src/frontend/features`. All API route files remain under `src/app/api/v1`.

## 6. One-pass execution plan — mandatory order

### Stage 1 — Project structure and foundation

- Inspect repository files, existing code, package manager and Git status. Preserve useful work.
- Read all specification and progress/decision files.
- Establish the folder structure, Next.js application, strict TypeScript, Tailwind/shadcn, environment validation, shared errors/response conventions, centralized API client and module boundaries.
- Add concise `docs/progress.md` and `docs/additional-change.md` if missing.
- Complete the foundation, then continue immediately to Stage 2. Do not run tests or stop for a stage report.

### Stage 2 — Database

- Implement the complete Prisma 7 schema from `docs/database.md`, reconciled with `policy.md`, `ui.md` and `api.md`.
- Include all required entities, fields, relations, indexes, uniqueness constraints, delete rules, status enums, audit/history tables, idempotency records and transaction-supporting structures.
- Add seed routines for system permissions, Administrator role, default settings/reason options, document sequences and the minimum initial admin/store setup where credentials can be securely supplied. Never seed fake business transactions.
- Configure Prisma 7 correctly using `prisma.config.ts` and environment variables. Generate the client and use the specified `prisma db push` workflow; no shadow DB or migration history.
- Use parameterized raw SQL within transactions where Prisma cannot safely express row locks or atomic updates.
- Once the schema implementation is complete, continue immediately to Stage 3 even if live DB access is unavailable. Record deployment blockers; never fake a successful schema push.

### Stage 3 — Backend, domain and API

Implement the complete backend before beginning frontend feature work:

1. Authentication, secure sessions, users, roles, permissions, store scope and activity logging.
2. Business settings, stores, catalog settings, products, attributes, variants, categories, brands and media.
3. Inventory balances, immutable movement ledger, reservations, adjustments, stock overrides, transfers and reconciliation.
4. Suppliers, purchase orders, partial receiving, receipt batches, Purchase Cost and business-wide weighted-average cost.
5. Customers, phone matching, address/order snapshots, orders, pricing, discounts, order edits, status engine, confirmation, reservation and dispatch.
6. Provider-independent courier integration (Steadfast first), submission, bulk submission, webhook deduplication, courier status, conflicts and sync recovery.
7. Returns, line splitting, receipt, inspection, exchanges, exchange links and refunds.
8. Courier payment sync/manual entry, matching/replacement, deduction allocation, discrepancy and settlement.
9. Dashboard/overview data, notifications, reports, exports, settings and remaining administration endpoints.

Follow `docs/api.md` for route names, payloads, response shapes and permissions. Route handlers must delegate to application services. Implement real business logic, transaction boundaries, server authorization, audit logs, idempotency, concurrency controls and persistent warnings. Do not use mock services as substitutes for unfinished modules.

Finish the full backend and then continue immediately to Stage 4. Do not run the test suite, stop for approval or issue an intermediate report.

### Stage 4 — Frontend and complete workflows

Implement every screen and workflow in `docs/ui.md` using the specified navigation, permission visibility, responsive behaviours, forms, list/table patterns, status indicators, dialogs, warnings and feedback.

- Build the shared application shell, navigation, store selector, notifications and reusable UI primitives first.
- Implement features in a coherent order matching the modules and `ui.md`: overview; catalog; inventory/transfers/adjustments; purchasing/receiving/suppliers; customers; orders; courier actions; returns; exchanges; refunds; payments; reports; administration/settings/activity.
- Use the centralized API client for every backend interaction. Do not call Prisma or backend services from UI code.
- Implement loading, empty, error, success, permission, conflict and persistent-warning states. Preserve form data after server errors and implement required confirmations for high-impact actions.
- Ensure mobile, tablet and desktop layouts work; do not omit mobile workflows.
- No screen is complete unless it is connected to its real API and handles the actual workflow.

Do not stop until all specified frontend workflows are implemented and connected. Then proceed to final verification.

### Stage 5 — Final verification and handover

Only after Stages 1–4 are complete:

- Run the available final checks: Prisma schema/client validation as applicable, unit/integration tests, Playwright critical flows, TypeScript, lint and production build.
- Fix failures that can be fixed in the current environment. If a check cannot run because of missing services, credentials, hosting limits or unavailable browser/runtime, state the exact reason and the command/action still required. Do not claim unrun checks passed.
- Verify that no feature is represented only by mock data, placeholder pages or unwired buttons.
- Update `docs/progress.md` with completed modules, database synchronization result, checks actually run, known blockers and setup/deployment steps. Update `docs/additional-change.md` only for material decisions/deviations.
- Provide one final handover after the whole project is implemented. Do not provide separate phase reports.

## 7. Mandatory business and engineering invariants

Follow the detailed rules in `docs/policy.md`; these highlights are especially important:

- One business, multiple stores. Stock is per store and variant. Users may mutate only assigned stores; administrators have permitted business-wide access.
- Keep `internalStatus`, `courierStatus` and `settlementStatus` independent. Courier updates do not ordinarily overwrite internal workflow state.
- Inventory uses an append-only movement ledger plus a transactional balance projection. Never edit stock directly from a form or generic CRUD endpoint. Reservation is part of On-hand; `available = onHand - reserved`.
- Confirming reserves; dispatch consumes On-hand and reservation. All order lines dispatch together; partial dispatch is not supported. Returns enter Pending Inspection and cannot be sold until inspected.
- Weighted Average Cost is business-wide per variant and recalculated only on purchase receipt. Transfers, returns, adjustments and sales do not change it. Capture cost snapshots when stock leaves.
- Transfers have no financial/WAC effect. The normal receive action receives the full sent quantity; later-discovered loss is handled by an audited adjustment.
- Preserve transaction snapshots, ledger entries, webhook/payment association history and audit data. Never hard-delete historical records or rewrite ledger rows.
- Use idempotency for retriable writes/webhooks and concurrency-safe stock/payment operations. Use optimistic version checks where specified.
- Use exact decimal arithmetic for all BDT amounts. Never use JavaScript `number` floating-point for financial calculations; serialize money as decimal strings.
- **Order-level discounts are a separate order-level economic component. Never allocate them to product lines or line-level profitability.** Line discounts remain on their lines. Subtract the order-level discount once at order/report level. No reporting allocation without explicit owner approval.
- Courier payment-level aggregate deductions remain at payment level until explicitly allocated; never duplicate them across linked orders.
- In-store orders are immediately Delivered and fully paid; no courier or outstanding balance.
- Exchange orders use normal new-order pricing and COD; do not automatically offset old-item value or create a refund.
- Protect costs and profit by permission. Enforce all permissions, store access and record ownership on the server; prevent IDOR.
- No supplier payments, payroll/attendance, expense templates, tags, extra customer charges beyond delivery, server-side drafts, partial dispatch or automatic exchange price offsets/refunds unless specifications are explicitly changed.

## 8. Security, reliability and code quality

- Use secure HttpOnly session cookies and CSRF protection for browser mutations. Hash passwords and reset tokens. Never expose secrets or password hashes.
- Validate all input with Zod on the server. Normalize and whitelist search/sort/filter parameters.
- Enforce permission, store assignment and record-level access in every protected API operation.
- Use database transactions and row locking/atomic updates for inventory, reservations, receiving, transfers, returns, exchange selection, refunds, payment matching and allocations.
- Lock multiple stock rows in a stable order. Retry deadlocks only a bounded number of times and preserve idempotency.
- Keep external courier calls outside database transactions. Persist attempt/outbox state first; only mark success after provider confirmation. Failures must be retryable and visible.
- Deduplicate courier webhook event IDs and provider payment IDs. Older events must not regress newer state or repeat effects.
- Preserve before/after audit data, actor, timestamp, record and required reason for overrides/high-impact operations.
- Use UTC for stored instants and `Asia/Dhaka` for business display/date boundaries. Use BDT.
- Keep modules cohesive, files/components appropriately sized, dependencies minimal and error handling consistent. Do not log credentials, tokens or sensitive customer data unnecessarily.

## 9. Progress and Git discipline

Keep `docs/progress.md` concise and update it as work proceeds, but **do not stop or wait for approval after an update**. Track the current stage, completed modules, important files, database actions, genuine blockers and next stage. `docs/additional-change.md` is a concise record of technical assumptions and approved deviations (date, area, decision, reason, approval if required).

Do not make phase-by-phase commits or pushes a prerequisite for continuing. Never force-push or overwrite remote work. Do not commit secrets, `.env`, database dumps or generated credentials. Follow any explicit repository Git workflow; otherwise leave a coherent working tree and report its status at handover.

## 10. Final instruction

**Complete the whole application in one continuous run: structure → database → backend/API → frontend → final verification.** Finish each stage and move directly to the next. Do not stop after a phase, ask for phase approval, run tests before the frontend is complete, or deliver a partial phase report. When an environment limitation prevents a live operation, document it and continue implementing every independent part. Deliver one final, honest report describing what is complete, what was actually verified, and any remaining owner action.
