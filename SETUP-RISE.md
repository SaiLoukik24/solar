# Rise + Supabase setup

## 1. Supabase configuration

`config.js` has already been filled with the Project URL and publishable key supplied by the project owner. If you rotate the key later, update `config.js` with the new publishable key. Never add a secret/service-role key.

If you need to change the values, open `config.js` and replace:
- `PASTE_SUPABASE_PROJECT_URL_HERE` with the Project URL from Supabase → Settings → API Keys (or Connect).
- `PASTE_SUPABASE_PUBLISHABLE_KEY_HERE` with the `sb_publishable_...` key from Supabase → Settings → API Keys.

These two values are designed for browser use. **Never use a `sb_secret_...` key, service-role key, or database password in this website.**

## 2. Create the database table and security policies

In Supabase, open SQL Editor → New query. Open `supabase-schema.sql`, copy all its contents into the editor, and click Run. This creates one JSONB row per authenticated user and enables Row Level Security so each user can access only their own row.

## 3. Configure authentication

In Supabase → Authentication → URL Configuration, set the Site URL to:
`https://sailoukik24.github.io/solar/`

Add that same URL to the Redirect URLs allowlist. For email/password signup, keep email confirmation enabled if you want verified addresses; users will need to confirm the email before signing in.

## 4. Publish the updated files

Upload all files in this folder to the root of the existing GitHub repository, replacing the old versions. Include `config.js`, `supabase-schema.sql`, and this guide. Do not upload any secret keys. GitHub Pages will redeploy automatically.

## 5. How sync works

Rise keeps a per-account local cache and debounces cloud writes after changes. On sign-in it loads that user's cloud row; if no cloud row exists, it initializes from that account's local cache or migrates the old `ros` local save once to the first account. Cloud writes use the authenticated user's session and RLS.

This is whole-document, last-write-wins sync, not real-time field-level merging. Avoid editing the same account on multiple devices at exactly the same time. Supabase backup/point-in-time recovery availability depends on your plan; this app sync is not itself a database backup.
