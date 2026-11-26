# Abba Grace E-book Store

## One-time setup (about 20 minutes)

### 1. Supabase
1. Create a free project at supabase.com.
2. Open SQL Editor, paste the whole file supabase/migrations/0001_initial.sql and press Run.
3. Authentication > Sign In / Providers > Email: turn OFF "Allow new users to sign up".
4. Authentication > Users > Add user: enter YOUR email and a strong password you choose. Tick auto-confirm.
5. Back in SQL Editor run this once, with your own email:
   update public.profiles set role = 'admin' where email = 'YOUR_EMAIL_HERE';
6. Project Settings > API: copy the Project URL and the anon public key.

### 2. Netlify
1. Push this folder to GitHub, then in Netlify choose Add new site > Import from Git.
2. Site configuration > Environment variables: add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY (values from step 6).
3. Deploy. Visit /admin/login, sign in, and add your book with its cover and PDF.

Never put the service_role key in VITE_ variables or in code. It is not needed yet.

## 3. PayFast payments

### Run the new database migration
Supabase > SQL Editor: paste `supabase/migrations/0002_orders.sql` and Run.

### Netlify environment variables (Site configuration > Environment variables)
| Name | Value |
|---|---|
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase > Project Settings > API > **service_role** key. Server only, never a `VITE_` name. |
| `SITE_URL` | Your live address, e.g. `https://abbagrace.netlify.app` (no trailing slash) |
| `PAYFAST_MODE` | `sandbox` while testing, `live` when real |
| `PAYFAST_MERCHANT_ID`, `PAYFAST_MERCHANT_KEY` | Leave empty in sandbox to use PayFast's public test merchant. Required in live (PayFast > Settings > Integration). |
| `PAYFAST_PASSPHRASE` | Only if you set one in PayFast. Must match exactly. |

Redeploy after changing variables.

### Test in sandbox first
1. Deploy to Netlify (PayFast cannot reach `localhost`, so test on the deployed site).
2. Add a book in /admin with a PDF and a price of R5.00 or more.
3. Open the book, Buy Now, enter an email, pay with the sandbox buyer account from sandbox.payfast.co.za.
4. You land on /order/..., the page confirms payment within seconds and shows Download PDF.
5. If it stays on "Confirming", check Netlify > Logs > Functions > payfast-itn for the reason.

### Go live
Set `PAYFAST_MODE=live` plus your real merchant ID, key and passphrase (if used), then redeploy and make one small real purchase yourself.

### How it works
- `create-checkout` reads the price from the database, creates a pending order and returns the signed PayFast form.
- `payfast-itn` is PayFast's server notification. It checks signature, merchant, sender IP, amount and asks PayFast to confirm, then marks the order paid. Only this marks an order paid.
- `order-status` and `download` serve the buyer's /order/<secret> page; PDFs come from the private bucket via a 2-minute signed link, max 5 downloads per order.

## Contact details and legal pages
Edit `src/data/site.ts` to change the phone, email, address or founder name everywhere. Terms, Privacy and Refund pages are in `src/pages/Legal.tsx` (routes /terms, /privacy, /refunds). Have them checked by a lawyer.

## Status
Done: storefront, admin, uploads, PayFast checkout, order records, paid-only downloads.
Not built yet: emailing the download link (buyers get PayFast's receipt, and must bookmark the order page), discounts, admin orders page, refunds.
Not run against a real Netlify/PayFast account yet. Do the sandbox test above before going live.
