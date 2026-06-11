# Workflow: PRD from Research Item

## Purpose
Given a feature gap, competitive insight, or research finding, produce a structured, single-feature PRD as a markdown file. The output is written for a product audience and decision-ready — enough context to align stakeholders, estimate scope, and hand off to design or engineering.

---

## Step 0 — Ask Clarification Questions (Always Do This First)

Before writing anything, ask the user:

1. **Research input** — Paste or summarize the feature gap / research item you want to turn into a PRD. (Can reference an existing output file.)
2. **Product context** — Which product or product area does this belong to? (e.g., Shopping Platform, admin portal, analytics module)
3. **Primary user** — Who is the end user of this feature? (e.g., nurse, patient, admin, content ops)
4. **Priority signal** — Is this Must-Have, Should-Have, or exploratory? (Pulls from MoSCoW if a competitive analysis already exists.)
5. **Known constraints** — Any tech, timeline, or regulatory constraints to acknowledge?

Do not proceed until these are answered or the user says to use defaults.

---

## Step 1 — Suggest a Feature Name

Generate **3 candidate feature names**, each:
- 1–3 words, title case
- Descriptive and memorable — evokes what it does, not how it works
- Avoids jargon or internal acronyms

Present as a numbered list. Ask the user to pick one or provide their own before continuing.

Example format:
```
Proposed names:
1. Smart Nudge
2. Care Pulse
3. Visit Replay
```

---

## Step 2 — Draft the PRD

Use the chosen feature name and the template at `resources/prd-template.md`.

Fill in every section according to the rules below.

### 2a — Header Block
- Feature name (chosen in Step 1)
- Product area
- Date (today's date)
- Status: Draft
- Author: leave as `[Author]` unless the user provides a name

### 2b — Problem Statement
- 2–4 bullet points
- State the pain: who feels it, when, and what the consequence is
- Anchor to data or a competitive signal where possible
- Do NOT frame it as a solution yet

### 2c — Proposed Solution
- 2–4 bullet points
- Plain-language description of what the feature does
- Focus on behavior and outcome, not implementation
- End with one sentence on why this approach (vs. alternatives)

### 2d — How It Addresses the Problem
- A direct mapping table: Problem → How the solution resolves it
- Keep each row to one line

### 2e — Scope

#### In Scope
- Bullet list of what is explicitly included in v1

#### Out of Scope
- Bullet list of what is explicitly excluded (and why, if non-obvious)
- Common exclusions: edge cases, admin tooling, analytics, mobile, internationalization

### 2f — High-Level Design

Write 2–3 sentences describing the system/component design at a conceptual level.

Then render a **Mermaid architecture or component diagram**:

```mermaid
graph TD
    A[Component A] --> B[Component B]
    B --> C[Data Store]
    B --> D[External Service]
```

Use `graph TD` (top-down) for system diagrams. Label nodes clearly. Show major data producers, consumers, stores, and integration points.

### 2g — User / Data Flow Diagram

Write 1–2 sentences describing the primary user journey or data pipeline.

Then render a **Mermaid sequence or flowchart diagram**:

For user flows, prefer `sequenceDiagram`:
```mermaid
sequenceDiagram
    actor User
    participant UI
    participant API
    participant DB
    User->>UI: Triggers action
    UI->>API: Sends request
    API->>DB: Reads/writes data
    DB-->>API: Returns result
    API-->>UI: Response
    UI-->>User: Feedback
```

For data pipelines, prefer `flowchart LR`.

### 2h — Success Metrics

A table with three columns: Metric, Target, How to Measure.

| Metric | Target | How to Measure |
|---|---|---|
| [Adoption] | [X% of eligible users in 90 days] | [Analytics event / dashboard] |
| [Engagement] | [e.g., avg sessions/week] | [...] |
| [Outcome] | [e.g., reduction in Y] | [...] |
| [Quality / Error rate] | [< X%] | [...] |

Include at least one leading indicator (behavior) and one lagging indicator (outcome).

### 2i — Assumptions & Dependencies
- Bullet list of things that must be true for the plan to hold
- Call out third-party dependencies, platform requirements, or data availability

### 2j — Risks & Open Questions

| Risk / Question | Impact | Owner / Next Step |
|---|---|---|
| [What could go wrong or is unknown] | High / Med / Low | [Who resolves it / by when] |

List at least 2–3 items. If a question is blocking, flag it explicitly.

### 2k — Stakeholders

| Role | Name / Team | Involvement |
|---|---|---|
| PM | [Name] | Author, decision maker |
| Engineering | [Team] | Scoping, implementation |
| Design | [Team] | UX, prototyping |
| Data / Analytics | [Team] | Metric instrumentation |
| [Other] | [Name] | [e.g., Legal, Clinical] |

---

## Step 3 — Save the PRD

- File name: `output/prd-[feature-slug]-[YYYY-MM-DD].md`
  - feature-slug = chosen name, lowercase, hyphens (e.g., `smart-nudge`)
- Confirm the file path with the user before writing.

---

## Defaults (Pre-configured)

| Setting | Value |
|---|---|
| Audience | Product / Strategy / Engineering |
| Diagram format | Mermaid (inline in markdown) |
| Status on creation | Draft |
| Output folder | `output/` |
| Template | `resources/prd-template.md` |
