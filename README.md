# DMR tyre tracker

Tyre positions, running history and tyre entry for the DMR fleet.

- `index.html` is the whole app.
- `tyres.json` and `meta.json` hold the register history up to 16 Dec 2026.
- New entries are saved in the `tyre_entries` table of the traq-v2 Supabase project, through PIN-checked functions.
