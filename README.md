# MIMO — Meet beyond identity

A React + Vite + Supabase starter for the MIMO anonymous-profile messaging app.

## What's implemented
- Email/password sign-up and sign-in (Supabase Auth)
- Anonymous-facing profiles with nickname and chibi-style emoji avatar selection
- Explore/search public nicknames
- One-to-one conversations and live message updates (Supabase Realtime)
- Report and block actions
- Row Level Security policies in `supabase/schema.sql`
- Responsive Arabic/English UI

## Required setup
1. Create a Supabase project at https://supabase.com/.
2. In **SQL Editor**, run `supabase/schema.sql`, then `supabase/002_hardening.sql`. In Authentication → URL Configuration, add your app URL. Try the UI without Supabase using `npm run demo`.
3. In **Project Settings → API**, copy the Project URL and anon/public key.
4. Copy `.env.example` to `.env` and fill in:
   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```
5. Realtime is enabled by `002_hardening.sql`.
6. Install Node.js 20+ then run:
   ```bash
   npm install
   npm run dev
   ```
7. For a production build: `npm run build`.

## Important safety and launch notes
- The app shows nicknames, not email addresses. Do not collect real names, school names, phone numbers, addresses, or profile photos.
- Keep email verification enabled. Add CAPTCHA, rate limits, abuse monitoring, moderation review, and an account/report handling process before public launch.
- Reports are stored for review; this starter does not include a moderator dashboard or automated moderation.
- Blocking prevents new conversations and blocks message inserts from the blocked party under the supplied policy; review and test all policies before public release.
- This is a working integration scaffold, not a deployed public service. It needs your Supabase project configuration and deployment hosting.
