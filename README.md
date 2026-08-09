# Dreamy Craft Studio

A premium, responsive handmade-products store with:

- Product search and categories
- Product details
- Cart with quantity controls
- Checkout and order ID generation
- WhatsApp click-to-chat order workflow
- Server-side Resend email notification
- Supabase products/orders database
- Supabase Auth owner login
- Admin product management + image upload
- Admin order management/status updates
- Mobile/tablet/desktop responsive UI

## Recommended deployment

GitHub is used for source control. Deploy the Next.js app to Vercel because GitHub Pages cannot run the server-side API routes required for secure orders/email.

Architecture:

GitHub → Vercel → Supabase + Resend

## 1. Install

```bash
npm install
cp .env.example .env.local
npm run dev
```

## 2. Supabase

Create a Supabase project.

Open SQL Editor and run:

`supabase/schema.sql`

Then create an owner account in Supabase Authentication → Users using the same email as `ADMIN_EMAIL`.

## 3. Environment variables

Copy `.env.example` to `.env.local` and fill:

- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- RESEND_API_KEY
- OWNER_EMAIL
- OWNER_WHATSAPP
- ADMIN_EMAIL
- NEXT_PUBLIC_SITE_URL
- RESEND_FROM_EMAIL

Never commit `.env.local`.

For the first Resend test, `onboarding@resend.dev` can be used as the sender according to your Resend account setup. For production, verify your own sending domain and change `RESEND_FROM_EMAIL`.

## 4. Run

```bash
npm run dev
```

Open `http://localhost:3000`.

Owner dashboard:

`http://localhost:3000/admin`

## 5. GitHub

```bash
git init
git add .
git commit -m "Initial Dreamy Craft Studio store"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## 6. Vercel

Import the GitHub repository into Vercel.

Add all variables from `.env.local` in Vercel → Project Settings → Environment Variables.

Deploy.

## Security notes

- Service-role key is server-only.
- Resend API key is server-only.
- Admin access checks the authenticated Supabase user's email against `ADMIN_EMAIL`.
- Orders are created through a server API route.
- WhatsApp uses a safe click-to-chat URL; no secret API key is exposed.
- For a high-volume store, add payment gateway and stronger anti-spam/rate limiting before launch.

## Owner changes

Products can be managed at `/admin` after login. You can add/edit/delete products, upload product images, change stock, and update order statuses.

## Important

The supplied business requirements specify owner WhatsApp `9297857348` and owner email `Jhonmask999@gmail.com`. Update `.env.local` / Vercel environment variables if those details change.
