# PRD: [Feature Name]

**Product Area**: [e.g., Shopping Platform / Admin Portal / Analytics]
**Date**: YYYY-MM-DD
**Status**: Draft | In Review | Approved
**Author**: [Name]
**Priority**: Must-Have | Should-Have | Could-Have

---

## Problem Statement

> What pain exists today, who feels it, and what is the consequence of not solving it?

- 
- 
- 

---

## Proposed Solution

> What are we building? Describe behavior and outcome — not implementation.

- 
- 
- 

*Why this approach:* [1 sentence rationale vs. alternatives]

---

## How It Addresses the Problem

| Problem | How the Solution Resolves It |
|---|---|
| [Pain point 1] | [Resolution] |
| [Pain point 2] | [Resolution] |
| [Pain point 3] | [Resolution] |

---

## Scope

### In Scope (v1)
- 
- 
- 

### Out of Scope
- 
- 
- 

---

## High-Level Design

[2–3 sentences describing the system/component architecture at a conceptual level.]

```mermaid
graph TD
    A[Component A] --> B[Component B]
    B --> C[Data Store]
    B --> D[External Service]
```

---

## User / Data Flow

[1–2 sentences describing the primary user journey or data pipeline.]

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant API
    participant DB
    User->>UI: Triggers action
    UI->>API: Sends request
    API->>DB: Reads / writes
    DB-->>API: Returns result
    API-->>UI: Response
    UI-->>User: Feedback / confirmation
```

---

## Success Metrics

| Metric | Target | How to Measure |
|---|---|---|
| [Adoption] | [X% of eligible users within 90 days] | [Analytics event / dashboard] |
| [Engagement] | [e.g., avg N sessions/week] | [...] |
| [Outcome] | [e.g., X% reduction in Y] | [...] |
| [Quality / Error rate] | [< X%] | [...] |

---

## Assumptions & Dependencies

- 
- 
- 

---

## Risks & Open Questions

| Risk / Question | Impact | Owner / Next Step |
|---|---|---|
| [What could go wrong or is unknown] | High / Med / Low | [Who / by when] |
| | | |

---

## Stakeholders

| Role | Name / Team | Involvement |
|---|---|---|
| PM | [Name] | Author, decision maker |
| Engineering | [Team] | Scoping, implementation |
| Design | [Team] | UX, prototyping |
| Data / Analytics | [Team] | Metric instrumentation |
| [Other] | [Name / Team] | [e.g., Legal, Clinical, Ops] |

---

## Timeline / Milestones

| Milestone | Target Date | Notes |
|---|---|---|
| Discovery complete | TBD | Stakeholder alignment |
| Design handoff | TBD | Prototype reviewed |
| Engineering kickoff | TBD | Spec finalized |
| Beta / Pilot | TBD | Internal or limited release |
| GA | TBD | Full rollout |

---

## Sources

- [Source title](URL) — [what it was used for]
- [Source title](URL) — [what it was used for]
