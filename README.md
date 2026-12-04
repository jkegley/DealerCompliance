# Dealer Audit & Monitoring for ServiceNow

**Run consistent, evidence-backed compliance audits across your dealer network, and see which dealers need attention before a licence lapses or a finding goes stale.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.0.0-informational)
![ServiceNow scoped app](https://img.shields.io/badge/ServiceNow-scoped%20app-62d84e)
![Built with Fluent](https://img.shields.io/badge/built%20with-ServiceNow%20SDK-0f766e)

[Website](https://jkegley.github.io/DealerCompliance/) · [Reference manual](docs/manual.md) · [Data model](docs/manual.md#data-model) · [Scoring engine](docs/manual.md#scoring-engine) · [Known limitations](docs/manual.md#known-limitations) · [Changelog](CHANGELOG.md)

---

Dealer compliance usually lives in spreadsheets, email threads and the memory of whoever ran last year's audit. Scores aren't comparable from one auditor to the next, findings fall through the cracks, and the first sign of an expired licence is often the regulator.

Dealer Audit & Monitoring puts the whole lifecycle on the platform. Auditors work from versioned, weighted checklists. Every answer rescores the audit straight away. Failed items become findings with owners and due dates, and each dealer carries a live scorecard and risk tier that the platform keeps up to date.

It's built for OEM and distributor compliance teams, dealer-group internal audit, and anyone else who has to show a regulator or a board that a network of dealers is being watched properly.

## Why it's different

- **Weighted scores, not tick counts.** Each question carries a weight and a criticality. The score is the share of *attainable* weight earned, so an unfinished audit isn't dragged toward zero by questions nobody has reached yet.
- **A critical failure can't be averaged away.** Any failed critical control forces a `fail`, whatever the overall score.
- **Explainable risk tiers.** A dealer's tier comes from plain rules on its score and open findings, applied in the same write as the rollup. Auditors can pin a tier by hand when judgement should win, and automation respects the pin.
- **Findings raise themselves.** Completing an audit turns every failed item into a finding, assigned to the dealer's account manager with a 30- or 60-day due date depending on severity.
- **Guardrails, not guidelines.** Server-side rules block illegal state changes. An audit can't go to review with unanswered items, or be completed without a reviewer.
- **Proactive, not reactive.** A daily job flags licences expiring within 60 days, overdue findings and dealers past their next audit date. Each of these sends an email notification.

## How it works

```mermaid
flowchart LR
    T["Checklist template<br/>weighted questions"] -->|instantiate| A["Dealer audit"]
    A -->|answer · auto-score| R["Checklist responses"]
    R -->|failed items| F["Findings<br/>remediation workflow"]
    A -->|on completion| D["Dealer scorecard<br/>score · risk tier · metrics"]
    F --> D
    D --> UI["Compliance dashboard"]
```

1. **Configure.** Managers build **checklist templates**: versioned sets of questions, each with a weight, a criticality and a passing score.
2. **Audit.** An auditor schedules an audit against a dealer and generates its checklist from the template. Evidence goes in question by question, and the score and result refresh with every answer.
3. **Remediate and monitor.** Completing the audit raises findings, snapshots metrics and rolls up the dealer's scorecard and risk tier. Findings move through a seven-state remediation lifecycle, and a daily job watches licences, overdue findings and audit cadence.

The **Compliance Dashboard** brings it together: KPIs, risk-tier and result distributions, a monthly score trend, and panels for at-risk dealers, recent audits, open findings and expiring licences.

## What's inside

| | |
|---|---|
| **Tables** | Dealer, Licence, Checklist Template and Template Item, Audit, Checklist Response, Finding, Compliance Metric |
| **Logic** | `AuditScoreUtil` script include, 11 business rules, 3 UI actions |
| **Automation** | Daily compliance monitoring and monthly metric snapshot jobs, 7 events with matching notifications |
| **Security** | 3 nested roles (reader → auditor → manager), 32 table ACLs |
| **UI** | React dashboard UI page backed by a scoped Scripted REST API |

## Install

Requirements: a ServiceNow instance where you can import scoped apps from source control. Try it on a [personal developer instance](https://developer.servicenow.com/) first.

1. Fork this repository, or use it as is if you only need read access.
2. On the instance, create a **Credential** (Basic Auth with a GitHub personal access token) if the repository is private or you plan to commit back.
3. Open **Studio** and choose **Import From Source Control**.
4. Enter the repository URL, `https://github.com/<you>/DealerCompliance.git`, branch `main`, and select your credential.
5. When the import finishes, the **Automotive Dealer Audit and Monitoring** app (`x_312586_automot_0`) appears in Studio.
6. Grant the roles to your team:
   - `x_312586_automot_0.dealer_audit_reader` for read-only stakeholders
   - `x_312586_automot_0.dealer_auditor` for auditors
   - `x_312586_automot_0.dealer_audit_manager` for compliance leads
7. Open **Dealer Audit & Monitoring → Compliance Dashboard** in the navigator, then create your first checklist template.

## Documentation

The [reference manual](docs/manual.md) covers:

- [Data model and lifecycles](docs/manual.md#data-model)
- [Scoring engine](docs/manual.md#scoring-engine)
- [Risk tier derivation](docs/manual.md#risk-tier-derivation) and [manual pinning](docs/manual.md#pinning-a-tier-manually)
- [Automation: business rules, jobs, events and notifications](docs/manual.md#automation)
- [Security model](docs/manual.md#security-model)
- [Dashboard and REST API](docs/manual.md#dashboard)
- [Development workflow and conventions](docs/manual.md#development-workflow)
- [Known limitations](docs/manual.md#known-limitations)

## Roadmap

Dealer Audit & Monitoring is at version 1.0.0. Next on the list: notifications when a dealer escalates to a `critical` tier, a stored rationale for each risk tier, a status filter on the at-risk dealers panel, and swapping in the platform's `@servicenow/react-components` on the dashboard. See [Known limitations](docs/manual.md#known-limitations) for the full list.

## How it was built

The app was generated with a ServiceNow build agent using the [ServiceNow SDK](https://www.servicenow.com/docs/bundle/zurich-application-development/page/build/servicenow-sdk/concept/servicenow-sdk.html) (Fluent), so all of its metadata was declared as code. This repository holds the instance's source-control export, which is what Studio imports.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security issue, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Jake Kegley
