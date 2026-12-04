# Dealer Audit & Monitoring — Architecture, Configuration, and Operations

This is the full reference for the **Automotive Dealer Audit and Monitoring** scoped app (`x_312586_automot_0`). For a short overview, see the [README](../README.md).

| | |
|---|---|
| **Scope** | `x_312586_automot_0` |
| **Version** | 1.0.0 |
| **Authored with** | ServiceNow SDK (Fluent) `@servicenow/sdk` 4.14.1, `configuration` project |
| **Navigator** | Dealer Audit & Monitoring |

> **About this repository.** The repo holds the instance's source-control export (the `7a9393e783b857501197cc65eeaad38b/` folder), which is what Studio imports. The app was authored as a Fluent project; the [Repository layout](#repository-layout), [Development workflow](#development-workflow) and SDK commands below describe that Fluent source project, which isn't committed here.

## Contents

- [Capabilities](#capabilities)
- [Data model](#data-model)
- [Scoring engine](#scoring-engine)
- [Risk tier derivation](#risk-tier-derivation)
- [Automation](#automation)
- [Security model](#security-model)
- [Dashboard](#dashboard)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Development workflow](#development-workflow)
- [Conventions](#conventions)
- [Known limitations](#known-limitations)

---

## Capabilities

- **Dealer registry** — dealers with franchise brand, type, status, contacts, address, and a rolled-up compliance scorecard.
- **Licence tracking** — per-dealer licences with automatic `days_to_expiration` and expiry status, plus proactive expiry notifications.
- **Reusable checklist templates** — versioned templates of weighted questions, with per-question criticality and configurable passing score.
- **Audits** — instantiate a template into a per-audit checklist, capture evidence per question, and auto-score on every answer change.
- **Findings** — non-compliance records with severity, remediation plan, assignment, verification and a seven-state lifecycle. Created automatically from failed checklist items.
- **Compliance metrics** — point-in-time metric history per dealer with target, variance and trend, enabling time-series reporting.
- **Workflow automation** — scoring, state-transition guardrails, dealer rollups, risk tiering, and event-driven email notifications.
- **Dashboard** — a React UI Page served from a scripted REST endpoint.

---

## Data model

Eight tables. Table names are capped at 30 characters; with the 19-character scope prefix that leaves 11 characters per suffix, which is why names are abbreviated (`_tpl_item`, `_response`).

```mermaid
erDiagram
    DEALER   ||--o{ LICENSE  : "holds"
    DEALER   ||--o{ AUDIT    : "is audited by"
    DEALER   ||--o{ FINDING  : "accountable for"
    DEALER   ||--o{ METRIC   : "measured by"
    TEMPLATE ||--o{ TPL_ITEM : "contains"
    TEMPLATE ||--o{ AUDIT    : "instantiated as"
    AUDIT    ||--o{ RESPONSE : "generates"
    AUDIT    ||--o{ FINDING  : "raises"
    AUDIT    ||--o{ METRIC   : "snapshots"
    TPL_ITEM ||--o| RESPONSE : "answered by"
    RESPONSE ||--o| FINDING  : "evidences"
```

| Table | Label | Auto-number | Purpose |
|---|---|---|---|
| `x_312586_automot_0_dealer` | Dealer | `DLR` | Dealer registry and rolled-up scorecard |
| `x_312586_automot_0_license` | Dealer License | — | Licences per dealer, with expiry tracking |
| `x_312586_automot_0_template` | Audit Checklist Template | — | Reusable, versioned checklist definition |
| `x_312586_automot_0_tpl_item` | Checklist Template Item | — | Weighted question within a template |
| `x_312586_automot_0_audit` | Dealer Audit | `DAU` | An audit engagement against one dealer |
| `x_312586_automot_0_response` | Audit Checklist Response | — | One answered question within an audit |
| `x_312586_automot_0_finding` | Audit Finding | `DFN` | Non-compliance item and its remediation |
| `x_312586_automot_0_metric` | Dealer Compliance Metric | — | Point-in-time metric observation |

### Key lifecycles

**Audit** — `draft` → `scheduled` → `in_progress` → `pending_review` → `completed`, with `cancelled` reachable as a terminal state. Transitions are enforced server-side (see [Automation](#automation)).

**Audit result** — derived, never set by hand:

| Result | Condition |
|---|---|
| `not_rated` | No checklist items |
| `fail` | Any critical failure, **or** score below the template's passing score |
| `pass_with_conditions` | Score at or above passing, but one or more non-critical failures |
| `pass` | Score at or above passing with no failures |

A critical failure forces `fail` regardless of score — a dealer cannot pass by averaging out a critical control breach.

**Finding** — `open` → `remediation_plan` → `in_remediation` → `pending_verification` → one of `closed_resolved`, `closed_accepted`, `closed_false_positive`. The three `closed_*` states are what rollups and risk tiering treat as closed.

### Rolled-up dealer fields

These are read-only and maintained by automation. Editing them by hand is pointless — the next rollup overwrites them.

`compliance_score`, `last_audit_date`, `audit_count`, `open_findings`, `critical_findings`, `risk_tier`

---

## Scoring engine

Scoring is **weight-based, not count-based**: each checklist item carries a `weight`, and the score is the proportion of *attainable* weight that was earned.

```
score = round( (weightEarned / weightPossible) * 10000 ) / 100
```

For `score_1_5` response types:

| Answer | Weight earned | Counted as |
|---|---|---|
| 4–5 | Full weight | Passed |
| 3 | Half weight | Passed |
| 1–2 | Zero | Failed |
| Empty / 0 | — | Unanswered — excluded from **both** numerator and denominator |
| `na` | — | Excluded entirely |

The handling of unanswered and `na` items is the important part: both are removed from `weightPossible`, so a partially completed audit reports the score of what has actually been assessed rather than being dragged toward zero by questions nobody has reached yet. `items_unanswered` is tracked separately so progress stays visible, and the state-transition guard blocks `pending_review` while any answer is missing.

Scoring runs on every response insert, update **and delete**, so the audit header is never stale.

---

## Risk tier derivation

`dealer.risk_tier` is derived from the dealer's own rolled-up figures inside `rollupDealer`, in the same write as the score and finding counts — no extra database write, no rule recursion.

Bands are evaluated in order; first match wins:

| Tier | Condition |
|---|---|
| `critical` | Any open critical finding, **or** compliance score < 60 |
| `high` | Score < 75, **or** 3 or more open findings |
| `medium` | Score < 90, **or** any open finding |
| `low` | Score ≥ 90 with zero open findings |

Two deliberate behaviours:

- **An open critical finding is decisive on its own** and is honoured even for a dealer with no completed audit. A dealer at 100% with an open critical finding still reads `critical`.
- **No audit history means no derivation.** With neither a completed audit nor a critical finding the derivation returns an empty string, which callers treat as "leave the existing tier alone". This matters because `compliance_score` is `null` for a never-audited dealer, and a naive numeric comparison would classify every one of them as `critical`.

### Pinning a tier manually

Ticking **Risk Tier Manually Set** (`risk_tier_manual`) pins `risk_tier` to whatever a human entered and blocks all recalculation. The pin is respected by both the `rollupDealer` path and the standalone `deriveRiskTier` method, so audit completion cannot quietly overwrite a deliberate judgement. Untick it and the tier snaps back to the derived value on the next rollup.

---

## Automation

### Script Include

`AuditScoreUtil` (not client-callable, `package_private`) holds all shared server logic:

| Method | Responsibility |
|---|---|
| `generateChecklist(auditSysId)` | Instantiate template items as checklist responses |
| `calculateScore(auditSysId)` | Recompute weighted score, item tallies and result |
| `createFindingsFromFailures(auditSysId)` | Raise findings for failed items, de-duplicated |
| `rollupDealer(dealerSysId)` | Refresh the dealer scorecard and derive the risk tier |
| `deriveRiskTier(dealerSysId)` | Recompute the risk tier alone; honours the manual pin |
| `snapshotMetrics(auditSysId)` | Write metric observations from an audit |
| `insertMetric(...)` | Insert one metric row with target, unit and polarity |
| `computeTrend(...)` | Compare against the prior observation, polarity-aware |
| `getRoleRecipients(role)` | Resolve a role to a comma-separated recipient list |

### Business rules

| Rule | Table | When | Order |
|---|---|---|---|
| Audit - set defaults | audit | before insert/update | 100 |
| Audit - validate state transitions | audit | before update | 110 |
| Audit - generate checklist | audit | after insert/update | 100 |
| Audit - notify assignment | audit | after insert/update | 150 |
| Audit - on completion | audit | after update | 200 |
| Response - recalculate audit score | response | after insert/update/delete | 100 |
| Finding - set defaults and lifecycle | finding | before insert/update | 100 |
| Finding - rollup dealer | finding | after insert/update/delete | 100 |
| Finding - notify | finding | after insert/update | 150 |
| License - expiration status | license | before insert/update | 100 |
| Metric - calculate variance | metric | before insert/update | 100 |

**Guardrails.** `Audit - validate state transitions` aborts illegal moves with a readable message, including: every response must be answered before `pending_review`, and `reviewed_by` is required before `completed`.

**On completion**, an audit recalculates its score, raises findings from failures, snapshots metrics, and rolls up the dealer. Auto-raised findings are assigned to the dealer's account manager and dated `identified_date` today with a due date of **+30 days** for critical severity and **+60 days** otherwise.

### Scheduled jobs

| Job | Schedule | Work |
|---|---|---|
| Dealer Audit - Daily Compliance Monitoring | Daily 02:00 | Refresh licence expiry, fire `license.expiring` within 60 days, refresh `days_open`, fire `finding.overdue` and `audit.overdue`, roll up every active dealer |
| Dealer Audit - Monthly Metric Snapshot | Monthly, day 1, 03:00 | Capture monthly metric observations |

### Events and notifications

Seven events, each with a matching notification:

`audit.assigned` · `audit.completed` · `audit.overdue` · `finding.created` · `finding.assigned` · `finding.overdue` · `license.expiring`

`audit.overdue` is registered against the **dealer** table, not the audit table — it fires when a dealer passes `next_audit_due`, at which point no audit record exists to hang it on.

### UI actions

Three form buttons on Dealer Audit: **Generate Checklist**, **Recalculate Score**, **Complete Audit**.

---

## Security model

Three nested roles — `dealer_audit_manager` contains `dealer_auditor`, which contains `dealer_audit_reader`:

| Role | Grants |
|---|---|
| `x_312586_automot_0.dealer_audit_reader` | `read` on all eight tables |
| `x_312586_automot_0.dealer_auditor` | `create` and `write`, plus everything above |
| `x_312586_automot_0.dealer_audit_manager` | `delete`, plus everything above |

32 table ACLs (four operations × eight tables), plus one `execute` ACL on the dashboard REST API. The application menu and the dashboard module are both gated on `dealer_audit_reader`.

---

## Dashboard

A React UI Page at **`/x_312586_automot_0_dealer_dashboard.do`**, reachable from the navigator as *Compliance Dashboard*.

Data comes from a single scripted REST endpoint:

```
GET /api/x_312586_automot_0/dealer_audit/dashboard
```

It returns KPI totals, risk-tier and result distributions, a score trend series bucketed by month, and four panels: at-risk dealers, recent audits, open findings, and expiring licences.

The client is built from `src/client/` and bundled to `main.jsdbx` at build time. Script tags must carry the platform cache-buster or the browser will serve a stale bundle:

```html
<script src="main.jsx?uxpcb=$[UxFrameworkScriptables.getFlushTimestamp()]" type="module"></script>
```

---

## Repository layout

```
src/
  fluent/                        # All metadata, declared as code
    tables/                      # 8 table definitions
      dealer.now.ts  license.now.ts  template.now.ts  tpl-item.now.ts
      audit.now.ts   response.now.ts finding.now.ts   metric.now.ts
    security/
      roles.now.ts  acls.now.ts
    server/                      # Business rules, script include, REST API, jobs
      audit-score-util.now.ts    #   -> the shared Script Include
      audit-rules.now.ts  response-rules.now.ts  finding-rules.now.ts
      license-rules.now.ts  metric-rules.now.ts
      scheduled-jobs.now.ts  dealer-dashboard-api.now.ts
      scripts/                   # ES5 script bodies, inlined via Now.include
    notifications/
      events.now.ts  notifications.now.ts
    actions/
      audit-actions.now.ts  scripts/
    ui/
      forms.now.ts  lists.now.ts  related-lists.now.ts  menu.now.ts
    ui-pages/
      dealer-dashboard.now.ts
    generated/
      keys.ts                    # Sys_id registry - MUST be committed
    index.now.ts                 # Just `export {}` - the SDK auto-discovers *.now.ts
  client/                        # React dashboard source
    app.tsx  main.tsx  types.ts
    components/  components/panels/  services/  utils/
now.config.json                  # Scope, scopeId, app name
target/                          # Build output - safe to gitignore
```

### `src/fluent/generated/keys.ts` must be committed

This file maps each Fluent artifact to the `sys_id` it occupies on the instance. If it is not committed, a teammate's or CI build generates **fresh sys_ids** and the install creates duplicate records instead of updating existing ones. CI should verify it is in sync:

```bash
npx now-sdk build --frozenKeys
```

### Script bodies are separate `.js` files

Server logic lives in `server/scripts/*.js` and is pulled into the Fluent definitions with `Now.include`, rather than being embedded as template literals. This keeps the scripts lintable and diffable as ordinary JavaScript.

---

## Getting started

### Prerequisites (Fluent source project)

- **Node.js 20+** (LTS)
- A ServiceNow instance with admin or developer credentials

### Setup

```bash
# 1. Install dependencies
npm install

# 2. Authenticate against your instance (one-time, stored per-user)
npx now-sdk auth --add https://<your-instance>.service-now.com --type basic

# 3. Verify
npx now-sdk auth --list

# 4. Fetch platform type definitions for IDE autocompletion
npx now-sdk dependencies
```

Credentials are encrypted in `~/.now-sdk/credentials.enc`, scoped per-user rather than per-project — they are never committed.

### Build and deploy

```bash
npx now-sdk build      # Compile and validate; fix all errors before deploying
npx now-sdk install    # Push the latest build output to the instance
```

> **Always build before installing.** A failed build leaves the previous artifacts in `target/`, so installing without a successful rebuild silently deploys stale output.

This project has no `scripts` block in `package.json`, so invoke the CLI directly as shown. Add aliases if you prefer `npm run build`.

---

## Development workflow

1. Edit `.now.ts` definitions under `src/fluent/` (or `.js` script bodies under `server/scripts/`).
2. `npx now-sdk build` until clean.
3. `npx now-sdk install`.
4. Commit — **including** any `generated/keys.ts` changes.

### Pulling changes made directly on the instance

If a record was edited in Studio or the platform UI instead of through Fluent, resynchronise:

```bash
npx now-sdk transform                                   # whole app
npx now-sdk transform --table sys_script --id <sys_id>  # one record
```

This **overwrites** local files for any record it touches. Commit or stash first.

### A note on form field insertions

Inserting a field into the middle of a form section shifts the `position` of every element after it, so the SDK regenerates those `sys_ui_element` records and the build emits a `deletedRecordWarnings` block saying configuration projects cannot generate DELETE XML. In practice the install rewrites the section's children wholesale and no orphans remain — verify with a query against `sys_ui_element` for the section rather than deleting anything by hand.

---

## Conventions

- **Server scripts are ES5.** No `let`/`const`, arrow functions, or template literals — the Rhino engine in scoped server context will not accept them. Null-guard every reference field read.
- **Metadata is only ever changed through Fluent.** Never script a table, field, business rule or ACL into existence; the next build would undo it and the source would stay wrong.
- **`setWorkflow(false)` on rollup writes** to avoid business rule recursion.
- **Derived fields are declared `readOnly`** so the form matches reality.
- **One rollup write per operation** — compute everything, then write once.
- Files are kebab-case; tables and fields are `snake_case`.

---

## Known limitations

Recorded honestly so nobody rediscovers them the hard way.

- **`UrlColumn` and `EmailColumn` default to 30 characters.** Declaring either without an explicit `maxLength` silently truncates data on insert with no error. Both are now pinned (`email` 100, `website` 1024). Watch for this on any new column of these types.
- **`sys_ui_page.title` is not settable** through the `UiPage` Fluent API.
- **The dashboard uses native `<button>` and `<a>` elements** rather than `Button` and `TextLink` from `@servicenow/react-components`, because that package's documentation was not readable from the workspace. Styling is token-based and accessible, but swapping in the platform components would be more idiomatic.
- **`atRiskDealers` has no status filter**, so a `terminated` dealer with a poor historic score can still surface on the dashboard.
- **`scoreTrend` buckets by `measurement_date` month**, and `snapshotMetrics` always stamps today — so backdating an audit requires realigning its metric rows' `measurement_date`, `period_start` and `period_end` by hand.
- **Role-based notification recipients go through `event_parm_2`** plus `getRoleRecipients()`, because `sysevent_email_action.recipient_roles` does not exist on the target instance.
- **Auto-raised findings are only ever `critical` or `medium`** severity — mapped from item criticality. The `high` branch in the due-date calculation is currently unreachable for generated findings.
- **Risk tier has no stored rationale.** The tier is auditable only by inferring it from the score and finding counts; a derived "reason" field would make it self-documenting.
- **Tier escalations are silent.** A dealer moving to `critical` does not notify anyone, though the events and notifications layer it would hook into already exists.
