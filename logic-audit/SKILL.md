---
name: "logic-audit"
description: "Audit any codebase (backend, web, iOS/Android) for logic errors and unneeded database/API calls by learning the intended logic and simulating real flows end to end."
---

# Logic Audit

This skill checks whether the code **does what the system is designed to do**. It is not a linter. Don't report syntax, formatting, naming or style issues unless they cause wrong behavior.

It answers three questions:
1. **Correctness:** does every flow produce the result the design intends, for every realistic input and state?
2. **Efficiency:** does every flow touch the database and network only as much as it needs to?
3. **Consistency:** do the frontend, mobile, backend and database agree on rules, shapes and states?

It works for any stack, because it builds its own model of each system before it judges anything.

---

## Phase 0: Scope and stack detection

1. Ask the user which area to audit (the whole system, one module, one feature, or a diff/PR). If they don't say, start with the riskiest areas: money, auth/permissions, state machines, data writes and integrations.
2. Detect the stack from manifests and configs:
   - Backend: `package.json` (NestJS, Express), `composer.json` (Laravel), `requirements.txt`/`pyproject.toml`, `go.mod`, etc.
   - ORM/DB: `schema.prisma`, migrations, TypeORM entities, Eloquent models, raw SQL.
   - Web: Next.js, React, Vue/Nuxt, Vuetify, Angular.
   - Mobile: `pubspec.yaml` (Flutter), `ios/` + `android/` folders, React Native, native Swift/Kotlin.
   - Infra: Docker compose, queues, cron jobs, webhooks, caches (Redis).
3. Record the stack in a short **System Card**: apps, languages, frameworks, DB, how the apps talk to each other (REST, GraphQL, WebSocket, MQTT, etc.).

## Phase 1: Learn the intended logic (the "design truth")

You can't find a logic error without knowing what "correct" means. Build the intent model **before** reading the implementation in detail.

Sources, strongest first:
1. PRDs, specs, architecture docs, `CLAUDE.md`, ADRs, README, tickets the user gives you.
2. Existing tests (they describe expected behavior).
3. DB schema constraints (unique, FK, enums, nullability, defaults).
4. Validation DTOs/schemas, API contracts (OpenAPI, GraphQL schema).
5. Naming, comments and UI copy (weakest; treat as hints).

Output a numbered list of **Business Rules / Invariants**, each one testable. For example:
- `R1` An order total = sum(line price × qty) − discount + tax, rounded once at the end.
- `R2` A user can only cancel their own order, and only while status ∈ {PENDING, CONFIRMED}.
- `R3` Status flow: PENDING → CONFIRMED → PREPARING → READY → DELIVERED; CANCELLED is reachable only from PENDING/CONFIRMED.

If no documentation exists, infer the rules and **mark each one as inferred**. Before you report findings that depend on an inferred rule with high-impact (money, permissions, deletion), confirm that rule with the user.

## Phase 2: Map the system

Build a map of everything that can trigger logic:
- **Backend entry points:** routes/controllers, resolvers, queue consumers, cron jobs, webhooks, event listeners, middleware/guards/interceptors.
- **Data layer:** models/entities, relations, indexes, transactions, repositories, raw queries.
- **Web:** pages/routes, state stores (Pinia/Redux/Zustand/React Query), API client, forms and client-side validation.
- **Mobile:** screens, navigation, state management (Bloc/Provider/Riverpod/GetX), API client, local storage/offline cache, background tasks, push handling, platform branches (`Platform.isIOS` / `isAndroid`), permissions and app lifecycle (resume/pause/kill).

Use search tools to sweep for these widely. Don't assume a folder layout.

## Phase 3: Trace flows end to end

For each important user action or system event, write a **Flow Trace**:

```
FLOW: Customer cancels order
UI      : OrderDetailsScreen → onCancel() → OrderBloc.add(Cancel)
Client  : api.patch('/orders/:id/cancel')
Guard   : JwtAuthGuard → (ownership check? where?)
Service : OrdersService.cancel(id, user)
DB      : findUnique(order) → update(status) → create(audit)   [3 queries, tx? no]
Side fx : refund job queued? notification sent?
Response: 200 {order} → bloc emits Cancelled → UI refetches list (extra call?)
Rules   : R2, R3
```

The trace has to cross every layer. Many logic bugs sit at the boundaries, for example when the frontend allows something the backend rejects, or the backend returns a shape the app parses wrongly.

## Phase 4: Simulate

Run each flow against concrete scenarios, not abstract reading. For every flow, build a scenario matrix:

| Type | Examples |
|---|---|
| Happy path | Normal valid input |
| Boundaries | 0, 1, max, empty list, exactly-at-limit, last page |
| Invalid / missing | null, undefined, empty string, wrong type, deleted relation |
| State | Every status in the state machine, including the ones that should be refused |
| Permissions | Owner, other user, admin, unauthenticated, expired token |
| Time | Timezones, DST, midnight crossing, end of month, expired/future dates |
| Concurrency | Double submit, two users at once, retry after timeout, webhook delivered twice |
| Failure mid-flow | DB write ok + external call fails; network drop on mobile; app killed |
| Platform | iOS vs Android branches, permission denied, background/foreground, offline then online |

For each scenario, write **Input → Expected (from rules) → Actual (from trace)**. A mismatch is a finding.

### Execute when possible (this is stronger than reasoning)
Prefer real execution to mental simulation whenever the environment allows it:
- Run the existing test suite first and note any failures.
- Write **throwaway** scenario tests or scripts in a scratch folder. Don't commit them unless the user asks.
- Spin up the DB (Docker, SQLite or a test DB) and seed only the data the scenario needs.
- **Count queries** by turning on query logging:
  - Prisma: `new PrismaClient({ log: ['query'] })`
  - TypeORM: `logging: true`
  - Laravel: `DB::enableQueryLog()` / `DB::listen()` or Telescope/Debugbar
  - Django: `connection.queries` / `assertNumQueries`
  - Sequelize: `logging: console.log`
- Web: run unit and component tests. If a browser is available, watch the network tab for duplicate or wasted requests.
- Flutter: `flutter test` for blocs, providers, repositories and widgets, with a mocked HTTP client that counts calls.
- iOS simulators can't run on Linux, so simulate iOS-only paths by tracing. Say clearly in the report that those paths were traced, not executed.

## Phase 5: Checklists

### A. Logic errors
- Inverted or wrong condition (`<` vs `<=`, `&&` vs `||`, missing `!`), off-by-one, wrong default.
- Null/undefined paths, optional chaining that hides a real error, `?? 0` that hides missing data.
- Money math in floats, rounding per line vs per total, currency mix-ups, tax and discount order.
- Timezone/date errors: server vs client TZ, storing local time, date-only comparisons.
- State-machine violations: transitions the design forbids are allowed, or required ones are blocked.
- Missing authorization or ownership check (IDOR); checks done only on the frontend.
- Frontend and backend validation that don't match (limits, required fields, enums).
- Multi-step writes not in a transaction, leaving partial state on failure.
- Non-idempotent handlers for webhooks, retries, queue jobs or double taps.
- Race conditions: read-then-write without a lock or constraint, counters, stock, balances, unique slots.
- Pagination: unstable sort, items skipped or duplicated, wrong total count.
- Errors swallowed (`catch {}`), success shown to the user on failure, wrong HTTP status.
- Response-shape mismatch between the API and the client model (field renamed, nullable, nested).
- Cache not invalidated after a write, so stale data is shown.
- Mobile: state lost on resume/kill, offline queue replayed twice, the token-refresh race where many 401s trigger many refreshes.
- Dead or unreachable branches that the design needs, or extra branches it doesn't want.

### B. Unneeded database and network work
- **N+1:** a query inside a loop or `map`, or lazy-loaded relations in a list.
- The same entity fetched more than once in one request (in a guard, then the service, then a helper).
- Fetching everything and then filtering, counting or sorting in memory when the DB could do it.
- Over-fetching: `select *`, or loading deep `include`/`with` relations that are never used.
- `count()` + `findMany()` where one query or a cursor would do; `exists` done as a full fetch.
- A write followed by a re-read that the write could have returned (`update ... RETURNING`).
- Updates in a loop instead of `updateMany`/batch/upsert.
- Unbounded queries with no limit on endpoints that list data.
- Columns used in WHERE/JOIN/ORDER BY on hot paths with no index (check against the schema).
- Frontend: duplicate requests (effect dependencies, React StrictMode double-mount, watchers firing twice), a refetch after a mutation that already returned the data, polling where push exists, no request dedupe or caching.
- Mobile: API calls inside `build()`, a refetch on every navigation or resume, no debounce on search.
- Background jobs or crons doing a full table scan when an incremental query would work.

For each efficiency finding, give the **query/call count now vs after the fix** for a realistic N (for example, "list of 50 orders: 51 queries → 2").

## Phase 6: Verify before reporting

Every finding must survive this check:
1. Point to the exact `file:line` (or lines).
2. Give the scenario that triggers it (concrete input and state).
3. Give expected vs actual, and link the rule it breaks (`R#`).
4. Assign a confidence level:
   - **Confirmed:** reproduced by running a test, script or query log.
   - **Traced:** proven by step-by-step simulation across the code.
   - **Suspected:** depends on an assumption you couldn't check (say which one).
5. Drop anything that is only style or preference, or that the design explicitly allows.

If the audit is high-stakes and a subagent tool is available, have an independent agent re-check the Critical and High findings against the code without seeing your reasoning.

## Phase 7: Report

Deliver a report in this structure (as a doc, or as markdown if the user prefers):

1. **Summary:** scope, stack, how many flows were traced and how many were executed, and counts of findings by severity.
2. **System Card and Business Rules:** the rules list, with inferred rules marked.
3. **Findings**, sorted by severity (Critical → High → Medium → Low):
   ```
   [HIGH][Logic][Confirmed] Order can be cancelled after it is PREPARING
   Where   : src/orders/orders.service.ts:88
   Rule    : R3
   Scenario: order.status = PREPARING, owner calls PATCH /orders/12/cancel
   Expected: 409, status unchanged
   Actual  : 200, status = CANCELLED, kitchen keeps preparing
   Fix     : guard allowed transitions with a transition map; add a test
   ```
   ```
   [MEDIUM][DB][Confirmed] N+1 on GET /orders
   Where   : src/orders/orders.service.ts:40-52
   Now     : 1 + N queries (N=50 → 51)
   After   : 2 queries using include/whereIn
   Fix     : <short snippet>
   ```
4. **Flow traces** for the flows audited (short form).
5. **Not covered / assumptions:** paths only traced (for example, iOS-only code), rules not confirmed, and areas left out of scope.
6. **Suggested regression tests:** one per Confirmed or Traced finding.

Severity guide: **Critical** = data loss, money error, security or permission hole. **High** = a core flow gives the wrong result. **Medium** = edge-case error or a large performance waste. **Low** = minor waste or a rare edge case with low impact.

## Rules of conduct
- Read the code; never guess what a function does from its name alone.
- Don't modify project code unless the user asks. Put scratch tests and scripts in a separate folder and tell the user where.
- For large codebases, audit in slices (module by module), and say which slices are done.
- Ask the user only when a high-impact rule is ambiguous. Otherwise, state your assumption and continue.
- Answer in the user's language (Arabic or English), and keep code and identifiers as they are.