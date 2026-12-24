# Navan Dragons Website: Committee & Technical Handover Guide

This document is the master operational and technical handover guide for **navandragons.ie**. It explains how the website, database, email routing, sign-in system, and analytics work, and lists every account and step required when handing the site over to a new committee or web officer.

---

## 1. Architecture & Running Costs (€0/year Hosting)

The club site replaced the legacy paid WordPress + SportsPress + Titan Mail setup with a lightweight, modern stack running entirely on free tiers:

| Component | Service | Resource Name / Details | Cost |
| :--- | :--- | :--- | :--- |
| **Domain Registration (`.ie`)** | Blacknight | `navandragons.ie` (DNS delegated to Cloudflare nameservers `alan.ns.cloudflare.com`, `carla.ns.cloudflare.com`) | Annual `.ie` renewal only |
| **DNS & CDN / SSL** | Cloudflare (Navan Dragons account) | Zone `navandragons.ie` (`fb599b0b4650086d7d2c0fae7632e961`) | Free |
| **Web App & API** | Cloudflare Workers | Worker `navan-dragons-site` (Astro 5 + React 19 + Tailwind v4), bound to `navandragons.ie` and `www.navandragons.ie` | Free tier |
| **Database** | Cloudflare D1 (SQLite) | `navan-dragons-db` (`1f710975-0998-4816-8ebd-17e0faf2c52b`), migrations in `migrations/` (`0001` to `0015`) | Free tier |
| **Media & Logos** | Cloudflare R2 | Bucket `navan-dragons-media` (team logos, player photos, match photos) | Free tier |
| **Inbound Club Email** | Cloudflare Email Routing | Forwards `@navandragons.ie` addresses (`info@`, `sean@`, `safeguarding@`, catch-all) to committee Gmail accounts | Free |
| **Outbound App Emails** | Resend (Ireland `eu-west-1`) | Verified subdomain `auth.navandragons.ie` (`noreply@auth.navandragons.ie`) for Magic Link logins, sign-up alerts, approvals, and security alerts | Free tier (3,000 emails/mo) |
| **Web Analytics** | Cloudflare Web Analytics | Cookie-free Real User Monitoring beacon in `BaseLayout.astro` (no GDPR cookie banner needed) | Free |
| **Source Code** | GitHub | Club site: `github.com/lickylips/navan-dragons-site` / Open-source template: `github.com/lickylips/softball-club-platform` | Free |

---

## 2. Accounts That Must Be Handed Over

When a committee member or web officer steps down, ensure the incoming officer is added to (and confirms access to) every account below **before** removing the outgoing officer.

### 1. Blacknight (`.ie` Domain Registrar)
- **What it controls:** Ownership and annual renewal of `navandragons.ie`.
- **Important:** Do **not** transfer `.ie` to Cloudflare Registrar (Cloudflare does not support `.ie` registration). Keep registration at Blacknight and leave nameservers pointed to Cloudflare (`alan.ns.cloudflare.com` and `carla.ns.cloudflare.com`).
- **Handover action:** Transfer billing/login contact details to the incoming Treasurer / Web Officer so the domain never expires.

### 2. Cloudflare (Navan Dragons Club Account)
- **Account ID:** `d3d7eb6c521162e73e62fd0f999e1eaa`
- **What it controls:** DNS records, Worker deployment (`navan-dragons-site`), D1 database (`navan-dragons-db`), R2 media bucket (`navan-dragons-media`), Email Routing forwarding rules, Worker secrets, and Web Analytics.
- **Handover action:** Go to **Manage Account -> Members -> Invite** and invite the incoming Web Officer as **Super Administrator**. Once they confirm access, revoke the outgoing officer's access.

### 3. GitHub Repositories
- **Club repo:** `https://github.com/lickylips/navan-dragons-site`
- **Open-source platform template:** `https://github.com/lickylips/softball-club-platform`
- **What it controls:** Full source code, D1 schema migrations, `club.config.json`, and role guides (`docs/`).
- **Handover action:** Add the incoming Web Officer as a collaborator with Admin access (or transfer `navan-dragons-site` to a Navan Dragons GitHub organization).

### 4. Resend (Outbound Transactional Email)
- **What it controls:** Sends branded Navan Dragons HTML emails from `noreply@auth.navandragons.ie` for:
  - One-click Email Magic Link sign-ins
  - Admin notifications when a new player submits `/signup`
  - Player welcome emails when an admin approves a sign-up
  - Security alerts if `/login` experiences unusual probing/rate limiting
- **Why Resend instead of Cloudflare Email Sending?** Cloudflare's Workers Free plan restricts native Email Sending to verified destination addresses only (`recipient_mode: "verified_only"`). Resend's Free plan sends to any player email address (Gmail, iCloud, Outlook, university addresses, etc.) up to 3,000 emails/month at €0/year.
- **Handover action:** Invite the incoming Web Officer to the Resend team (or create a fresh Resend account, verify `auth.navandragons.ie` in `eu-west-1`, and update `RESEND_API_KEY` via Wrangler).

### 5. Google Cloud Console (Google Sign-In OAuth)
- **What it controls:** The `Continue with Google` button on `/login`.
- **Authorized JavaScript origins:** `https://navandragons.ie` (and `https://navan-dragons-site.navan-dragons.workers.dev`)
- **Authorized redirect URIs:** `https://navandragons.ie/api/auth/google/callback` (and `https://navan-dragons-site.navan-dragons.workers.dev/api/auth/google/callback`)
- **Handover action:** Grant the incoming Web Officer Editor/Owner role on the Google Cloud project (or create a new OAuth 2.0 Web Client and update `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in Wrangler secrets).

### 6. GitHub OAuth App (Optional Secondary Sign-In)
- **What it controls:** The `Continue with GitHub` button on `/login`.
- **Callback URL:** `https://navandragons.ie/api/auth/github/callback`
- **Handover action:** Transfer or recreate under the incoming Web Officer's account if still desired.

### 7. Club Gmail Mailbox (`navandragonssoftball@gmail.com`)
- **What it controls:** Receives forwarded club inquiries from `info@navandragons.ie` (and catch-all mail once verified).
- **Handover action:** Share/rotate credentials with the incoming Secretary / Chairperson.

---

## 3. Secrets & Configuration Reference

Never commit API keys or OAuth secrets to GitHub. They are stored as encrypted Cloudflare Worker secrets and can be listed with `npx wrangler secret list` or updated with `npx wrangler secret put <NAME>`:

| Secret / Variable | Location | Purpose |
| :--- | :--- | :--- |
| `APP_URL` | `wrangler.jsonc` (`vars`) | Public canonical URL (`https://navandragons.ie`) used for OAuth callbacks and email links |
| `GOOGLE_CLIENT_ID` | Wrangler secret | Google OAuth 2.0 Client ID |
| `GOOGLE_CLIENT_SECRET` | Wrangler secret | Google OAuth 2.0 Client Secret |
| `GITHUB_CLIENT_ID` | Wrangler secret | GitHub OAuth Client ID |
| `GITHUB_CLIENT_SECRET` | Wrangler secret | GitHub OAuth Client Secret |
| `RESEND_API_KEY` | Wrangler secret | Resend sending-only API key (`re_...`) for `auth.navandragons.ie` |
| `MAGIC_LINK_FROM_EMAIL` | Wrangler secret | Sender address (`noreply@auth.navandragons.ie`) |
| `RSVP_JOIN_CODE` | Optional Wrangler secret | Only used if `club.config.json` sets `rsvp.requireJoinCode: true` |

Key club settings in `club.config.json`:
- `club.contactEmail`: Destination for admin sign-up alerts and security alerts (currently `sean@navandragons.ie`).
- `club.cloudflareWebAnalyticsToken`: Token for the Cloudflare Web Analytics beacon.
- `adminAllowlistEmails`: Bootstrap Super Admin emails that can never be locked out of `/admin`. **Always update this list during committee handover.**

---

## 4. How the Site Works (Features, Roles & Privacy)

### User Roles & Access Levels
Roles are managed directly in `/admin` -> **Roster & Access** on each player's record (no separate user table needed for club players; external non-playing admins can also be added in `admin_users` or `club.config.json`):

| Role | Access |
| :--- | :--- |
| **Public (Not signed in)** | Home, Fixtures & Reports, Teams, Stats, Players (public fields only), About, What is Softball, Join Us, Player Sign-Up (`/signup`). Cannot access `/rsvp`, `/profile`, `/scorekeeper`, `/captain`, or `/admin`. |
| **Player** (`is_player_access = 1`) | Everything public + **Player RSVP** (`/rsvp`, locked to their own profile), **My Profile** (`/profile`, including YouTube Walk-Up Song + start time), **Live Scorekeeper** (`/scorekeeper`), and **Help** (`/help`). |
| **Co-Captain / Assistant Captain** (`is_co_captain = 1`) | Everything Player has + full **Captain Hub** (`/captain`: Lineup Builder, Softball Leinster rules engine, **Lineup Walk-Up Soundboard**, Training Check-In, Box Scores, and private **Contacts & NOK** tab). |
| **Captain** (`is_captain = 1`) | Same as Co-Captain (full Captain Hub + private Contacts & NOK). |
| **Committee** (`committee_position` set) | Everything Captain has + **Admin Dashboard** (`/admin` for fixtures, teams, venues, box scores, reports, and non-sensitive player profile fields). Cannot change player emails or site access flags. |
| **Admin** (`is_admin = 1` or in `adminAllowlistEmails`) | Full access including **Sign-Ups approval queue**, player email/access flags, and role management. |

### Sign-In, 90-Day Sessions & Player Sign-Up Flow
1. Players visit `/login` (or get redirected there from `/rsvp` or `/profile`).
2. They can sign in with **Email Sign-In Link** (15-minute single-use link via Resend), **Google**, or **GitHub**. Once signed in, sessions last **90 days** (`sessions` table in D1, `HttpOnly` `Secure` cookie `scp_session`).
3. If an email is not yet on the roster, `/login` shows an instant prompt with a pre-filled link to `/signup?email=...` (no email is sent to unknown addresses).
4. Submitting `/signup` saves a `pending` row in `player_signups` and emails `club.contactEmail`.
5. An **Admin** opens `/admin` -> **Sign-Ups** and either:
   - **Creates a new player** and assigns them to a squad (defaults to **Navan Dragons Training** for new beginners, or **Navan Dragons Green** / **Navan Dragons Gold**), OR
   - **Links to an existing roster player** (so existing members keep all their historical stats without creating duplicates).
6. Approving automatically sends the player a branded welcome email with their assigned squad, a sign-in link, and a prompt to add their emergency contact info at `/profile`.

### Privacy & Data Protection
- **Public pages** (`/players`, `/teams`, `/stats`, `/fixtures`) ONLY display `display_name` (plus optional jersey number, bio, and stats unless hidden by the player's own `hide_stats` / `hide_games` / `hide_bio` toggles).
- **Private fields** (`first_name`, `last_name`, `email`, `phone`, `nok_name`, `nok_relationship`, `nok_phone`, `medical_notes`) are **never** rendered on public pages. They are only visible to the player themselves on `/profile`, and to captains, co-captains, and admins inside the authenticated **Captain Hub -> Contacts & NOK** tab.
- **Abuse protection:** `/api/auth/magic-link` enforces per-IP (12/15m) and per-email (5/15m) rate limits logged with hashed IP fingerprints in `auth_events` (auto-pruned after 30 days), and sends at most 1 branded security alert email per hour to `club.contactEmail` if probing spikes.

---

## 5. Annual AGM & Committee Handover Checklist

Run through this checklist right after each AGM:

- [ ] **1. External Accounts:** Add incoming Web Officer / Secretary / Treasurer to **Cloudflare**, **GitHub**, **Resend**, **Blacknight**, **Google Cloud**, and **club Gmail**.
- [ ] **2. Email Routing Rules:** In Cloudflare (**Email -> Email Routing**), verify the incoming officers' Gmail addresses and update forwarding rules:
  - `info@navandragons.ie` -> club mailbox (`navandragonssoftball@gmail.com`)
  - `safeguarding@navandragons.ie` -> incoming Children's Officer
  - Personal/role aliases (e.g. `chair@`, `treasurer@`, `secretary@`) -> incoming officers
  - Catch-all -> club mailbox (or drop)
- [ ] **3. Bootstrap Admin Config:** Update `adminAllowlistEmails` and `contactEmail` in `club.config.json`, commit, and run `npm run build && npx wrangler deploy`.
- [ ] **4. In-App Roles:** In `/admin` -> **Roster & Access**, update `Admin`, `Captain`, `Co-Captain`, and `Committee Position` flags for the new year. *(Saving a player's access flags automatically invalidates their old sessions so revocations take effect immediately.)*
- [ ] **5. New Season Setup:** Create the new season year in `/admin` and assign players to **Navan Dragons Gold**, **Navan Dragons Green**, and **Navan Dragons Training**.
- [ ] **6. Remove Departing Access:** Once incoming officers confirm they can log in to Cloudflare, GitHub, Resend, and `/admin`, remove outgoing officers from external accounts and downgrade their in-app roles to `Player`.

---

## 6. Developer & Operations Runbook

### Local Development & Deployment
```bash
# Install dependencies
npm install

# Run locally with local D1
npm run dev

# Build and deploy to production (https://navandragons.ie)
npm run build && npx wrangler deploy
```

### Database Migrations & Backups (Cloudflare D1)
```bash
# Apply any new SQL migrations in migrations/ to production D1
npx wrangler d1 migrations apply navan-dragons-db --remote

# Export a full SQL backup of the production database (recommended before/after each season)
npx wrangler d1 export navan-dragons-db --remote --output=navan-dragons-backup-$(date +%F).sql
```

### Quick Troubleshooting
- **Magic Link email not arriving:** Check the **Resend Dashboard -> Emails** log for delivery status/bounces, and confirm `RESEND_API_KEY` and `MAGIC_LINK_FROM_EMAIL` are set (`npx wrangler secret list`).
- **Player gets "not approved" on Google Sign-In:** Check `/admin` -> **Roster & Access** to confirm their exact Google email is saved on their active player record with `Player` access checked.
- **Duplicate player created during sign-up:** Merge their RSVPs and `team_rosters` onto their original player ID via D1 (so historical stats stay intact) and delete the duplicate row.
- **Unusual login traffic / Security Alert email:** Check `auth_events` in D1 and, if needed, turn on **Bot Fight Mode** or **Cloudflare Turnstile** in the Cloudflare dashboard.

---

## 7. Role-Specific Guides
- [Player Guide](./PLAYER_GUIDE.md)
- [Captain Guide](./CAPTAIN_GUIDE.md)
- [Scorekeeper Guide](./SCOREKEEPER_GUIDE.md)
- [Admin Guide](./ADMIN_GUIDE.md)
- [Fork for Your Club](./FORK_FOR_YOUR_CLUB.md)
