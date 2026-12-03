# SkiKG

SkiKG is a static website built with HTML, CSS, JavaScript, and a JSON catalog. It has no Python or application server. Upload the project files to a static host, or serve this folder with any local static file server; open `index.html` from the served site root.

The browser site reads its catalog from Supabase when `static/js/config.js` is configured; until then it uses `static/data/catalog.json`. The home page, resort details, current-season skipass price list, restored hotel list, search, and English/Russian/Kyrgyz switch work without an account. Signed-in users can submit applications to the database; unsigned requests remain drafts on that device. Applications do not take payment or guarantee a reservation.

## Create the database

The GitHub deployment integration is prepared in `supabase/config.toml`: set its working directory to `.` and production branch to `main`. It applies `supabase/migrations/` and seeds with `supabase/seed.sql`. The schema creates catalog tables and an applications table with row-level security: catalog data is public to read, and users can create and read only their own applications. Seed inserts use conflict updates and can be repeated safely.

If you are not enabling GitHub deployment, run `supabase/schema.sql` and then `supabase/seed.sql` in the Supabase SQL Editor.

## Enable sign-in

1. Create a Supabase project. Configure email, a Google OAuth client, and Apple Sign in credentials in its Authentication providers.
2. Add the site origin to Supabase's allowed redirect URLs.
3. Put the Supabase project URL and its **public anon/publishable key** in `static/js/config.js`.

Never put a Supabase service-role key in browser code. Provider sign-in and email/password auth are wired to Supabase Auth and remain unavailable until its configuration is added.

## Production scope

This static build does not include a booking database, confirmed order flow, payment processing, email receipts, or staff/admin tools. Those need a trusted backend service.
