# WEEKFIT Pro

A professional, responsive sports & fitness web platform foundation built with Next.js, TypeScript and Supabase.

## Included in v0.2 professional preview

- Preserves the previous `legacy-index.html` prototype.
- Premium dark emerald dashboard with a light theme toggle.
- Persian RTL / English LTR language switch.
- Responsive desktop, tablet and mobile layouts.
- Weekly planner with selectable training day, category, duration and start time.
- Workout completion toggles and browser persistence (LocalStorage) across refreshes.
- Dedicated strength and badminton categories in the planner.
- Interactive wellness logging shortcuts for hydration (+250 ml) and calories (+150 kcal), with persistent daily totals.
- Refined interaction states, responsive modal behavior and polished hover feedback.
- Supabase browser client and email magic-link sign-in wiring.
- PostgreSQL schema + Row Level Security policies for profiles, coach-athlete links, workouts, nutrition, water, body metrics, records and messages.
- Additional migration for linked-coach workout authoring and administrator read access.

> Important: Workout, water and calorie preview data currently persist in this browser using LocalStorage. They are not yet synchronized to Supabase. Authentication wiring and database migrations are included, but a real Supabase project must be configured and the live data layer still needs to be connected before production use.

## Requirements

- Node.js 20.9+
- A Supabase project

## Run locally

```bash
npm install
cp .env.example .env.local
# Fill NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
npm run dev
```

Open http://localhost:3000.

Without Supabase environment variables, the dashboard runs in preview mode. Sign-in displays a setup notice.

## Connect Supabase

1. Create a Supabase project.
2. In Project Settings → API, copy the Project URL and anon/public key into `.env.local`.
3. In Supabase SQL Editor, run `supabase/migrations/0001_weekfit_core.sql`, then `supabase/migrations/0002_coach_admin_access.sql`.
4. In Authentication → URL Configuration, set the local and production redirect URLs.
5. For production, enable email delivery and configure a custom SMTP provider.

Never put a Supabase `service_role` key in a browser environment variable.

## Next milestones

1. Persist workout plans and sessions, and migrate legacy LocalStorage data.
2. Build role-aware athlete, coach and admin workspaces with protected routes.
3. Connect workout, nutrition and hydration records to Supabase with realtime sync.
4. Add body metrics and personal-record charts with live database queries.
5. Add coach invitations, messaging and notifications.
6. Add automated tests, accessibility checks and production deployment.

## Legacy data

The original HTML prototype is included as `legacy-index.html`. Its `weekfit-web-workouts` LocalStorage key can be migrated after the user signs in; this migration is intentionally not automatic until the target account is confirmed.
