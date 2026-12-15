# Staff Now Forum Keyword Claim Tool

A static GitHub Pages website for the Staff Now Ohio forum outreach workflow.

## What it does

- Embeds all 337 unique keywords directly in `index.html`; the keyword inventory is not stored in Supabase.
- Keeps the keyword list hidden in the page interface until a visitor claims one.
- Claims one random, unclaimed keyword with a single click; no name or account is requested.
- Uses Supabase as the shared claim ledger so the same keyword is not assigned twice across browsers/devices.
- Shows a Google forum-search box with suggested query modifiers (forum, discussion, Reddit, Quora, Stack Exchange, and more).
- Builds a contextual forum-reply prompt and provides copy buttons plus ChatGPT and Gemini links.
- Shows a related source from the supplied research dataset when one is mapped to the claimed keyword.

## Supabase setup

1. Open the Supabase project `loyiopqcpbldmlididue`.
2. Open **SQL Editor** and create a new query.
3. Paste and run `supabase_schema_seed.sql`.
4. The migration preserves existing rows in `public.forum_keyword_claims`. Do not truncate or delete that table.
5. `config.js` is already configured with the supplied project URL and publishable key.

The SQL migration stores claims only. It does not seed the keyword inventory into a database pool. Existing older pool tables, if present, are left in place but are no longer used by this version. Old public RPC signatures are removed and replaced with functions that receive the HTML keyword list.

## GitHub Pages deployment

1. Upload `index.html`, `config.js`, and `supabase_schema_seed.sql` to the root of the GitHub repository.
2. Commit the changes to the `main` branch.
3. In **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open the published GitHub Pages URL.

## Test

- Open the page in two different browsers/devices.
- Claim a keyword in browser A.
- Refresh browser B and claim another keyword.
- The second browser must receive a different keyword.
- The available/claimed counters should update from the shared Supabase ledger.

## Important notes

- The keyword list is hidden from the visible interface, but it is embedded in the public HTML and can be inspected by anyone who views the page source. This is intentional under the chosen architecture.
- The Supabase publishable key is intended for browser use. Never place a Supabase `service_role` or secret key in `config.js`.
- Anonymous global claiming means visitors are not individually authenticated. Anyone can claim an available keyword.
- The Google Search feature opens Google with the selected query; it does not scrape Google results or guarantee that a result is an active forum.
- Research notes are supporting context only. Always open and verify the original discussion before posting.


### Fix for “column reference keyword is ambiguous”

If the claim button previously returned this error, run the updated `supabase_schema_seed.sql` in the SQL Editor. The claim function now uses an unqualified `ON CONFLICT DO NOTHING`, avoiding the PL/pgSQL output-variable/column-name ambiguity. This uses the existing primary-key uniqueness rule and preserves all existing claim rows. Do not truncate or delete `forum_keyword_claims`.
