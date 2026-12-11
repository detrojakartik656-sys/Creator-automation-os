# Autopilot Cloud

Multi-user version: creators sign up, connect their own Instagram (Business Login), bring their own AI key, schedule posts, and approve or auto-send AI replies. Official Instagram API only. Node 22.13+, no npm packages, SQLite database.

## What is inside
- Accounts: email + password (scrypt), signed 7-day sessions, login rate limit, optional invite code.
- Per-user data: posts, reply drafts, "needs you" list, settings, brand voice, daily reply cap, pause switch.
- Instagram tokens and AI keys are encrypted (AES-256-GCM) with `ENCRYPTION_KEY`. Tokens refresh automatically.
- Webhooks are routed to the right creator by Instagram account ID, and signature-checked.
- Reply modes per creator: off, drafts only (approve in the dashboard), automatic (15-60 s delay).
- AI content tools (Create tab): content plan, post ideas, captions, hooks, repurposing, video scripts. They run on the creator's own key (60 per day) and feed straight into the post form.
- Account deletion, plus Meta's data-deletion callback at `/meta/data-deletion`.

## Setup
1. Server: any VPS with Node 22.13+, a domain and HTTPS (see the Caddy example in the earlier guide). Put it behind HTTPS and set `TRUST_PROXY=true`.
2. Meta app: developers.facebook.com > your app > Instagram > "API setup with Instagram login".
   - Business login settings: add OAuth redirect URI `https://YOUR-DOMAIN/auth/instagram/callback`.
   - Copy the **Instagram app ID** and **Instagram app secret** into `APP_ID` and `APP_SECRET`.
   - Webhooks: callback URL `https://YOUR-DOMAIN/webhook`, verify token = `WEBHOOK_VERIFY_TOKEN`, subscribe to `comments` and `messages`. If signature checks fail, also set `META_APP_SECRET` to the main Meta app secret.
   - Add deauthorize and data-deletion callback URLs: `https://YOUR-DOMAIN/meta/data-deletion`.
   - Privacy policy URL: `https://YOUR-DOMAIN/privacy` (edit `public/privacy.html`).
3. `cp .env.example .env`, fill it in (generate the secrets as shown), then `npm start`. Run it with pm2 so it restarts.
4. Open your domain, sign up (with `INVITE_CODE` if set), connect Instagram.

## Testing with a few creators before Meta approval
While the app is in development mode, only accounts you add under App roles (as testers, who accept the invite in Instagram) can connect. Keep `INVITE_CODE` set so strangers cannot sign up.

## Going public
Serving creators you don't manage needs Meta **Advanced Access** (app review, and usually business verification). Prepare: a working privacy policy and terms, a data-deletion process (included), and screen recordings showing each permission in use. Requirements change, so check Meta's current App Review docs.

## Back up
Copy the `data/` folder (app.db and media) regularly, and keep `ENCRYPTION_KEY` somewhere safe and separate. If you lose the key, every saved token and AI key is unreadable and creators must reconnect.

## Known limits
- Uploaded media is kept on the server disk (1 GB per creator). For many users, move media to object storage.
- One server process, SQLite. Fine for hundreds of creators; beyond that, move to Postgres.
- Billing is not included yet. Until it is, keep sign-ups invite-only.
- Not yet load-tested or security-audited. Get a review before charging customers.
