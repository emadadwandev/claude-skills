# Sample Logic Audit Report

> **Illustrative example.** This report is for a fictional food-ordering system. It shows the format `logic-audit` produces; the code paths and findings are invented for demonstration.

---

## 1. Summary

| | |
|---|---|
| **Scope** | Orders module: create, list, cancel, payment webhook |
| **Stack** | NestJS + Prisma + PostgreSQL (API) · Next.js (web admin) · Flutter (customer app, iOS/Android) |
| **Flows traced** | 6 (4 executed with scratch tests, 2 traced only) |
| **Findings** | 1 Critical · 2 High · 2 Medium · 1 Low |

---

## 2. System Card and Business Rules

**System Card:** The Flutter app and the Next.js admin call the REST API. The API uses Prisma on PostgreSQL. A payment provider sends webhooks to `/payments/webhook`. A Redis cache holds menu data.

**Business Rules**

| ID | Rule | Source |
|---|---|---|
| R1 | Order total = Σ(line price × qty) − discount + tax, rounded **once** at the end to 2 decimals | PRD §4.2 |
| R2 | Only the order owner (or an admin) can cancel an order, and only while its status ∈ {PENDING, CONFIRMED} | PRD §5.1 |
| R3 | Status flow: PENDING → CONFIRMED → PREPARING → READY → DELIVERED. CANCELLED is reachable only from PENDING or CONFIRMED | PRD §5.3 |
| R4 | One payment webhook event must change the order state exactly once | Inferred (confirmed by the user) |
| R5 | Customers see only their own orders | Inferred from guard naming (confirmed by the user) |

---

## 3. Findings

### [CRITICAL][Logic][Confirmed] Any logged-in user can cancel any order
```
Where   : src/orders/orders.controller.ts:61, src/orders/orders.service.ts:88
Rule    : R2
Scenario: User A (customer) calls PATCH /orders/{orderOfUserB}/cancel
Expected: 403, order unchanged
Actual  : 200, order B status = CANCELLED
Cause   : JwtAuthGuard checks login only; service never compares order.userId with the caller
Fix     : in cancel(), load order with where: { id, userId: user.id } unless user.role === ADMIN
```

### [HIGH][Logic][Confirmed] Order can be cancelled while PREPARING
```
Where   : src/orders/orders.service.ts:92
Rule    : R3
Scenario: order.status = PREPARING, owner calls cancel
Expected: 409, status unchanged
Actual  : 200, status = CANCELLED; kitchen display still shows the order
Cause   : condition is `status !== 'DELIVERED'` instead of an allow-list
Fix     : const CANCELLABLE = ['PENDING','CONFIRMED']; reject otherwise. Use a transition map for all status changes.
```

### [HIGH][Logic][Traced] Duplicate payment webhook confirms the order twice and sends two notifications
```
Where   : src/payments/webhook.controller.ts:34
Rule    : R4
Scenario: provider retries the same event (same event.id) after a slow 200
Expected: second delivery is ignored
Actual  : status re-set to CONFIRMED, loyalty points added twice, two push notifications
Fix     : store processed event IDs (unique column); skip when already seen; wrap in a transaction
```

### [MEDIUM][DB][Confirmed] N+1 queries on GET /orders
```
Where   : src/orders/orders.service.ts:40-52
Now     : 1 + 2N queries (N = 50 orders → 101 queries)
After   : 1 query
Cause   : loops over orders and calls findMany(items) and findUnique(customer) per order
Fix     : prisma.order.findMany({ include: { items: true, customer: { select: { id, name } } }, take, skip })
```

### [MEDIUM][Network][Traced] Flutter app refetches the order list twice after a cancel
```
Where   : lib/features/orders/bloc/order_bloc.dart:77, lib/features/orders/view/orders_screen.dart:41
Scenario: customer cancels an order from the list
Now     : PATCH /cancel + GET /orders (bloc) + GET /orders (screen's didChangeDependencies)
After   : PATCH /cancel only; update the item in local state from the response
Note    : traced only; the iOS and Android paths are the same code
```

### [LOW][Logic][Suspected] Rounding per line instead of once at the end
```
Where   : src/orders/pricing.ts:18
Rule    : R1
Scenario: 3 single-unit lines at 2.345 each, 14% tax
Expected: total rounded once → 8.02
Actual  : each line rounded first (2.67 × 3) → 8.01
Assumption: the PRD's "rounded once" applies to tax as well; please confirm with finance
```

---

## 4. Flow traces (short form)

```
FLOW: Customer cancels order
UI      : OrdersScreen → OrderBloc.add(CancelOrder)
Client  : PATCH /orders/:id/cancel
Guard   : JwtAuthGuard (login only, no ownership check)   ← Finding 1
Service : OrdersService.cancel → findUnique → update → create(audit)   [3 queries, no transaction]
Response: 200 {order} → bloc refetches list + screen refetches list   ← Finding 5
Rules   : R2, R3
```

```
FLOW: Payment webhook
Provider: POST /payments/webhook (may retry)
Service : verify signature → find order → update status → add points → notify
DB      : 4 queries, no idempotency key, no transaction   ← Finding 3
Rules   : R4
```

---

## 5. Not covered and assumptions

- iOS-specific push handling was traced, not executed (no iOS simulator on Linux).
- Admin web refund flow was out of scope.
- R4 and R5 were inferred and then confirmed by the user. Finding 6 depends on an unconfirmed reading of R1.

---

## 6. Suggested regression tests

1. `cancel()` by a non-owner returns 403 (Finding 1).
2. `cancel()` for each status in {PREPARING, READY, DELIVERED} returns 409 (Finding 2).
3. The same webhook event sent twice changes the order once and sends one notification (Finding 3).
4. `GET /orders` with 50 orders runs ≤ 2 queries, using a query-count assertion (Finding 4).
5. Bloc test: cancel emits the updated list without calling `GET /orders` (Finding 5).
