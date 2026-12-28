# CampLog

[日本語](README.ja.md) · [License](LICENSE)

![An illustrated fictional camp entry with weather, a tent, a lantern and a reminder to pack longer stakes](docs/camp.svg)

Which gear came along, and what would you change next time? Link gear to a trip, then leave a note for your next outing.

CampLog is a Next.js MVP for recording camp trips, attached media, and reusable gear loadouts. The app is designed to run in two modes:

- `demo` mode when Supabase environment variables are missing
- `supabase` mode when Auth, Postgres, and Storage credentials are configured

## Stack

- Next.js 16 App Router
- Tailwind CSS 4
- Supabase Auth, Database, Storage
- `next-pwa`
- Playwright for smoke testing

## Try a fictional trip

From the project root with both Supabase variables unset, run `npm ci` and then `npm run dev`. Open http://localhost:3000 and use the [built-in demo login](#demo-mode).

1. Add **Pine tent** under Tent and **Glow lantern** under Lighting.
2. Create a log titled **Autumn overnight** at **Emberleaf Hollow** on 2026-09-18. Choose Sunny and Sectioned.
3. Select both items and save a note to pack two longer stakes. You can reuse the gear on another trip.

This illustration is an invented example. No coordinates or photos are needed.

## Demo Mode

No env file is needed. Leave both variables below unset, including in your shell. If either is missing or empty, the app uses browser storage.

- Demo email: `demo@camplog.app`
- Demo password: `password123`

Demo records and attachments share the browser’s localStorage quota. Clearing site data removes them. Demo passwords are stored in plain text. Use only fictional data and never reuse a real password.

## Supabase Rollout

For an optional backend, manually create `.env.local` in the project root. Replace both dummy values before starting or restarting `npm run dev`. Even dummy values select backend mode when both are nonempty.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://example.invalid
NEXT_PUBLIC_SUPABASE_ANON_KEY=dummy-anon-key
```

Run the SQL in this order:

1. [supabase/schema.sql](supabase/schema.sql)
2. [supabase/seed.sql](supabase/seed.sql) if you want starter data

Notes:

- `schema.sql` creates tables, triggers, RLS policies, and the `camp-media` bucket.
- Upload paths are expected to follow the convention documented in [supabase/storage.sql](supabase/storage.sql).
- Once env vars are present, the app switches from demo storage to Supabase automatically.

## Commands

```bash
npm run dev
npm run lint
npm run build
npm run smoke
```

## PWA

- Manifest: [public/manifest.json](public/manifest.json)
- Service worker is generated into `public/sw.js` during production build
- For PWA verification, build first and run a production server:

```bash
npm run build
npx next start --port 3001
```

## Auth Session Middleware

- [middleware.ts](middleware.ts) refreshes Supabase auth cookies when env vars are set.
- [src/lib/supabase/middleware.ts](src/lib/supabase/middleware.ts) is a no-op in demo mode.

## Previously reported verification

The current implementation has been validated with:

- `npm run lint`
- `npm run build`
- `npm run smoke`
- manifest and service worker checks on a production server
