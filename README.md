# Jai Maa Enterprises Customer App

Customer ordering portal for Jai Maa Enterprises, using the existing Supabase project.

## Supabase setup
1. Confirm email/password authentication is enabled.
2. In Supabase SQL Editor, run the Office repository migration `supabase-customer-commerce-migration.sql`.
3. Then run `supabase-customer-commerce-safety.sql`.
4. The existing `supabase-customers-stock-migration.sql` should already be applied (customer and stock tables/trigger).
5. Deploy this repository with GitHub Pages. The app reads the public publishable key from `config.js`; never add a service-role key.

## Customer workflow
- Customer creates an account; account remains pending until Office approval.
- Approved customers see products marked visible in Office and current stock. Zero stock is shown as out of stock.
- COD, QR and Pay Later requests are submitted to Office.
- QR payment marked by customer still needs Office verification; Pay Later needs Office approval.
- Office confirmation is required before the order is confirmed and stock is deducted.
- Driver contact appears only after Office dispatches and assigns a driver.

## Office
Open `operations.html` from the Office app to manage stock/catalogue visibility, driver list, payment settings, customer approvals, payment verification and driver dispatch.

Customer support and delivery enquiry: 7268078896 (call and WhatsApp).
