# Kothovia — Your World, Your Voice

A mobile-first global social network starter project. This repository includes a responsive React + TypeScript interface, a Supabase client configuration point, and an initial PostgreSQL schema with Row Level Security (RLS) policies.

## Current status

**Included now**
- Responsive web interface with desktop sidebar and mobile navigation
- English and Bengali UI language toggle, with RTL direction hook for Arabic
- Preview feed, post composer, like interaction, search, follow interaction
- Story, Explore, location visibility selector, profile and community previews
- Supabase client setup via environment variables
- Initial database schema for profiles, posts, follows, likes, comments, conversations, messages, communities, blocks, reports and notifications
- Initial RLS policies and indexes

**Not yet production-connected**
- Real sign-up/login and email verification
- Persistent post publishing and media uploads
- Live chat, push notifications, video calling and live streaming
- Actual machine translation and full translation catalogue
- Maps, geocoding, live local trends and weather
- Content moderation queue, abuse detection, age/safety controls, backups and monitoring
- Native iOS/Android packaging and store submission

The current UI runs in demo mode until Supabase is configured. Some interface controls intentionally show a preview notice rather than pretending a backend feature is live.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite.

## Connect Supabase

1. Create a Supabase project.
2. Open the SQL Editor and run `supabase/schema.sql`.
3. Copy the Project URL and publishable/anon key into `.env`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

4. Restart the dev server.

Never put a Supabase `service_role` key or any private API secret in a `VITE_` variable or browser code. Keep privileged keys in a trusted server/edge function only.

## Recommended implementation order

1. Authentication, email verification, profile creation and account recovery.
2. Database-backed posts, comments, likes, follows and private account settings.
3. Storage buckets with strict ownership policies for avatars and post media.
4. Chat using membership-checked realtime subscriptions and abuse controls.
5. Translation service through a server/edge function with quotas and user consent.
6. Location features using coarse location by default; never expose exact coordinates in public feed data.
7. Stories, short video, voice clips, group spaces and notifications.
8. Live streaming and video calls using a specialist realtime media provider; add reporting, moderation and safety controls before public release.
9. Security review, load tests, privacy policy, terms, community rules, incident response, backups and store review.

## Important security note

This is a development starter, not a certified production system. RLS is a foundation and must be reviewed and tested before real user data is collected. In particular, add stronger membership/invitation flows, block-aware read restrictions, private/circle post authorization, moderation-only access to reports, rate limits, CAPTCHA/bot protection, storage bucket policies, deletion/export workflows, and an automated expiry job for vanishing content. Location display must be computed according to the owner's visibility setting.
