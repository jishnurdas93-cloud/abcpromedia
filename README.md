# ABSOLUT BRAND CIRCLE — Inventory Management System

A responsive React + Supabase web application starter for shared, cloud-hosted inventory management.

## Included
- Email/password staff authentication
- Roles: `admin`, `store_staff`, `viewer` (new accounts default to `pending` until assigned)
- Product master and stock balances
- Opening stock, purchase invoice stock entry, inward, outward
- Outward for service and inward from service
- Outward to outside party for job work and return from outside party
- Damaged/write-off
- Product-wise stock ledger, low-stock dashboard and transaction audit events
- Server-side stock posting with insufficient-stock and over-return validation

## Required cloud setup (not deployed yet)
This repository cannot be connected to a live cloud database or published under your domain until an owner creates/provides the cloud project and hosting account.

1. Create a Supabase project at https://supabase.com.
2. In Supabase → SQL Editor, run `supabase/migrations/001_inventory.sql`.
3. In Supabase → Project Settings → API, copy the Project URL and `anon` / publishable key.
4. Copy `.env.example` to `.env` and set:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. In Supabase → Authentication → URL Configuration, set the production Site URL and allowed redirect URLs for your deployed domain.
6. Create your first user using the app's sign-up screen. Then run the bootstrap SQL at the bottom of the migration, replacing the email with the admin email. New accounts are `pending` until an admin assigns a role.
7. Deploy the project folder to Vercel or Netlify. Set the same two environment variables in the hosting dashboard and build command `npm run build`, output directory `dist`.
8. Create staff accounts from the sign-up screen and have the administrator assign roles in `profiles` (admin / store_staff / viewer).

## Local development
```bash
npm install
cp .env.example .env
# Fill in the Supabase URL and anon key
npm run dev
```

## Security notes
- Never put a Supabase `service_role` secret in this browser application.
- Use the anon/publishable key only; database row-level security is enabled in the migration.
- Staff post stock movements through the database function, which validates available stock and service/job-work return quantities.
- This is a first deployable version, not a completed audited ERP. Test the workflows with sample data before using it for business-critical records. Configure Supabase backups and review its retention/backup plan for your subscription.

## Important functional scope
Purchase invoices are entered as one stock line per saved transaction using the invoice number as the reference. Multi-line invoice entry, invoice PDF/print layouts, staff invitation UI, full admin edit screens and richer reports are planned enhancements.
