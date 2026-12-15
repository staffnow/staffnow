# Staff Now — Static HTML Keyword Claim Page

The full keyword inventory is embedded directly in `index.html` (337 unique keywords). It is not rendered as a browsable list in the page. Users only see a keyword after they claim it.

Supabase stores the shared claim history only. This means every browser/device uses the same global record of claimed keywords, while the keyword list remains in the HTML source as requested.

## Setup / migration

1. Open `supabase_schema_seed.sql` in the Supabase SQL Editor and run it once. It creates the global claim-history table and RPC functions. It is migration-safe for the previous version: existing rows in `forum_keyword_claims` are preserved, and the old foreign-key dependency on the former keyword pool is removed.
2. Open `config.js` and insert your Supabase Project URL and publishable key (or legacy anon key). Never use the service-role/secret key in browser code.
3. Upload `index.html` and `config.js` to the root of your GitHub Pages repository. You may also upload the other research files for reference, but the keyword list is already inside `index.html`.
4. Test from two separate browsers/devices. Claim once in browser A; browser B must not receive the same keyword.

## Important behaviour

- The HTML contains the complete keyword list; it is hidden from the visible page UI, not secret from someone inspecting page source or developer tools.
- Supabase stores claims globally and uses a unique primary key plus an atomic RPC retry loop to prevent duplicate assignments, including simultaneous claims.
- Claims are permanent. Do not delete rows from `forum_keyword_claims` if previously claimed keywords must remain unavailable.
- Browser local storage remembers the current device's displayed claim. A new device/session may claim another still-available keyword, but it cannot receive an already-claimed keyword.
- This does not authenticate staff identity or limit one claim per person. It prevents duplicate keyword allocation globally.

## Files

- `index.html` — static page, embedded keyword inventory, and forum reply prompt workflow.
- `config.js` — shared Supabase connection settings.
- `supabase_schema_seed.sql` — global claim-history table and RPC functions (no keyword seed list).
- `keywords.json` — separate reference copy of the keyword inventory.
- `opportunities.json` / `source-research.tsv` — research context.
