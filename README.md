# JAMBIQ Website — Supabase-connected starter

A responsive React/Vite JAMB preparation website connected to the JAMBIQ Supabase project.

## Backend connection
The `.env` file in this prepared package contains the JAMBIQ project URL and its public publishable key. The publishable key is intended for browser applications; never place a Supabase secret/service-role key in frontend code.

Supabase project: `bksovgkazeqjlkpchhpp`

Database tables created and verified: `profiles`, `questions`, `novels`, `exam_results`, and `study_progress`. Row Level Security is enabled. Published question and novel records are readable; student profile, results, and progress access is restricted by user ID.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this ZIP.
3. Run `npm install`.
4. Run `npm run dev`.

## Deploy
Use a static hosting provider such as Cloudflare Pages or Vercel. Build command: `npm run build`; output directory: `dist`. Add these environment variables in the hosting dashboard using the values in `.env`:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (the app uses the Supabase publishable key here for compatibility with its current client setup)

Set your deployed site URL in Supabase Authentication > URL Configuration, including the redirect/site URL and allowed redirect URLs.

## Important limitations before public launch
- This is a connected MVP source package, not a deployed public website. It still needs to be built and published to a hosting provider.
- The included question set is a tiny demonstration set, not an official or complete JAMB past-question bank.
- The current browser CBT reads answer keys in the client. Before commercial or high-stakes use, move question delivery and grading to a secure server-side function so answer keys are not exposed.
- Admin question/novel management screens, AI tutor integration, payments/subscriptions, leaderboard logic, moderation, audit logs, rate limits, backups, monitoring and automated tests still need implementation.
- Import only verified questions and explanations that you have rights to use. Verify current JAMB novel titles, editions and authorized links.

JAMBIQ is an independent preparation product and is not affiliated with or endorsed by JAMB.
