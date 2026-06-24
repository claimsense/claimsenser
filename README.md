# ClaimSense

A Vite + React patent drafting workspace backed by Supabase and AI-powered Supabase Functions.

## Deploy to Vercel

1. Create a new Vercel project and connect this repository.
2. Configure the Vercel build settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
3. Add the required environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy.

## Notes

- The frontend is hosted on Vercel.
- The AI backend is implemented as a Supabase Function under `supabase/functions/patent-ai` and must be deployed separately to Supabase.
- The frontend expects the AI function URL to be served from `VITE_SUPABASE_URL/functions/v1/patent-ai/...`.

## Local development

- Install dependencies: `npm install`
- Run locally: `npm run dev`
- Build locally: `npm run build`
