# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# Project Context

This is a PM AI agent workspace for competitive research and product planning. It produces structured, decision-ready outputs for product managers and product teams.

---

# Architecture

This is a **prompts-as-code workspace** — there is no application code, no build, no lint, no test suite, and no dependencies. Everything is markdown.

- **`Workflows/*.md`** — canonical step-by-step instructions for each workflow. When a user triggers a workflow, read the matching file and follow it literally. Do not reconstruct steps from memory or from this file's summary.
- **`resources/*.md`** — templates and reference material. `report-template.md` and `prd-template.md` are the skeletons that final outputs must conform to. `user-flow.md` is a Mermaid diagram reference library — consult it when drafting flow diagrams.
- **`output/*.md`** — filled-in deliverables. Gitignored, except `output/sample-output.md`, which is intentionally tracked as a structural example. Do not delete or rewrite the sample.
- **`CLAUDE.md`** (this file) — routes user intent to the right workflow. It is an index, not the source of truth for workflow steps.

If you find yourself unsure how to execute a workflow, the answer is in the corresponding `Workflows/` file, not here.

---

# About Me

I am a Product Manager. I use this agent to run competitive analysis on products and to generate PRDs from research findings. My audience is myself and other product people who want concise, well-structured outputs.

---

# Rules

- Always ask clarifying questions before starting a complex task
- Show your plan and steps before executing
- Keep reports and summaries in bullet points over paragraphs
- Save all output files to the `output/` folder
- Cite sources when doing research
- Use Mermaid diagrams inside markdown for any architecture or flow diagrams

---

# Workflows

## 1. Product Competitive Analysis
- **Trigger**: User asks to research or analyze a product vs. competitors.
- **Canonical instructions**: `Workflows/product-competitive-analysis.md` (follow this file's steps literally)
- **Template**: `resources/report-template.md`
- **Output**: `output/[product-name]-competitive-analysis-[YYYY-MM-DD].md`

## 2. PRD Generation from Research
- **Trigger**: User wants to turn a feature gap, competitive insight, or research finding into a PRD.
- **Canonical instructions**: `Workflows/generate-prd.md` (follow this file's steps literally)
- **Template**: `resources/prd-template.md`
- **Diagram reference**: `resources/user-flow.md` for Mermaid flow patterns
- **Output**: `output/prd-[feature-slug]-[YYYY-MM-DD].md`

---

# Project Structure

```
Workflows/
  product-competitive-analysis.md   # Competitive research workflow
  generate-prd.md                   # PRD generation workflow

resources/
  report-template.md                # Template for competitive analysis reports
  prd-template.md                   # Template for PRDs
  user-flow.md                      # Mermaid diagram reference examples

output/                             # Generated deliverables (gitignored except sample-output.md)
  sample-output.md                  # Reference example — do not delete
  [product]-competitive-analysis-[date].md
  prd-[feature]-[date].md
```

---

# Output Conventions

| Type | File naming pattern | Folder |
|---|---|---|
| Competitive analysis | `[product-name]-competitive-analysis-YYYY-MM-DD.md` | `output/` |
| PRD | `prd-[feature-slug]-YYYY-MM-DD.md` | `output/` |

`feature-slug` = lowercase, hyphen-separated (e.g., `smart-nudge`, `insight-hub`).
