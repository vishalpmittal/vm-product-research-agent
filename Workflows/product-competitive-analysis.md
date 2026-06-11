# Workflow: Product Research & Competitive Analysis

## Purpose
Given a product name, research it thoroughly, analyze the top 5 competitors, and produce a clean structured report with a MoSCoW-prioritized feature improvement list.

---

## Step 0 — Ask Clarification Questions (Always Do This First)

Before researching, ask the user:

1. **Product scope** — Which specific product or feature set? (e.g., full platform vs. one module)
2. **Known competitors** — Are there specific competitors to include or exclude?
3. **Focus area** — Is there a specific angle? (e.g., pricing, integrations, UX, market share)
4. **Geography** — US-only, global, or a specific region?

Do not proceed until these are answered or the user says to use defaults.

---

## Step 1 — Research the Product

Search for the following and take notes:

- **What it does**: Core product description and value proposition
- **Features**: Full feature list (group by category if long)
- **Pricing / Revenue model**: Free, freemium, subscription, enterprise
- **Target audience**: Who uses it (role, company size, industry)
- **Market segment**: Where it competes (e.g., point-of-care, CRM, analytics)
- **Recent news**: Launches, funding, leadership changes, partnerships (last 12–18 months)
- **Key differentiators**: What makes it unique vs. alternatives

Cite all sources inline.

---

## Step 2 — Identify Top 5 Competitors

Criteria for selecting competitors:
- Direct competitors first (same product category, same audience)
- Then adjacent competitors (same audience, different approach)
- Prefer well-known or well-funded players with public data

For each competitor, research the same fields as Step 1:
- Product Name, Company, Features, Revenue/Pricing, Audience, Market Segment Covered

---

## Step 3 — Build the Competitive Analysis Table

Create a side-by-side comparison table with these columns:

| Parameter | [Product] | Competitor 1 | Competitor 2 | Competitor 3 | Competitor 4 | Competitor 5 |
|---|---|---|---|---|---|---|
| **Product Name** | | | | | | |
| **Company** | | | | | | |
| **Key Features** | | | | | | |
| **Revenue / Pricing** | | | | | | |
| **Target Audience** | | | | | | |
| **Market Segment** | | | | | | |
| **Key Differentiator** | | | | | | |

Keep cells concise — bullet points preferred over paragraphs.

---

## Step 4 — Feature Gap Analysis

Identify features competitors have that the product lacks, or areas where the product underperforms. List as:

- Gap: [what's missing]
- Who has it: [competitor names]
- Why it matters: [1 sentence impact on users]

---

## Step 5 — Feature Improvement List (MoSCoW)

Prioritize improvements using MoSCoW. Base prioritization on:
- Competitive gap (how many competitors have it)
- Audience impact (how critical to Product/Strategy users)
- Revenue potential (could it unlock new segments or pricing tiers)
- Effort signal (simple vs. complex to build — high level only)

### Must-Have
Features critical to staying competitive or retaining existing users.

### Should-Have
High-value features that would meaningfully differentiate the product.

### Could-Have
Nice-to-have improvements that add polish or address niche needs.

### Won't Have (Now)
Features deprioritized due to low impact, high effort, or misalignment with strategy.

---

## Step 6 — Save the Report

- File name: `output/[product-name]-competitive-analysis-[YYYY-MM-DD].md`
- Use the template at `resources/report-template.md`
- Always cite sources at the bottom of the report

---

## Defaults (Pre-configured)

| Setting | Value |
|---|---|
| Audience | Product / Strategy |
| Competitors | Top 5 |
| Prioritization | MoSCoW |
| Format | Structured sections + tables |
| Output | `output/` folder |
