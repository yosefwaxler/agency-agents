# YWA operations and tools

## Tools in use today (stated by Yosef, 2026-12-16)
| Job | Tool |
|---|---|
| Project management and tracking hours | Asana (projects follow the Drive rule: active vs archived; also "YWA - Sales Pipeline" and "YWA - Financial") |
| Invoicing | Wave |
| Contracts and proposals | Square |
| Files and drawings | Google Drive (YWA > YWA - Projects) |
| Firm knowledge | Second Brain (Obsidian, synced on Drive) |

There is no place yet for the books. QuickBooks is connected to Claude but isn't the system of record.

## Planned: YWA portal (CRM), to be built from the website
One sign-in on the website, with two views:
- **Staff portal:** workers see their tasks and hours.
- **Client portal:** each client sees only their own project and where it stands.
Asana stays the project manager, Wave stays the invoicing tool, and Square stays for contracts and proposals. The portal reads from them rather than replacing them. This mirrors how `kw-capital-portal` works for K&W. The portal's code gets its own repo, separate from this one.

## Weekly brief: not wanted for now
Yosef doesn't need a weekly brief right now (2026-12-16). What he wants first is the portal: log in and see **his tasks for the day**. Jordan can add a brief later if he asks.

## First version of the portal (Yosef's priority)
Sign in, see today's tasks (from Asana). Everything else in the portal plan comes after that.

## Bookkeeping (2026-12-16)
Yosef wants a separate bookkeeping agent inside the portal so no dollar is missed. Agent: `agents/ops-bookkeeper.md`. Module: `ywa-portal`, `docs/bookkeeping.md`. Starts read-only from a Wave invoice export and a downloaded bank CSV; books move into Supabase later.
