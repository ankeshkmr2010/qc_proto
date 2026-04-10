# QC_PROTO — Claude Instructions

Quick commerce MVP learning project. Build component by component, phase by phase.
Notion doc: https://www.notion.so/33b02bd48fcd8188a4d6c3861b5badd9

---

## What this project is

A full q-commerce platform (sub-1-hour delivery) with three portals:
- **Customer** — browse catalog, cart, checkout, real-time order tracking
- **Store Owner** — live order queue, inventory management, agent management
- **Admin** — store/geofence setup, product catalog, user management, analytics

Q-commerce differs from e-commerce in: location-gated catalog (user pinned to a dark store by geofence), real-time inventory reservation, live order status, delivery agent dispatch.

---

## Repo structure

```
QC_PROTO/
├── backend/               # Go monolith (Gin)
│   ├── cmd/server/        # main.go entrypoint
│   ├── internal/          # all business logic (not importable externally)
│   │   ├── catalog/
│   │   ├── cart/
│   │   ├── orders/
│   │   ├── inventory/
│   │   ├── dispatch/
│   │   ├── tracking/
│   │   └── admin/
│   ├── migrations/        # golang-migrate SQL files (up + down)
│   └── locales/           # go-i18n TOML files (en.toml, es.toml)
├── fe/                    # Frontend monorepo (Turborepo + pnpm)
│   ├── apps/
│   │   ├── customer/      # Next.js — port 3000
│   │   ├── store-portal/  # Next.js — port 3001
│   │   └── admin/         # Next.js — port 3002
│   ├── packages/
│   │   ├── ui/            # Shared shadcn/ui components
│   │   ├── types/         # Shared TypeScript types (mirror Go JSON shapes)
│   │   └── api-client/    # Typed fetch wrapper (injects Bearer token)
│   ├── turbo.json
│   └── pnpm-workspace.yaml
├── docker-compose.yml     # Local dev (hot reload)
├── docker-compose.prod.yml
└── CLAUDE.md              # This file
```

---

## Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Backend | Go + Gin | net/http compatible, largest ecosystem |
| Database | PostgreSQL 16 + PostGIS | Geofencing (ST_Within), agent proximity (ST_Distance) |
| DB client | pgx v5 + pgxpool | No ORM. Raw SQL. Manual scanning. |
| Message queue | NATS JetStream | Single binary. At-least-once. Pull consumers. |
| Auth | Keycloak (self-hosted, :8180) | OIDC provider. Backend is resource server only — validates tokens, never issues them. |
| Frontend | Next.js 14+ App Router | Three separate apps in Turborepo monorepo inside fe/ |
| i18n (FE) | next-intl | URL-based locale routing /en/... and /es/... |
| i18n (BE) | go-i18n v2 | TOML locale files, Gin middleware |
| Real-time | gorilla/websocket | WebSocket hub: order status push + agent location |
| Deployment | Docker + Docker Compose | Air for Go hot reload in dev |

---

## Local dev ports

| Service | Port |
|---|---|
| Go backend | 8080 |
| Customer portal | 3000 |
| Store portal | 3001 |
| Admin portal | 3002 |
| PostgreSQL | 5432 |
| NATS client | 4222 |
| NATS monitor | 8222 |
| Keycloak | 8180 |

---

## Build order (phases)

Work through these in order. Each phase must be locally testable before moving on.

### Phase 0 — Project Foundation
Goal: all containers up, health check passes, DB connected.
- [ ] `backend/` Go module, Gin `/health` endpoint
- [ ] `fe/` Turborepo setup with three Next.js apps + three packages
- [ ] `docker-compose.yml`: postgis, nats, keycloak, backend, three FE apps
- [ ] Keycloak realm `qc-proto`, three clients, four roles (CUSTOMER, STORE_STAFF, DELIVERY_AGENT, ADMIN)
- [ ] Custom protocol mapper: `store_id` claim for STORE_STAFF and DELIVERY_AGENT tokens
- [ ] First migration: `users` table (id = Keycloak sub UUID, no password_hash)
- [ ] Done when: `curl localhost:8080/health` → 200. Keycloak admin at localhost:8180/admin.

### Phase 1 — Auth
Goal: all portals authenticate via Keycloak. Backend validates tokens. Role gates work.
- [ ] Go middleware: fetch JWKS from Keycloak on startup, cache public key
- [ ] Go middleware: validate Bearer JWT, extract sub/roles/store_id, inject to Gin context
- [ ] Role gate: `RequireRole("ADMIN")` etc.
- [ ] First-login upsert: INSERT INTO users ... ON CONFLICT (id) DO UPDATE
- [ ] Customer portal: next-auth + Keycloak provider, Google social login
- [ ] Store/Admin portal: Keycloak email login
- [ ] fe/packages/api-client: base fetch with Authorization header injection
- [ ] next-intl wired in customer portal (EN + ES, URL routing)
- [ ] Done when: Google login → token → protected Go route returns 200. Wrong role → 403.

### Phase 2 — Store & Catalog
Goal: Admin creates store + geofence. Customer location resolves to store. Products visible.
- [ ] Migrations: stores, categories, products, inventory
- [ ] `POST /api/v1/store/detect` — PostGIS ST_Within geofence lookup
- [ ] `GET /api/v1/catalog/categories` and `GET /api/v1/catalog/products` (store-scoped)
- [ ] Admin portal: create store with geofence polygon drawn on map (Leaflet or Mapbox)
- [ ] Admin portal: create categories and products, set inventory per store
- [ ] Customer portal: location prompt → store detect → catalog home
- [ ] Done when: admin creates store + 10 products, customer sees those products.

### Phase 3 — Cart & Checkout
Goal: customer adds items (inventory reserved atomically), places order.
- [ ] Migrations: carts, cart_items, orders, order_items, order_events
- [ ] Cart endpoints: GET, POST item, PATCH qty, DELETE item, DELETE cart
- [ ] Optimistic locking on inventory reservation (version column UPDATE, retry on 0 rows)
- [ ] Cart abandonment cleanup: background goroutine releasing reservations past TTL
- [ ] `POST /api/v1/orders` — create order from cart, publish order.confirmed to NATS
- [ ] Customer portal: cart drawer, checkout page, order confirmation screen
- [ ] Done when: add items → checkout → order in DB → NATS event visible in :8222.

### Phase 4 — Store Portal (Order Queue)
Goal: store staff see live incoming orders, manage status. Customer sees updates.
- [ ] `GET /api/v1/store/orders` (filtered by status)
- [ ] `PATCH /api/v1/store/orders/:id/status` — order state machine transitions
- [ ] On each transition: insert order_events row, publish order.status_changed to NATS
- [ ] WebSocket hub: NATS consumer → broadcast to subscribed customer connections
- [ ] `ws://localhost:8080/ws/orders/:order_id` — token in query param
- [ ] Store portal: login, live order queue (Kanban: NEW | PICKING | PACKED), accept/reject
- [ ] Customer portal: order tracking page with WebSocket live status updates
- [ ] Done when: place order → appears in store portal → accept → customer sees CONFIRMED in real time.

### Phase 5 — Delivery Agents & Dispatch
Goal: agents tracked, nearest agent auto-assigned on order confirmation.
- [ ] Migrations: delivery_agents, agent_locations, agent_location_history
- [ ] `POST /api/v1/agent/location` — upsert current location (called every 5-10s)
- [ ] `PATCH /api/v1/agent/status`
- [ ] Dispatch worker: NATS pull consumer on order.confirmed → ST_Distance nearest agent → assign
- [ ] If no agents: retry up to 3x with 30s delay, then alert store staff
- [ ] Store portal: agent list, manual assignment override
- [ ] Admin portal: create agent users, assign to store
- [ ] Done when: order confirmed → dispatch assigns nearest agent → order DISPATCHED → agent ON_DELIVERY.

### Phase 6 — Inventory Management
Goal: store staff view and adjust stock. Inventory permanently deducted on delivery.
- [ ] `GET /api/v1/store/inventory`
- [ ] `PATCH /api/v1/store/inventory/:product_id` — stock adjustment
- [ ] `PATCH /api/v1/store/products/:id/active` — activate/deactivate product
- [ ] On order DELIVERED: UPDATE inventory SET quantity=quantity-deducted, reserved=reserved-deducted
- [ ] Store portal: inventory list, edit stock modal, low-stock highlight (threshold: 5 units)
- [ ] Done when: full lifecycle accurate — reserve on add-to-cart, deduct on delivery.

### Phase 7 — Admin Portal & Analytics
Goal: admin has full platform visibility without touching the database.
- [ ] Admin portal: store management (list, create with geofence, edit, activate/deactivate)
- [ ] Admin portal: product catalog management (CRUD products and categories)
- [ ] Admin portal: user management (all roles, create, deactivate)
- [ ] Admin portal: all-stores order overview with filters
- [ ] `GET /api/v1/admin/analytics/summary` — orders, revenue, avg fulfillment time, cancellation rate
- [ ] Admin portal: analytics dashboard
- [ ] Done when: admin manages the full platform from the portal.

### Phase 8 — Polish & Production
Goal: production Docker setup, full i18n, edge case handling.
- [ ] Multi-stage production Dockerfiles for backend and all three portals
- [ ] docker-compose.prod.yml
- [ ] Full EN + ES string coverage in all three portals
- [ ] Error boundaries and loading states everywhere
- [ ] Reservation TTL cleanup tested
- [ ] Dispatch retry logic tested (no agents available)
- [ ] README: local setup, seed data instructions

---

## Key architectural rules

**Inventory reservation:**
```sql
UPDATE inventory
SET reserved = reserved + $qty, version = version + 1
WHERE store_id=$1 AND product_id=$2 AND version=$3 AND (quantity - reserved) >= $qty;
-- 0 rows = version conflict (retry up to 3x) OR out of stock (409)
```

**Auth middleware (Go):**
- Fetch Keycloak JWKS on startup, cache public key — no Keycloak call per request
- Extract: `sub` (→ user ID), `realm_access.roles`, custom `store_id` claim
- Set on Gin context, used by downstream handlers and role gates
- First seen `sub`: upsert into `users` table

**Order state machine transitions (valid only):**
```
PENDING → CONFIRMED (store accepts)
PENDING → CANCELLED (store rejects or timeout)
CONFIRMED → PICKING
PICKING → PACKED
PACKED → DISPATCHED (agent assigned)
DISPATCHED → DELIVERED
DISPATCHED → CANCELLED
```
Each transition: update orders.status + insert order_events row + publish order.status_changed to NATS.

**NATS subjects:**
- `order.confirmed` — published on order creation, consumed by dispatch worker
- `order.status_changed` — published on every status transition, consumed by WebSocket hub
- `agent.location.<agent_id>` — published by agent ping, consumed by WebSocket hub + history writer

**Geofence lookup:**
```sql
SELECT id, name FROM stores
WHERE ST_Within(ST_MakePoint($lng, $lat)::GEOGRAPHY, geofence)
AND is_active = true LIMIT 1;
```
Note: ST_MakePoint is (longitude, latitude) — not (lat, lng).

**Backend module wiring (main.go pattern):**
```go
pool, _ := pgxpool.New(ctx, os.Getenv("DB_URL"))
nc, _   := nats.Connect(os.Getenv("NATS_URL"))
js, _   := nc.JetStream()

router := gin.New()
router.Use(middleware.Auth(keycloakJWKS), middleware.I18n(bundle))

v1 := router.Group("/api/v1")
catalog.RegisterRoutes(v1, pool)
cart.RegisterRoutes(v1, pool, js)
orders.RegisterRoutes(v1, pool, js)
// ...

go dispatch.StartWorker(ctx, pool, js)
go tracking.StartHub(ctx, pool, nc)

router.Run(":8080")
```

---

## Coding conventions

- **No ORM.** Raw SQL via pgx. All queries in the module they belong to (e.g., orders package owns all order queries).
- **No global state.** Pass pool and nats.Conn as function args or embed in a struct receiver.
- **Errors are values.** Always check `if err != nil`. Never ignore errors with `_` in business logic.
- **Migrations only forward.** Never edit a migration that has been run. Add a new one.
- **SQL injection prevention.** Always use `$1, $2` positional parameters. Never string-interpolate into SQL.
- **Context everywhere.** All DB calls and HTTP calls receive `context.Context` from the Gin handler.
- **API response shape:**
  - Success: `{"data": {...}}` or `{"data": [...]}`
  - Error: `{"error": {"code": "OUT_OF_STOCK", "message": "<localised string>"}}`
  - `code` is stable and machine-readable. `message` is localised via go-i18n.
- **Pagination:** cursor-based on all list endpoints. `?limit=20&before=<id>`.
- **Frontend:** prefer Server Components. Use Client Components only when you need interactivity or WebSocket. Never fetch data in a Client Component that could be fetched in a Server Component.

---

## Environment variables (backend)

```
DB_URL=postgres://qc_user:qc_pass@postgres:5432/qc_proto
NATS_URL=nats://nats:4222
KEYCLOAK_URL=http://keycloak:8180
KEYCLOAK_REALM=qc-proto
PORT=8080
```

---

## Current status

Starting from scratch. Begin with Phase 0.
Check off tasks in this file and in the Roadmap Notion page as phases complete.
