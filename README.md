# @central/bridge-web

The Central Bridge (contract v1) for runtimes built on Web standards:
Cloudflare Workers / Pages, Vercel (Node or Edge), Astro on
`@astrojs/cloudflare`, Next.js, TanStack Start, SvelteKit, Deno, Bun and
Node ≥ 22. It uses only `Request`/`Response`, `crypto.subtle`, `TextEncoder`
and `fetch` — zero runtime dependencies.

Same contract, vectors and handlers as `@central/bridge-adonis` and
`applu/central-bridge` (Laravel). Contract: `docs/central/bridge-contract.md`
in the Central repository.

```bash
npm install github:kellvembarbosa/central-bridge-web#v1.7.0
```

(Source of truth: `packages/central-bridge-web` in the Central repository;
the public repo above is an export of it.)

## Security first

> **The token is a server secret.** `CENTRAL_BRIDGE_TOKEN` signs every
> admin call to your product. Never give it a client-exposed prefix —
> `PUBLIC_` (Astro/SvelteKit), `VITE_` (Vite/TanStack), `NEXT_PUBLIC_`
> (Next.js) — or it ends up in the browser bundle. Set it with
> `wrangler secret put CENTRAL_BRIDGE_TOKEN` (Cloudflare) or as an
> encrypted/Sensitive environment variable (Vercel). Never log it.

- **Signature**: HMAC-SHA256 verified with `crypto.subtle.verify`
  (constant-time). The received signature must be exactly 64 hex chars,
  otherwise `signature_invalid`. Check order (contract §2): disabled 404 →
  IP 403 → missing token/signature/bad timestamp 401 `unauthorized` → clock
  401 `timestamp_skew` → HMAC 401 `signature_invalid`.
- **Raw body**: read once, as bytes (default limit 1 MiB → 422), hashed as
  received; JSON is parsed only after the signature is valid. Pass the
  bridge the request **before** anything reads its body.
- **Exact path**: the HMAC covers the path + raw query the Central sent.
  Rewrites, proxies, `trailingSlash` redirects or base-path stripping
  (Vercel `rewrites`, Next.js `basePath`, SvelteKit `paths.base`) must not
  change it before the bridge sees it. If they do, pass
  `getSignedPath(request)` returning the original path + query, and set
  `basePath` to the full prefix the Central calls (e.g. `/app/central-api/v1`).
- **IP allowlist**: `x-forwarded-for` is never trusted by default (its
  first entry is attacker-controlled on most hosts). Use the resolver that
  matches the platform. With `allowedIps` set and no `getClientIp`, every
  request is rejected (fail closed).
- **Writes need a shared idempotency store.** Serverless runs many
  isolates; without a shared store with an atomic lock a retry could run
  twice. Without `idempotencyStore`, every POST answers 500 instead of
  silently using memory.
- **Sanitizer**: every 200 response drops keys whose name contains
  `password, senha, hash, token, secret, segredo, document, documento, cpf,
cnpj, remember, recovery` (only `taker.document` on invoice-request is
  kept). Handler exceptions answer 500 without details.

## Usage

```ts
import { createCentralBridge, cloudflareIp, D1IdempotencyStore } from '@central/bridge-web'

const bridge = createCentralBridge({
  enabled: env.CENTRAL_BRIDGE_ENABLED === 'true',
  token: env.CENTRAL_BRIDGE_TOKEN,
  product: env.CENTRAL_BRIDGE_PRODUCT,
  allowedIps: env.CENTRAL_BRIDGE_ALLOWED_IPS, // comma-separated; empty = any IP
  getClientIp: cloudflareIp,
  idempotencyStore: new D1IdempotencyStore(env.DB),
  handlers, // BridgeHandlers: implement only what the product supports
})

// Response for /central-api/v1/*, null for anything else (fall through).
const response = await bridge(request)
```

| Option             | Default                     |                                                        |
| ------------------ | --------------------------- | ------------------------------------------------------ |
| `enabled`          | —                           | `false` → every Bridge path answers 404                |
| `token`, `product` | —                           | `CENTRAL_BRIDGE_TOKEN`, `CENTRAL_BRIDGE_PRODUCT`       |
| `handlers`         | —                           | object or lazy `() => import(...)`                     |
| `idempotencyStore` | none                        | required for POST routes                               |
| `allowedIps`       | any                         | array or comma-separated string                        |
| `getClientIp`      | none                        | `cloudflareIp`, `vercelIp`, `nodeSocketIp` or your own |
| `getSignedPath`    | `url.pathname + url.search` | original path + query when rewritten                   |
| `basePath`         | `/central-api/v1`           |                                                        |
| `now`              | `Date.now()/1000`           | unix seconds                                           |
| `maxBodyBytes`     | 1 MiB                       |                                                        |
| `logger`           | `console`                   | receives handler exceptions                            |

Handlers have the same names and signatures as `@central/bridge-adonis`:
`paymentOwner`, `subscriptions`, `searchUsers`, `findUser`, `changePlan`,
`sendPasswordReset`, `suspend` + `unsuspend`, `metrics`, `invoiceRequest` +
`receiveInvoice`, `paymentEvent` + `paymentNotice` (checkout, below). Throw `UserNotFoundError` / `BridgeError` for contract
errors.

### Client IP resolvers

| Resolver       | Trusts                                           | Use on                                                               |
| -------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| `cloudflareIp` | `cf-connecting-ip`                               | Cloudflare Workers / Pages                                           |
| `vercelIp`     | `x-real-ip`, else first `x-vercel-forwarded-for` | Vercel                                                               |
| `nodeSocketIp` | `bridge(request, { clientIp })` from the caller  | plain Node (SvelteKit `event.getClientAddress()`, h3 `getRequestIP`) |

Each resolver is only safe on its platform, where the edge sets/overwrites
that header. Using `cloudflareIp` on a host that does not strip
`cf-connecting-ip` lets anyone spoof it.

### Idempotency stores

| Store                                     | Atomic lock                         | Use on                     |
| ----------------------------------------- | ----------------------------------- | -------------------------- |
| `D1IdempotencyStore(env.DB)`              | single upsert on a primary key      | Cloudflare (Astro + D1)    |
| `UpstashIdempotencyStore({ url, token })` | `SET NX EX` + owner-checked release | Vercel, anywhere with HTTP |
| `MemoryIdempotencyStore`                  | per isolate                         | **tests only**             |

D1 needs its tables once: run `D1_IDEMPOTENCY_SCHEMA` (exported string) in a
D1 migration.

> **Do not use Workers KV for idempotency.** KV is eventually consistent
> and has no compare-and-set: two isolates can both "acquire" the lock and
> run the same write twice.

Implement `IdempotencyStore` (`get`, `set`, atomic `lock`) for any other
backend.

## Framework recipes

Thin adapters in [`examples/`](./examples):

- [`cloudflare-worker.ts`](./examples/cloudflare-worker.ts) — Worker `fetch`, D1
- [`astro-cloudflare-middleware.ts`](./examples/astro-cloudflare-middleware.ts) — Astro `src/middleware.ts` on `@astrojs/cloudflare`
- [`nextjs-route.ts`](./examples/nextjs-route.ts) — `app/central-api/v1/[...path]/route.ts` on Vercel, Upstash
- [`tanstack-start-route.ts`](./examples/tanstack-start-route.ts) — server route `central-api/v1/$`
- [`sveltekit-hooks.server.ts`](./examples/sveltekit-hooks.server.ts) — `handle` hook

## Invoicing client (product → Central)

```ts
import { CentralClient } from '@central/bridge-web'

const central = new CentralClient({
  baseUrl: env.CENTRAL_URL,
  token: env.CENTRAL_BRIDGE_TOKEN,
  product: env.CENTRAL_BRIDGE_PRODUCT,
})
await central.issueInvoice(
  { taker: { document, name }, amountCents: 1990, description: 'Plano Pro' },
  `invoice:${paymentId}` // idempotency key
)
const pdf = await central.invoicePdf(id) // Uint8Array
```

Errors are `CentralApiError` (`code`, `status`; status 0 for transport errors).

## Short links (contract §11, since 1.5.0)

Links on the company domain, with a destination for each device. Always call
this from the server, never from the app or the page.

```ts
const link = await central.createShortLink(
  {
    target: 'https://seusite.com/app',
    androidTarget: 'https://play.google.com/store/apps/details?id=com.seu.app', // optional
    iosTarget: 'https://apps.apple.com/br/app/seu-app/id123456789', // optional
    address: 'convite-da-ana', // optional: the ending of the link
    productUserRef: user.id, // optional: filters the list
    // domain, description, password, expiresAt
  },
  `convite:${user.id}` // X-Idempotency-Key
)
// link.link, link.id, link.clicks

const { links, total, lastPage } = await central.listShortLinks({ page: 1, productUserRef: user.id })
const { periods } = await central.getShortLink(link.id) // periods.week.clicks, .systems, .countries…
await central.updateShortLink(link.id, { iosTarget: null }) // null clears; omitted stays as it is
await central.deleteShortLink(link.id)
```

An ending already in use → `CentralApiError` with `code: 'address_taken'`. A
product only reaches its own links.

## E-mails (contract §12, since 1.6.0)

The Central sends the e-mail with the product's name. Call it from the server,
in a queue when there is one.

```ts
await central.sendEmail(
  {
    to: user.email,
    subject: 'Seu relatório está pronto',
    html,
    text,
    replyTo: 'ola@seusite.com', // optional
    attachments: [{ filename: 'relatorio.pdf', content: pdf }], // optional: Uint8Array; 3 PDFs, 10 MB
  },
  `relatorio:${order.id}` // X-Idempotency-Key
)
```

It did not leave → `CentralApiError` with `code: 'email_failed'`: try again with
the same key.

## Checkout by the Central (contract §10)

The Central owns checkout and payments: plans, prices and gateway keys live
there (panel → product → **Checkout e planos**). The product holds **no
gateway key**; it only picks a plan slug and reacts to the Central's signed
notifications.

```ts
// 1. Pricing page: plans on sale, already ordered.
const plans = await central.listPlans()
// [{ slug, name, description, interval: 'day'|'week'|'month'|'year'|'lifetime',
//    intervalCount, recurring, amountCents, originalAmountCents, currency, badge,
//    features, sortOrder, group: { slug, name } | null }]

// 2. Checkout: the Central creates the charge (Pix on Woovi, Pix/card on Appmax, card/boleto on Asaas…).
const payment = await central.createPayment(
  {
    plan: 'vitalicio',
    // document optional (some gateways need it); phone + ip optional (since 1.4.0):
    // Appmax shows Pix inline only with both, otherwise it answers a hosted checkoutUrl.
    customer: { name, email, document, phone, ip },
    productUserRef: String(user.id),
    method: 'pix', // or 'card' | 'boleto' | null (gateway default / hosted page)
    tracking: { utm_source },
  },
  `checkout:${user.id}:${attemptId}` // idempotency key: new key per attempt
)
// payment.pix?.copyPaste / payment.pix?.qrCodeImageUrl / payment.checkoutUrl

// 3. Return/polling page: pending payments are re-checked at the gateway.
const current = await central.getPayment(payment.id) // status: pending|paid|expired|refunded|failed
```

Then implement the `paymentEvent` handler — the Central calls
`POST {basePath}/payment-events` (signed, retried until you answer 2xx):

```ts
paymentEvent: async (event) => {
  switch (event.type) {
    case 'payment.paid':
    case 'subscription.renewed': // access to plan.slug until accessUntil (null = forever)
      return setAccess(
        event.payment.productUserRef,
        event.payment.plan.slug,
        event.payment.accessUntil
      )
    case 'payment.refunded': // full refund or chargeback
      return revoke(event.payment.productUserRef, event.payment.id)
    case 'subscription.ended': // the gateway will not charge again; access runs until accessUntil
    case 'payment.expired': // the pending charge expired unpaid
      return
  }
}
```

`payment.accessUntil` is until when the payment (and its renewals) grants
access; `null` means lifetime (or not paid yet). The Central computes it — the
product never does date math. `event.subscription` (`{ status,
currentPeriodEnd }`) comes with every paid plan that has a period (recurring
or one-off prepaid) and is `null` only for lifetime plans and never-paid
charges; `subscription.currentPeriodEnd` equals `payment.accessUntil`.

Handle it **idempotently by `event.id`** and grant at most once per
`payment.id`: the same notification may arrive more than once, and the
product may also see `status: 'paid'` from `getPayment` first. Throwing
makes the Central retry later. Writes need the shared `idempotencyStore`.

### Pix message and payment recovery (`paymentNotice`, since 1.3.0)

The Central can ask the product to message the buyer: the Pix right after
the charge is created (`payment.created`, step 0) and recovery reminders
while it is still unpaid (`payment.reminder`, step 1..n), plus the receipt once paid (`payment.confirmed`). This is used when the product picks the **Bridge** channel; with the **e-mail** channel the Central sends the e-mail itself. Subject and text
come **already rendered** from the templates set in the Central (Produto →
Checkout → "Pix e recuperação de cobrança", placeholders like
`{{first_name}}`, `{{pix_code}}`, `{{payment_url}}`), so each product keeps
its own voice. You only deliver it, through your own channel:

```ts
paymentNotice: async (notice) => {
  await sendEmail({
    to: notice.payment.customer.email,
    subject: notice.message.subject,
    text: notice.message.text,
    // optional: QR image and button from the payment itself
    qrCodeUrl: notice.payment.pix?.qrCodeImageUrl,
    buttonUrl: notice.payment.checkoutUrl,
  })
}
```

The Central only sends while the charge is pending and is the buyer's newest
one; never grant or revoke access here. Idempotent by `notice.id`; throwing
makes the Central retry a few times (messages are useless late).

## Development

```bash
npm run typecheck   # src without Node types (proves Web-only) + tests
npm test            # node --test: vectors, check order, IP, idempotency, stores, client
npm run test:workerd  # optional: needs esbuild + miniflare@4 installed
```

In the Central monorepo the tests sign requests with the Central's own
`signRequest` (`app/services/bridge_signature.ts`), so a passing run proves
the round trip.

MIT
