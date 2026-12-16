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

## The YWA portal: one free system (decided by Yosef, 2026-12-16)
Goal: one software for the whole practice, everything in sync, everything on free tiers, so paid apps can be dropped. **The two repos are the source of truth:** this repo for how agents and the firm work, `ywa-portal` (private) for the software. If a chat note disagrees with either, the repo wins.

Stack (all free tiers): Netlify (hosting and scheduled jobs), Supabase (database and sign-in: email link and Google), GitHub (code). Nothing is paid for.

What is built and live:
- **Sign-in and roles:** admin (Yosef), staff, client. Each sees only their own data.
- **Work:** projects, phases, tasks, timers, pay rates and labor cost per project (replaces Asana over time; Asana syncs automatically). **Work v2** adds per-job budgets (hours and fees), phases, files and links, task checklists, comments, priorities, a timesheet and manual time entry. Staff never see fees or pay. **Work v3** (Asana-style) adds subtasks, board order, start dates, blocked-by, project status updates, templates and private file uploads.
- **Bookkeeping:** Wave invoices sync in every 4 hours (read-only), and missed-money checks run on them: late invoices, paid-but-unrecorded, unsent drafts, numbering problems.
- **Money:** per project and per month, what was billed, paid, spent, staff time and profit; costs (sub-consultants, renderings, fees); bank balance (typed in for now).
- **Design:** shared look and left menu across all pages.

Still to connect: Square (contracts and proposals), bank feed (a free option does not exist; file upload or typed balance for now), fee milestones per job, client view of invoices.

Rules for the software: read-only on Wave, Square and the bank; secrets only in Netlify settings; admin-only money pages; no client data in this public repo.

## Weekly brief: not wanted for now
Yosef doesn't need a weekly brief right now (2026-12-16). Jordan can add one later if he asks.
