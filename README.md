# LifePilot AI — MVP prototype

A responsive, browser-based productivity workspace prototype. No build tools or dependencies are required.

## Run locally
Open `index.html` in a modern browser. For local development, you can also run a static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Included in this prototype
- Responsive landing/workspace shell and navigation
- Study plan drafting and local saving
- Career roadmap drafting
- CV text drafting and print-to-PDF workflow
- Task manager with completion tracking
- Expense tracker in BDT
- Local browser storage

## Important limitations
This is a front-end MVP prototype, not a production SaaS launch. Study and career plans are template-generated locally; no live AI API is connected. Data is stored in the current browser only and is not synced across devices. There is no real authentication, cloud database, payment processing, subscription enforcement, analytics, or admin backend. The language switch is a placeholder, not a full translation.

## Before public launch
1. Register a domain in the owner's name and configure DNS/HTTPS.
2. Add a secure backend (e.g. Supabase) and real authentication with email verification.
3. Move all AI API calls to server-side functions; never expose API keys in browser code.
4. Add rate limits, abuse prevention, usage quotas, error logging, backups and monitoring.
5. Write and publish Privacy Policy, Terms, refund/cancellation rules, and contact/support details.
6. Add data export and account deletion flows; minimize collection of personal data.
7. Integrate a payment provider that explicitly supports the owner's country, business type and payout bank. Verify eligibility and fees before accepting money.
8. Test accessibility, security, performance and mobile browsers before public launch.
9. For Android/iOS, build a proper app shell (e.g. Capacitor or Flutter), test on physical devices, and meet current store review requirements.

## Ownership
The project files are provided for the user to customize and deploy. Domain, hosting, payment, AI provider and app-store accounts must be created and controlled by the user. No accounts or external services have been registered by this project.
