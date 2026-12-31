# Phoenix Edu Care deployment notes

This branch carries the cleaned Phoenix redesign source in `phoenix-source/phoenix-redesign-clean.zip`.

Vercel runs the configured install command to extract the source archive into the repository root, then installs the archive's locked dependencies. The build command runs the project's Vite and server bundle build.

## Required Vercel environment variables

Configure these in the Vercel project (use the existing values from your current deployment; do not commit them):

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` (server-side only; never expose to browser code)
- `GEMINI_API_KEY` (if AI features are enabled)
- `IPSTACK_KEY` (if IP location features are enabled)

The clean source has no committed production secrets. The Supabase client uses a non-secret placeholder when the public key is not configured, so Supabase-backed features require the Vercel variables above.
