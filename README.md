# Amrutha Dairy Farm

A complete farm-to-door dairy storefront and farm management console. Customers
browse and order fresh milk, set up recurring deliveries, collect at the farm
gate, track orders and talk to the farm by voice. The owner runs orders, stock,
customers, coupons, payments and settings from a separate admin dashboard.

The public catalogue starts with **milk only** (500 ml, 1 litre and a 5 litre
can). Curd, paneer and ghee exist as inactive products in the database so the
owner can activate them later from **Admin → Products** without a code change.

## Stack

| Layer | Choice |
| --- | --- |
| UI | React 19 + Vite, hash routing, no router dependency |
| API | Hono on Cloudflare Workers |
| Database | Cloudflare D1 (SQLite), schema and seed created idempotently |
| Files | R2 bucket `FILES` for customer voice recordings |
| Auth | Sign in with Freebuff, server-side roles |
| Hosting | Freebuff Sites (`deploy.json`) |

Money is stored as integer **paise** everywhere; formatting happens in the
browser. The cart lives in `localStorage`; everything that matters is on the
server.

## Run and check

```sh
bun install
bun run dev        # Vite + local Worker + local D1. Open the printed URL.
bun test           # API tests against a real local D1 (Miniflare)
bun run typecheck  # browser + worker TypeScript
bun run build      # client bundle and Worker bundle
```

`bun run dev` binds `0.0.0.0` for Cloud previews. To keep it loopback-only:

```sh
./node_modules/.bin/vite --host 127.0.0.1
```

On a loopback origin with no auth configuration, one clearly labelled local
preview identity is used and is granted admin so both dashboards are testable.
That fallback never applies to a hosted origin and never to partial sign-in
configuration.

## Who is an admin

Admin access is checked on the server for every `/api/admin/*` request:

1. emails listed in the `ADMIN_EMAILS` environment variable (comma separated), or
2. `role = 'admin'` on the user's row in `users`, or
3. the loopback local preview identity described above.

The client only uses the role to decide whether to show the Admin link; it is
never the authority.

## Features

**Customer**

- Milk catalogue, product pages, cart, delivery quote and checkout.
- Delivery uses a saved address with browser-captured coordinates. The server
  measures the Haversine distance from the farm and refuses addresses outside
  the configured radius (30 km by default).
- Farm pickup with a morning or evening slot, no delivery fee.
- One-time orders and recurring subscriptions (daily, alternate day, weekly)
  with pause, resume and cancel.
- Coupons (`WELCOME50`, `FRESH20` seeded), delivery fee waived above a
  configurable subtotal.
- Payment is collected on handover: cash on delivery or UPI shown at the door.
  The farm marks it paid in the admin dashboard; there is no fake gateway.
- Order tracking with a real status timeline, cancellation while the order is
  still at the farm, and restocking on cancel.
- In-app notifications for status changes, payments and farm replies.
- Voice assistant (browser speech recognition and speech synthesis) that
  answers from the live catalogue, settings, orders and subscriptions.
- Voice message recording (MediaRecorder → R2) with a transcript, plus typed
  messages, and the farm's reply.
- English, Telugu and Hindi across the whole interface.

**Admin**

- Dashboard KPIs: revenue collected, orders today, total orders, active
  subscriptions, pending payments, new messages, customers, low stock and
  orders out for delivery.
- Orders: search, filter, open detail, advance status along the real flow
  (`placed → confirmed → packed → out for delivery / ready for pickup →
  delivered / picked up`), cancel, and record payment.
- Products: create, edit, activate/deactivate, change price and stock.
- Subscriptions: view and manage all customer subscriptions, run due
  deliveries.
- Messages: play customer recordings, reply, mark resolved.
- Payments, customers, coupons and farm settings (radius, fees, farm location,
  hours, pickup window, support phone).

## Customer accounts

Sign-in uses **Sign in with Freebuff** (Google, GitHub or Apple). The project
never collects, hashes or stores a password: the identity provider owns
credentials, recovery and any two-step checks, and the server only ever sees
the public `sub`, name and email.

| Route | Purpose |
| --- | --- |
| `/login` (also `/signin`) | Customer login; signed-in visitors go to the dashboard |
| `/register` | Two-step onboarding: create the secure sign-in, then save the farm profile |
| `/forgot-password` | Explains that credentials live with the provider and links to each provider's real recovery flow, plus the farm phone |
| `/account` | The customer's own dashboard |
| `/account/profile` | Edit name, mobile, delivery address, village, PIN, language; sign out |

Registration collects full name, mobile number, email (read-only, managed by
the provider), delivery address, village or town, PIN code and preferred
language. It also offers an optional one-tap location capture so the saved
address can be used for the 30 km delivery check. A database migration adds
the profile columns to existing `users` rows in place.

Authorization is entirely server-side: every profile read or write is bound to
the authenticated `sub`, the request body can never choose a user, and role is
ignored from the client. Validation replies carry stable codes (`name`,
`phone`, `address`, `village`, `pincode`, `language`) that the interface
translates into English, Telugu or Hindi.

Signing out is a `POST` to `/auth/freebuff/signout`; the provider clears its
HttpOnly session cookie, so no token is ever kept in localStorage.

## Layout

```
src/
  shared/types.ts      API and domain types
  shared/i18n.ts       en / te / hi dictionaries
  worker/
    app.ts             middleware, auth gate, route registration
    auth.ts            Freebuff auth + loopback preview identity
    authz.ts           profile sync and admin role resolution
    db.ts              D1 schema, seed data, settings, row mappers
    pricing.ts         distance, coupons, quote building
    orderService.ts    order placement and subscription runs
    stock.ts           stock guard helpers
    assistant.ts       trilingual assistant answers
    routes/public.ts   health, session, catalogue, settings
    routes/customer.ts addresses, quote, orders, subscriptions, voice
    routes/admin.ts    farm management endpoints
  client/
    lib/               api, i18n, router, cart, session, formatting
    components/        shell, UI primitives, product card, address form
    pages/             home, shop, cart, checkout, sign in, account
    admin/             dashboard, orders, products, messages, operations
    voice/             speech recognition/recording and assistant panel
tests/app.test.ts      API behaviour against a real local D1
```

## Database

Tables: `users`, `addresses`, `products`, `coupons`, `orders`, `order_items`,
`order_events`, `subscriptions`, `notifications`, `voice_messages`, `settings`.
Everything is created with `CREATE TABLE IF NOT EXISTS` and the seed inserts
only run when the product table is empty, so repeated boots and redeploys keep
existing data. All queries bind parameters and scope customer rows by the
authenticated `sub`.

## Deploy with Freebuff Sites

1. Create or inspect the Site with the Sites tools and target **preview** first.
2. Provision D1 storage as `DB` and R2 storage as `FILES`
   (`sites_add_storage`), then enable sign-in if accounts are needed.
3. Add `ADMIN_EMAILS` in Sites → Secrets (or as a project variable) with the
   owner's email so the first admin can reach the dashboard.
4. Build and deploy with `sites_deploy` and `deploy.json`. Sites injects
   `FREEBUFF_CLIENT_ID`, `FREEBUFF_ISSUER` and `APP_ORIGIN`.

Read `node_modules/@freebuff/auth/AGENTS.md` before changing sign-in. Never
derive the canonical origin from a request Host header. Private responses are
`private, no-store` and state-changing requests from a foreign origin are
refused.

## Tests

`bun test` runs the Hono app against a real local D1 database through
Miniflare. It covers the milk-only catalogue, signed-out refusals and cache
headers, delivery pricing and the 30 km radius, coupon minimums and caps,
order creation with stock movement and restock on cancel, inactive-product
rejection, same-origin enforcement, customer/admin separation and the voice and
assistant endpoints. Test identities are injected into the app factory only;
the shipped Worker always uses the real auth SDK.

Hosted sign-in, real-account isolation and the R2 recording flow still need a
deployed preview to verify; the local suite does not replace those checks.
# Dairy_form
