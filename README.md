# PM Research Agent

An AI agent workspace for product managers to run structured competitive research and generate decision-ready PRDs — powered by [Claude Code](https://claude.ai/code).

---

## What It Does

This agent gives product teams two core capabilities:

| Workflow | What you get |
|---|---|
| **Competitive Analysis** | Side-by-side competitor comparison, feature gap analysis, and MoSCoW-prioritized improvement list |
| **PRD Generation** | A full single-feature PRD with problem statement, solution, scope, architecture diagrams, success metrics, and risks |

All outputs are structured markdown files saved to the `output/` folder — ready to share with stakeholders or drop into Confluence.

---

## How to Use

This agent runs inside **Claude Code** (`claude` CLI or the Claude desktop app).

### Prerequisites
- [Claude Code](https://claude.ai/code) installed
- Access to a Claude account (Sonnet or Opus recommended)

### Setup
```bash
git clone <repo-url>
cd vm-product-research-agent
claude  # opens Claude Code in this directory
```

The `CLAUDE.md` file in the root automatically loads the agent's instructions and rules when Claude Code starts in this directory.

---

## Workflows

### 1. Competitive Analysis

**Trigger phrase**: *"Run a competitive analysis on [Product Name]"*

The agent will:
1. Ask 4 clarifying questions (scope, competitors, focus area, geography)
2. Research the product — features, pricing, target audience, differentiators, recent news
3. Identify the top 5 competitors using the same framework
4. Build a side-by-side comparison table
5. List feature gaps vs. competitors
6. Produce a MoSCoW-prioritized feature improvement list
7. Save the report to `output/[product-name]-competitive-analysis-YYYY-MM-DD.md`

**Workflow file**: [Workflows/product-competitive-analysis.md](Workflows/product-competitive-analysis.md)
**Template**: [resources/report-template.md](resources/report-template.md)

---

### 2. PRD Generation

**Trigger phrase**: *"Generate a PRD for [feature or research finding]"*

The agent will:
1. Ask 5 clarifying questions (feature input, product context, primary user, priority, constraints)
2. Suggest 3 candidate feature names for you to choose from
3. Draft a full PRD including:
   - Problem statement
   - Proposed solution & scope
   - High-level architecture diagram (Mermaid)
   - User / data flow diagram (Mermaid)
   - Success metrics table
   - Assumptions, risks, and stakeholders
4. Save to `output/prd-[feature-slug]-YYYY-MM-DD.md`

> Tip: Run a competitive analysis first, then use a feature gap from that report as input to generate a PRD.

**Workflow file**: [Workflows/generate-prd.md](Workflows/generate-prd.md)
**Template**: [resources/prd-template.md](resources/prd-template.md)

---

## Project Structure

```
vm-product-research-agent/
├── CLAUDE.md                              # Agent instructions (auto-loaded by Claude Code)
├── README.md                              # This file
│
├── Workflows/
│   ├── product-competitive-analysis.md   # Competitive research workflow
│   └── generate-prd.md                   # PRD generation workflow
│
├── resources/
│   ├── report-template.md                # Template for competitive analysis reports
│   └── prd-template.md                   # Template for PRDs
│
└── output/                               # Generated deliverables (not checked into git)
    ├── [product]-competitive-analysis-YYYY-MM-DD.md
    └── prd-[feature]-YYYY-MM-DD.md
```

---

## Output Conventions

| Type | File naming pattern | Location |
|---|---|---|
| Competitive analysis | `[product-name]-competitive-analysis-YYYY-MM-DD.md` | `output/` |
| PRD | `prd-[feature-slug]-YYYY-MM-DD.md` | `output/` |

---

## Agent Behavior

The agent follows these rules on every run:

- Asks clarifying questions before starting any complex task
- Shows its plan before executing
- Writes in bullet points over paragraphs
- Cites all sources inline
- Uses Mermaid diagrams for all architecture and flow visuals
- Saves all deliverables to `output/`

---

## Contributing

To add a new workflow:
1. Create a new markdown file in `Workflows/` describing the steps in plain English
2. Add a corresponding template in `resources/` if needed
3. Update `CLAUDE.md` to register the new workflow

---

## Built With

- [Claude Code](https://claude.ai/code) — AI coding and research agent by Anthropic
- Markdown + Mermaid — for structured, portable outputs
