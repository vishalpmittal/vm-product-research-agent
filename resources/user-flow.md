# User Flows

---

## UF1. Organization Onboarding

```mermaid
graph TD
    A[Visit signup page] --> B[Enter org name, admin email, password]
    B --> C[Create first product]
    C --> D[Invite team members]
    D --> E[Org ready]
```

---

## UF2. Release Creation & Setup

```mermaid
graph TD
    A[Select product] --> B{New or clone?}
    B -- New --> C[Enter release name, version, target date, type, owner]
    B -- Clone --> D[Select previous release to clone]
    D --> C
    C --> E[Release created in Draft status]
    E --> F[Assign ownership roles]
    F --> G[Duplicate template items per actual service/team/job]
    G --> H[Release ready for fill-in]
```

---

## UF3. Service Book Fill-In

```mermaid
sequenceDiagram
    actor Contributor
    participant UI as Service Book Editor
    participant API as Node.js API
    participant DB as PostgreSQL
    participant Audit as Audit Log

    Contributor->>UI: Navigate to release → pillar → category
    UI->>API: GET /releases/:id/pillars/:pillarId/items
    API->>DB: SELECT items WHERE release_id AND pillar_id AND tenant_id
    DB-->>API: Items with current values
    API-->>UI: Render items with inline editors

    Contributor->>UI: Fill in value field (e.g., set Owner to "Jane")
    UI->>API: PATCH /items/:id/fields/:fieldId
    API->>DB: UPDATE value_fields SET value = 'Jane'
    API->>Audit: INSERT audit_entry (before: null, after: 'Jane', actor, timestamp)
    DB-->>API: Updated item
    Audit-->>API: Audit entry created
    API-->>UI: Confirm save, update progress bar
```

---

## UF4. Rollout Stage Progression

```mermaid
graph TD
    A[Release in 'In Progress' status] --> B[Dev/QA Stage]
    B --> B1[Deploy IAC]
    B1 --> B2[Deploy services]
    B2 --> B3[Run validation]
    B3 --> B4{Gate check passed?}
    B4 -- No --> B5[Resolve missing items]
    B5 --> B3
    B4 -- Yes --> C[Pre-prod Stage]
    C --> C0{Downtime window needed?}
    C0 -- Yes --> C01[Schedule & communicate window]
    C0 -- No --> C1
    C01 --> C1[Deploy IAC]
    C1 --> C2[Deploy services]
    C2 --> C3[Run validation]
    C3 --> C4{Gate check passed?}
    C4 -- No --> C5[Resolve missing items]
    C5 --> C3
    C4 -- Yes --> D[Prod Stage]
    D --> D0{Downtime window needed?}
    D0 -- Yes --> D01[Schedule & communicate window]
    D0 -- No --> D1
    D01 --> D1[Deploy IAC]
    D1 --> D2[Deploy services]
    D2 --> D3[Run validation]
    D3 --> D4{Gate check passed?}
    D4 -- No --> D5[Resolve missing items]
    D5 --> D3
    D4 -- Yes --> E[Mark release as 'Released']
    E --> F[Lock service book]
```

---

## UF5. Audit Log Review

```mermaid
sequenceDiagram
    actor Auditor
    participant UI as Audit Dashboard
    participant API as Node.js API
    participant DB as PostgreSQL

    Auditor->>UI: Open audit log for release
    UI->>API: GET /releases/:id/audit?filters
    API->>DB: SELECT audit_entries WHERE release_id AND tenant_id ORDER BY timestamp DESC
    DB-->>API: Paginated audit entries
    API-->>UI: Render timeline with actor, action, before/after values

    Auditor->>UI: Filter by pillar = "Security & Compliance"
    UI->>API: GET /releases/:id/audit?pillar=5
    API->>DB: Filtered query
    DB-->>API: Filtered entries
    API-->>UI: Update timeline

    Auditor->>UI: Export as CSV
    UI->>API: GET /releases/:id/audit/export?format=csv
    API-->>UI: Download CSV file
```

---

## UF6. Release Approval Workflow

```mermaid
graph TD
    A[All pillar completion thresholds met] --> B[Contributor requests status change]
    B --> C{Approval workflow configured?}
    C -- No --> D[Status changes immediately]
    C -- Yes --> E[Notification sent to approvers]
    E --> F{All approvers approved?}
    F -- No, rejected --> G[Status remains, rejection reason logged]
    G --> H[Contributor addresses feedback]
    H --> B
    F -- Yes --> D
    D --> I[Audit log records status change with approvals]
```

---

## UF7. Cross-Functional Collaboration

```mermaid
sequenceDiagram
    actor PM as Product Manager
    actor SRE
    actor QA
    participant UI as Service Book
    participant Notify as Notifications

    PM->>UI: Fill in PRD link, scope definition, kickoff date
    UI->>Notify: Notify assigned SRE and QA of updates

    SRE->>UI: Fill in IAC config, CI/CD pipelines, rollback runbook
    SRE->>UI: @mention QA in rollback item: "Ready for validation test"
    UI->>Notify: Notify QA of mention

    QA->>UI: Add comment on rollback item: "Tested, LGTM"
    QA->>UI: Fill in test suites, coverage numbers, bug links
    UI->>Notify: Notify PM of QA completion

    PM->>UI: Review dashboard, all pillars green
    PM->>UI: Request status change to 'Staging'
```
