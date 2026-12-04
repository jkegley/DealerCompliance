# Changelog

Notable changes to Dealer Audit & Monitoring are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions match the scoped app's version.

## [Unreleased]

### Added

- MIT license, contributing guide, changelog, security policy and issue and PR templates
- Project landing page in `docs/` for GitHub Pages
- Install instructions in the README

### Changed

- The README is now a short overview. The full technical reference moved to [`docs/manual.md`](docs/manual.md).

## [1.0.0] - 2026-12-02

### Added

- First release of the scoped app `x_312586_automot_0`:
  - Dealer, Dealer License, Audit Checklist Template, Checklist Template Item, Dealer Audit, Audit Checklist Response, Audit Finding and Dealer Compliance Metric tables, with forms, lists and related lists
  - `AuditScoreUtil` script include for checklist generation, weighted scoring, automatic findings, dealer rollups and metric snapshots
  - 11 business rules, including audit state-transition guardrails, plus 3 audit UI actions
  - Daily compliance monitoring and monthly metric snapshot scheduled jobs
  - 7 events with matching email notifications
  - Reader, auditor and manager roles with 32 table ACLs
  - Compliance Dashboard React UI page backed by a scoped Scripted REST API
- Derived dealer risk tier, recalculated from compliance score and open findings during each dealer rollup
- **Risk Tier Manually Set** checkbox, which pins a manually chosen tier and blocks recalculation

### Fixed

- Dealer `email` and `website` columns silently truncated values at 30 characters. They now allow 100 and 1024 characters.
