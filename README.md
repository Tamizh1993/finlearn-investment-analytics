# CashFlow 360

A responsive, installable static web app for personal finance and investment analytics.

## Included
- Portfolio holdings with manual price/NAV entry
- XIRR from dated investment/redemption cash flows
- CAGR calculator
- Portfolio history snapshots and charts
- Asset allocation visualisation
- NIFTY 50 / benchmark return comparison using entered index levels
- Mutual fund NAV lookup by AMFI scheme code via mfapi.in (third-party endpoint)
- Best-effort listed quote refresh via Yahoo Finance public chart endpoint
- Editable capital-gains estimate assumptions
- CSV import/export and JSON backup/restore
- Optional Supabase email authentication + cloud sync
- PWA manifest and service worker for install/offline shell

## Run locally
Open `index.html` in a modern browser. For PWA service-worker functionality, use a local web server or host the folder.

## Cross-device sync setup
1. Create a Supabase project.
2. Run `supabase-schema.sql` in Supabase SQL Editor.
3. In the app's Cloud & backup tab, enter the Project URL and anon/publishable key.
4. Create an account and sign in.
5. Deploy this folder to a static host. Open the same URL on each device and sign in.

Only use the Supabase anon/publishable key in the browser. Never expose a service-role key or broker/API secrets.
Cloud sync is opt-in. Local data is stored in browser localStorage until cloud is configured and a user signs in.
The first successful sign-in pulls any existing cloud record; subsequent app data changes upsert the user's record.

## Deploy to GitHub Pages
A GitHub Actions workflow is included at `.github/workflows/pages.yml`. It deploys the site whenever you push to `main`.

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and check the **Deploy CashFlow 360 to GitHub Pages** workflow. If needed, choose **Run workflow** on the `main` branch.
4. After the run succeeds, open the URL shown in the deployment job. For this repository it will normally be `https://tamizh1993.github.io/finlearn-investment-analytics/`.
5. Open the same HTTPS URL on your phone, tablet and computer. Install it from the browser menu where supported.

The first Pages activation must be completed by a repository administrator in Settings. The deployment workflow cannot enable Pages through the connected GitHub integration permissions.

Netlify / Cloudflare Pages can also host this static folder.

## Important limitations
- Market data endpoints are best-effort and may be delayed, throttled or blocked by browser CORS policies.
- Yahoo Finance public endpoints are not a licensed production data feed.
- NAV lookup uses a third-party API; verify against AMFI / fund-house sources.
- Benchmark comparison is a simple price-index return entered by the user; it does not include dividends / TRI unless the user enters TRI values.
- Tax estimator uses user-editable assumptions. It is not legal or tax advice and does not do FIFO lot matching, grandfathering or ITR preparation.
- XIRR requires accurate dated cash flows. Add the current market value as the terminal positive cash flow; the app does this automatically for the current portfolio value.
- The PIN feature from V3 is replaced by account-based cloud authentication for cross-device access. Use strong passwords and secure your email account.
