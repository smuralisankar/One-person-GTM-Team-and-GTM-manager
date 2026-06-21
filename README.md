# Overlay *(working name)*

**One-person marketing team and marketing management layer.**
Overlay is an AI management layer for lean go-to-market teams. A founder, CEO, or marketing leader defines a role — *Head of Marketing*, *SEO Manager*, *Demand Gen Manager* — and the system generates the full operating model for it: responsibilities, goals, KPIs, tasks, sub-roles, AI agents, tool mappings, workflows, and a review cadence. Each role then recursively spawns its own sub-roles and agents, turning a single person into a coordinated marketing org.

> **Live demo:** https://exquisite-salamander-7065ba.netlify.app/

---

## The problem

Lean B2B teams don't fail at marketing because they lack tools — they fail because the function is fragmented. One person is expected to own strategy, content, SEO, demand gen, sales enablement, outbound, RevOps, and reporting. They have plenty of AI tools producing outputs, but no management layer deciding *what role owns what*, *which KPIs matter*, *how work gets reviewed*, and *how it all coordinates week to week*.

The result: scattered tasks, unclear ownership, uncoordinated agents, and goals that never connect to execution.

## Who it's for

Founder-led B2B SaaS companies, early-stage CEOs, CMOs and Heads of Marketing, fractional CMOs, GTM consultants, small agencies, solo marketers, and any lean team where one person owns far too much of the marketing function.

## The solution

Most AI tools start with a *task* ("write this email," "find these leads"). Overlay starts with *management structure* — the org that owns those tasks.

The core loop for every role:

```
Role → Responsibilities → Goals → KPIs → Tasks → Agents → Tools → Workflows → Outputs → Review
```

**How it works:**

1. **Set company context** — product, ICP, stage, goals, existing stack, bottlenecks.
2. **Define a role** — e.g. a CEO creates a *Head of Marketing* and describes what it should own.
3. **Generate the operating model** — AI produces the role's charter, goals, KPIs, weekly/monthly tasks, suggested sub-roles, recommended agents, tool mappings, and review rhythm.
4. **Spin up sub-roles & agents** — the Head of Marketing creates an SEO Manager, Content Manager, Demand Gen Manager, etc. Each generates its own operating model. The SEO Manager can then create specialized agents (Keyword Research, Technical SEO, Content Brief, Reporting).
5. **Map to your real tools** — roles and agents map to the company's existing stack (HubSpot, GA4, Search Console, Apollo, Clay, Notion, Slack, n8n) rather than replacing it.
6. **Review & operate** — a weekly operating rhythm surfaces what's done, what's blocked, and what to do next.

The interface is a **live operating org chart**, not a chatbot — a management cockpit where each node is an operating unit with its own goals, tasks, tools, and status.

## The idea behind it

Overlay is recursive by design. The same mechanism a CEO uses to define a Head of Marketing is the one a Head of Marketing uses to define an SEO Manager, and an SEO Manager uses to define a Keyword Research Agent. Management structure becomes the primitive — every layer turns intent into an operating model, all the way down to executable, tool-mapped agent tasks. That's what separates Overlay from workflow builders (n8n/Make), AI SDR point tools, and generic content generators: those execute isolated tasks; Overlay designs and coordinates the org that owns them.

## Technology & tools

**The product:**
- An AI-powered marketing org builder. A leader defines a role; the system generates the complete operating model and renders it as a live operating org chart. The mechanism runs recursively for every role and agent.

**AI engine:**
- **OpenAI models** generate the structured role operating models — charters, KPIs, task breakdowns, and agent specifications — chosen for reliable structured/JSON output and strong reasoning over unstructured company context. Per-role prompt templates return JSON that maps directly onto the org-chart UI.

**Stack:**
- **Frontend:** React + Tailwind-style CSS, built across 14 screens covering the full flow — landing, company context, create role, generated operating model, org chart, role detail, agent builder, tool mapping, task/KPI mapping, weekly rhythm, output review, and reporting.
- **Orchestration:** roles and agents map to the company's existing GTM stack (HubSpot, GA4, Search Console, Apollo, Clay, Notion, Slack, n8n) via APIs — orchestrating tools rather than replacing them, with human approval gates before any agent acts.
- **Hosted on:** Netlify.

## Roadmap

- Deeper, live two-way integrations across the GTM stack (HubSpot, Search Console, GA4).
- Expansion beyond marketing into a full GTM org: Sales, RevOps, and Sales Enablement operating systems.
- Role and department templates, plus an agent library for instant org assembly.
- Automated weekly role reviews and KPI benchmarking.
