# K&W Capital agent layer

This folder turns the Agency Agents library (the rest of this repo) into the team that runs K&W Capital. **This repo is the source of truth** for how our agents work. If it conflicts with a chat note, the repo wins.

## In plain language
Think of each file in `agents/` as a job description for a specialist: a brand person, a deal analyst, a bookkeeper, and so on. When you start a thread in Claude, the thread reads these files and acts as the right specialist. Nothing here runs on its own and nothing is installed on your computer.

## What's here
- `company/about-kw-capital.md` — the facts about the company (fix-and-flips, how investor profit works, brand). Update this when facts change.
- `company/guardrails.md` — the rules every agent follows.
- `agents/` — 20 specialists in three groups:
  - **brand-** (brand, website, marketing): Brand Guardian, UI/UX Designer, Frontend Builder, SEO, Content, LinkedIn, Email, PR
  - **deals-** (acquisitions, CRM, investors): Acquisitions Analyst, Deal Strategist, Lender Prep, Pipeline & CRM, Investor Relations
  - **ops-** (finance and operations): CFO, FP&A, Bookkeeper, Tax Records Organizer, Operations Manager, Chief of Staff, Compliance Watch

Each agent file says which original Agency Agents prompt it is based on, so the deeper original is always one click away.

## How a thread uses it
1. Start a thread and say what you need ("analyze this property", "draft an investor update").
2. The thread reads `company/` first, then the matching file(s) in `agents/`, and works as that specialist.
3. It gives you drafts and recommendations. You approve before anything is sent or published.

## The non-negotiable rules
- No agent moves money.
- Anything about investor returns or raising money is flagged for counsel.
- Tax questions go to your CPA.
- Nothing is sent or published without your approval.

## Left out on purpose
The upstream `accounts-payable-agent` (it makes payments on its own) is not used.

## Keeping it current
Change a fact once in `company/about-kw-capital.md` and every agent picks it up. To add a specialist, copy any file in `agents/` and edit it.
