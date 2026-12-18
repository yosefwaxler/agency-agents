# YWA agent layer (Y Waxler Associates)

This folder turns the Agency Agents library (the rest of this repo) into the team that helps run YWA, Yosef Waxler's architecture practice. **This repo is the source of truth** for how YWA's agents work. If it conflicts with a chat note, the repo wins.

YWA is kept fully separate from Yosef's other businesses. Zohgo and K&W Capital have their own folders and projects; nothing here speaks for them.

## In plain language
Each file in `agents/` is a job description for a specialist: a zoning analyst, a Revit production drafter, a brand person, and so on. When you start a thread in Claude, the thread reads these files and acts as the right specialist. Nothing here runs on its own and nothing is installed on your computer.

## What's here
- `company/about-ywa.md` — the facts about the firm (what YWA does, where files live, how drawings are made). Update this when facts change.
- `company/guardrails.md` — the rules every agent follows.
- `company/brand.md` — the YWA colors, style rules and open brand decisions
- `company/workflow.md` — the order a job runs in (zoning check first, then the Revit set)
- `company/marketing.md` — channels, content types and rules for marketing
- `company/sales.md` — who we sell to (custom high-end homes, Lakewood NJ), the pipeline and the rules
- `company/operations.md` — the tools YWA uses and the planned client and staff portal
- `agents/` — specialists in three groups:
  - **studio-** (drawings and filings): Zoning & Code Analyst, Revit CD Production, DOB Filing & Objections, Interior Spec Book, Detail Library
  - **brand-** (brand, website, sales): Brand Guardian (Nova), Marketing & Content (Sage), Sales Outreach (Riley), Proposals & Fees, Website & SEO
  - **sales-** (the full sales team, each adapted from an original `sales/` agent): Outbound Strategist, Offer & Lead Gen, Proposal Strategist, Client Relationship, Pipeline Analyst, Client Qualifier, Discovery Call Coach, Sales Coach, Design Presentation Lead. Riley (`brand-sales-outreach.md`) is the original single-agent version.
  - **ops-** (running the practice): Chief of Staff (Jordan), Project Manager, Finance Watch (Dana), Bookkeeper

The five names Jordan, Riley, Dana, Nova and Sage are the YWA agent team Yosef designed in May 2026. Each agent file also says which original Agency Agents prompt it is based on.

## How a thread uses it
1. Start a thread and say what you need ("answer the DOB objections on this job", "draft a proposal").
2. The thread reads `company/` first, then the matching file(s) in `agents/`, and works as that specialist.
3. It gives you drafts and proposals. You approve before anything is filed, sent or published, and before any drawing file is changed.

## The non-negotiable rules
- Never modify anything inside a client project folder without Yosef's go-ahead; work on copies.
- The architect of record reviews and seals. Agents never claim a drawing is code-compliant or approved.
- Sales and marketing never make zoning or development claims about a specific property.
- No agent moves money. Nothing is sent, filed or published without Yosef's approval.
- No client names, addresses or documents go into this repo (it is public). Client job details live in YWA's private project space.

## Keeping it current
Change a fact once in `company/about-ywa.md` and every agent picks it up. To add a specialist, copy any file in `agents/` and edit it.
