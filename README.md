# NOIR/90 Premium Menswear Store

Next.js storefront with a Prisma catalog, cookie-based cart and sessions, admin catalog management, order fulfillment, and Razorpay Checkout. The only customer-facing categories are Jackets, Shorts, Track Pants, Hoodies, Oversized T-Shirts, Sweatshirts, and T-Shirts.

## Local setup

Use Node.js 20.9 or newer. Install dependencies, copy `.env.example` to `.env`, then set a private `AUTH_SECRET` of at least 32 characters and a strong `ADMIN_PASSWORD` of at least 16 characters. Generate a local secret with:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

Keep `.env` and generated secrets out of source control. The default local database is SQLite at `prisma/dev.db`.

```powershell
npm install
npm run db:push
npm run db:catalog
npm run db:seed
npm run dev
```

`db:catalog` safely remaps the legacy category names to the seven approved departments, removes obsolete category rows after reassignment, and keeps incomplete samples unpublished. It does not delete users, products, or orders. `db:seed` is safe to rerun and reads `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the environment. Demo reviews are only created outside production.

## Product photos and publication

Create a Vercel Blob store and set the server-only `BLOB_READ_WRITE_TOKEN` locally and in the hosting environment. The admin upload route issues short-lived upload permissions only to admins. Image binaries are stored in Blob; the database stores URLs, per-style image order, primary selection, alt text, and SHA-256 content hashes.

Products group size/SKU/stock variants under a color/design style. Each style owns its own gallery. A listing can be saved as a draft with incomplete photography, but it cannot be published unless every style has 5–9 distinct, loadable JPEG/PNG/WebP/AVIF photos, descriptive alt text, exactly one primary image, and at least one size/SKU. Publishing re-fetches managed images and verifies their byte signatures and content hashes. Editing any style returns the product to draft until the admin validates and publishes it again. Different artwork belongs in a separate product listing; color-only options can share one product.

Legacy seed listings remain drafts; their generic/unassigned photo references are removed by the catalog migration. They are excluded from the homepage, search, collection pages, and product routes until accurate licensed or original product photos are uploaded and validated. There are no published products by default after catalog migration.

## Razorpay setup

1. Add Razorpay **test** Key ID and Key Secret to the server environment as `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`. Only the Key ID is sent to the browser.
2. Set `NEXT_PUBLIC_APP_URL` to the exact storefront origin.
3. Configure a Razorpay webhook at `https://your-domain/api/razorpay/webhook`, subscribe to `payment.captured` and `payment.failed`, and place its signing secret in `RAZORPAY_WEBHOOK_SECRET`.
4. Complete test-mode checkouts and confirm both browser signature verification and webhook delivery before switching to live credentials.

The server calculates prices, coupons, shipping, and inventory from the database. It creates the Razorpay order, verifies the signed payment, checks amount/currency/status against Razorpay, and clears the cart only after confirmation. Webhook signatures are checked against the exact raw body. If a captured payment can no longer be allocated inventory, the order is marked paid and flagged for admin review.

Live payments are **not verified** until valid live credentials, the production webhook, and end-to-end payment tests are in place. Never expose `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `AUTH_SECRET`, or `ADMIN_PASSWORD` as `NEXT_PUBLIC_*` variables.

## Deploy on Railway

This repository currently uses SQLite. Deploy it to a persistent-volume Node host such as Railway; do not use SQLite on Vercel's ephemeral serverless filesystem.

1. Create a Railway project from this repository and attach a persistent volume mounted at `/data`.
2. Set `DATABASE_URL=file:/data/noir90.db`, `AUTH_SECRET` (32+ random characters), `NEXT_PUBLIC_APP_URL` (the final HTTPS domain), `BLOB_READ_WRITE_TOKEN`, Razorpay credentials, `RAZORPAY_WEBHOOK_SECRET`, `ADMIN_EMAIL`, and a unique `ADMIN_PASSWORD` (16+ characters).
3. Deploy. `railway.json` runs `npm run db:push` against the mounted database before starting Next.js. Seed once from the service environment with `npm run db:seed`; do not run it on every deployment.
4. Set the Razorpay webhook to the final domain's `/api/razorpay/webhook` endpoint. Verify checkout, webhook delivery, admin access, and inventory updates in test mode before enabling live credentials.
5. Back up the persistent volume and restrict Railway project access. Keep one app instance for SQLite; move to managed PostgreSQL before horizontal scaling.

For Vercel, first migrate Prisma to PostgreSQL (for example Neon or another managed provider), use a pooled runtime URL plus a direct migration URL, and replace `db push` in production with versioned Prisma migrations. The current SQLite schema and Railway start configuration are not Vercel-ready.

## Security and operations

- Session cookies are HTTP-only, same-site, and secure in production; production refuses weak or missing `AUTH_SECRET` values.
- Admin mutations check the current database role inside every server action. Checkout payloads and cart quantities are validated server-side.
- Production responses include frame, content-type, referrer, permissions, and HSTS headers. Configure trusted-proxy rate limiting for login and checkout at the hosting/WAF layer before public launch.
- Admin actions manage product details, seven-category assignment, published/draft state, per-color/design galleries, image ordering/primary selection, per-size SKUs/stock, and fulfillment states for paid orders. Refund initiation is not implemented; refunds must be performed through Razorpay and reconciled by an authorized operator.
- Verify backups and restore procedures before storing real customer orders. Review privacy, tax, shipping, returns, and support requirements before launch.

## Checks

```powershell
npm test
npm run lint
npm run build
```
