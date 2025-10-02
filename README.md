# TailorMyResume – Next.js + Clerk + Stripe + Prisma

A production-ready scaffold for your TailorMyResume app with auth, subscriptions, Stripe Checkout/Portal, Prisma (Postgres), Tailwind, and a stubbed `/api/tailor` endpoint gated by active membership.

## Quickstart

1) **Clone & install**
```bash
npm i
```

2) **Create a Postgres DB** (Neon/Supabase) and set `DATABASE_URL` in `.env.local`

3) **Clerk** – create an app and set:
```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
```

4) **Stripe**
- Create products/prices for Starter/Pro/Career and set their price IDs:
```
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_PRICE_STARTER=price_...
NEXT_PUBLIC_PRICE_PRO=price_...
NEXT_PUBLIC_PRICE_CAREER=price_...
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

5) **Prisma**
```bash
npm run prisma:push
```

6) **Run the app**
```bash
npm run dev
```

7) **Stripe webhook (dev)**
```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
# Copy the signing secret into STRIPE_WEBHOOK_SECRET
```

## How it works

- **Auth**: Clerk (`/sign-in`) + `<UserButton/>` in header.
- **Checkout**: Pricing modal calls `/api/stripe/checkout` with a priceId.
- **Portal**: `/account` lets users manage billing via Stripe customer portal.
- **Webhooks**: `/api/stripe/webhook` keeps your `Subscription` table in sync.
- **Gating**: `/api/tailor` requires active membership (active/trialing, not expired).
- **Tailor endpoint**: returns stubbed resume + cover letter; swap in your LLM.

## Deploy

- Deploy on Vercel.
- Add env vars in Vercel project settings.
- In Stripe, add a production webhook endpoint to `https://YOUR_DOMAIN/api/stripe/webhook`.
- Point your domain and you're live.
