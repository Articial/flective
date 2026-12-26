# Flective

Flective is a digital growth and intelligence partner. We help businesses **understand → decide → build → grow**.

## What this repository is for

Flective combines a public-facing business website with a separate internal automation workspace. The site communicates the agency's services; the automation files provide a starting point for lead enrichment and workflow orchestration. They are maintained independently so private business inputs do not become part of the published website.

## Project architecture

```mermaid
flowchart TD
    V["Public website visitor"] --> W["Next.js marketing site"]
    W --> C["Typed service and work content"]
    W --> F["Contact interface"]
    F -. "Not connected" .-> N["Inactive n8n workflow export"]
    L["Private local lead CSV"] --> E["Node.js enrichment script"]
    E --> R["Local enriched CSV"]
    N --> I["Configured external integrations"]
```

The site and the internal operations workspace serve different purposes. The public contact UI has no connection to outreach automation; activating integrations requires a separate security and data-handling review.

## Demo the website

Start the site locally and explore the home page, service detail pages, work archive, about page and contact interface. Check the layout at desktop and mobile sizes. Do not submit real lead information or activate the automation for a portfolio demonstration.

The case-study records are intentionally marked **Content Pending**. This repository demonstrates the design and content architecture, not verified client outcomes or executed campaigns.

## Workspace

```text
apps/web/              Official Flective website (Next.js)
automation/scripts/    Node.js lead-enrichment script
automation/n8n/        n8n workflow exports
automation/data/       Non-private sample data and ignored runtime data
docs/                  Brand, website, and architecture context
```

## Run the website

```bash
cd apps/web
npm install
npm run dev
```

Then open the local URL printed by Next.js. Production checks:

```bash
npm run lint
npm run build
```

## Automation

The automation is deliberately separate from the public website. For the enrichment script:

1. Create `automation/.env` from `automation/.env.example` and set local credentials.
2. Place private input data in `automation/data/leads.csv` (ignored by Git).
3. Install the script dependencies in an appropriate automation Node environment.
4. Run `node automation/scripts/enrichment.js` from the repository root.

The n8n workflow export is located at `automation/n8n/wa-outreach-enrichment-followup.json`; it remains inactive on import. Review webhook authentication, WAHA access control, input validation, and send-failure handling before production use.

## Documentation

- `docs/BRAND.md` — Positioning and writing principles
- `docs/WEBSITE.md` — Sitemap and design approach
- `docs/ARCHITECTURE.md` — Separation between web and automation

## Security

Never commit `.env` files, live credentials, or private lead data. The exposed OpenAI credential found in the prior repository state must be rotated manually.
