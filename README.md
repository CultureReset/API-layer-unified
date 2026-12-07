# api-layer-unified

**What it is.** A small standalone multi-tenant API (Node, Express, Supabase) meant to be "the one API" for a white-label directory and app-store style platform: tenants (businesses) sign in, install first-party Apps, link third-party Connectors, edit a public profile, and an admin edits the catalogs and every tenant's listing. It is an August 2026 experiment, not a part of the running A NEXT GENT stack.

**What it does.** Verifies Supabase Auth tokens, maps the user to a tenant or a platform admin, and serves catalog, install, content, profile, directory and one real app (Booking) over REST on port 4000. It also carries 14 reusable backend patterns copied out of other repos into `lib/extracted/`, mostly unused.

**Status.** Early prototype. 7 commits on main, all dated 2026-08-30; no commits since. The API starts and `npm run check` passes, but the migration has never been run against a live database per its own commit message, the Composio connect flow is a stub, and there are no tests in the repo.

## Where it fits

Standalone by design. The previous README says it shares no code or database with `gcr-api-clean` or any other repo, and it is not wired into Jarvis, Paperclip, the box phone or the receipt trail. Its patterns were copied from `gcr-api-clean`, `cybercheck-cloud`, `cybercheck-orchestrator`, `cybercheck-api-database` and `Admin-dashboard-main`. The tenant, directory and app-store model resembles the CyberCheck business network and VAPPS Store ideas in the wider product, but this repo is a separate rebuild of that shape. The `API` and `Toast` repos are unrelated.

## How it works

1. `server.js` loads env, adds CORS, JSON parsing and a rate limiter (120 requests per minute) keyed on a SHA-256 hash of the Authorization header, falling back to IP when there is no credential.
2. Routes are mounted with `mount(path, middleware, loader)`, which wraps `require()` in a try so one broken route file logs an error at boot instead of crashing the server.
3. Tenant routes go through `middleware/tenantAuth.js`: it verifies the bearer token with `supabase.auth.getUser()`, then looks the user up in `tenant_members` to set `req.tenantId`. No tenant id is accepted from the URL or body. Admin routes use `middleware/adminAuth.js`, which checks `platform_admins`.
4. `routes/apps.js` and `routes/connectors.js` list catalogs and record installs in `tenant_apps` / `tenant_connectors` as status rows (installed, uninstalled; pending, connected, error, disconnected), not inserts and deletes. Apps and Connectors share no tables and no code on purpose.
5. `routes/apps/booking.js` is the one real app. `lib/requireApp.js` blocks it unless the tenant has the `booking` app installed. It manages resources, time slots, prices and bookings.
6. `routes/public.js` serves `GET /api/public/:slug`, the only unauthenticated route: public listing and link-tree data for one tenant.
7. Errors: `lib/errors.js` (`ApiError`, `badRequest`) and `lib/asyncHandler.js` feed a final error handler in `server.js`. Older routes still return inline error JSON.
8. `scripts/check-no-hardwiring.mjs` (`npm run check`) fails if a route branches on a tenant, a URL is hardcoded outside `db.js`, or Apps and Connectors import each other. I ran it: no violations.

## What's inside

| Path | Contents |
|---|---|
| `server.js`, `db.js` | App wiring; Supabase service-role client built from env |
| `middleware/` | `tenantAuth.js`, `adminAuth.js` |
| `lib/` | `errors.js`, `asyncHandler.js`, `requireApp.js` |
| `routes/` | `apps.js`, `connectors.js`, `content.js`, `profile.js`, `public.js`; admin: `admin-tenants.js`, `admin-apps-catalog.js`, `admin-connectors-catalog.js`, `admin-directory.js`; `apps/booking.js` (resources, time-slots, price, bookings) |
| `migrations/001_init.sql` | One schema, 14 tables: `tenants`, `tenant_members`, `platform_admins`, `apps_catalog`, `tenant_apps`, `connectors_catalog`, `tenant_connectors`, `booking_resources`, `booking_time_slots`, `booking_prices`, `booking_addons`, `bookings`, `content_sections`, `tenant_profiles`. RLS locks tables to the service role |
| `lib/extracted/` | 14 standalone patterns, one file each with a source header: signed OAuth state, webhook HMAC check, AES-256-GCM credential vault, identifier whitelist, transactional outbox, per-seat grants, provider-slot registry, AI provider router, tokenized scoped link, audit log, external API client, CSV parser, tenant memory store, fail-closed config. None are imported by `server.js` |
| `scripts/check-no-hardwiring.mjs` | The hardwiring gate |
| `.env.example` | Variable names only |

## Run / deploy

```
# create a NEW Supabase project, then run migrations/001_init.sql on it
cp .env.example .env     # fill SUPABASE_URL, SUPABASE_SERVICE_KEY, optionally PORT
npm install
npm start                # :4000   (npm run dev for --watch; npm run check for the gate)
```

Env var names: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `PORT`. After sign-up, add your user id to `platform_admins` by hand, then seed `apps_catalog` / `connectors_catalog` through the admin routes and add a `tenants` plus `tenant_members` row. Routes: `GET /api/health`, `GET /api/whoami`, `/api/public/:slug`, `/api/profile`, `/api/apps/*`, `/api/apps/booking/*`, `/api/connectors/*`, `/api/content`, `/api/admin/{tenants,apps-catalog,connectors-catalog,directory}`. No Dockerfile or hosting config.

## Last month

Nothing since 2026-11-07. The full history is 7 commits on 2026-08-30, in order: initial API layer (Supabase Auth, apps and connectors, content), a Booking app, install-lifecycle model, tenant profile and directory, squashing three migrations into one, rate limiting and fail-safe mounting and the hardwiring check, and the 14 extracted patterns. A branch `docs/product-readme` (2026-11-28) adds a short README note; a third branch `claude/repo-code-analysis-y4n1k7` also exists.

## Gaps and risks

- No tests in the repo, although the last commit message says each extracted pattern has "a functional test proving it actually works"; I found none. Only `credential-vault.js` and `identifier-whitelist.js` mention testing in comments.
- The schema has not been applied to a live database (commit message), so the routes are unproven end to end.
- The Composio OAuth connect step only records `pending`; nothing flips it to `connected`.
- Booking `POST /bookings` does no capacity or double-booking check and does not validate the time slot belongs to the tenant.
- Most routes still use inline error handling; the shared error helpers are only a safety net. CORS is open to all origins.
- `db.js` uses the service-role key, which bypasses RLS, so every query must filter by `req.tenantId` by hand.
- Overlaps conceptually with `gcr-api-clean` and the CyberCheck repos it was copied from.
- No committed secrets found; `.env.example` holds placeholders only.
