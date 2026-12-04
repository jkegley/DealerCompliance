# Security policy

Dealer Audit & Monitoring holds dealer compliance records, audit evidence and findings that can carry regulatory weight, so security reports are taken seriously.

## Reporting a vulnerability

Please **don't open a public issue** for a security problem. Use GitHub's private reporting instead: **Security → Report a vulnerability** on this repository.

Include:

- What you found and how to reproduce it (records, roles involved, ServiceNow release)
- What an attacker could read, change or bypass
- Any suggested fix

You'll get an acknowledgment within 5 business days.

## In scope

- ACL or role bypasses, such as a `dealer_audit_reader` creating or editing records, or a user without an app role reading dealer data
- Tampering with derived fields, such as setting an audit score, result, dealer rollup or risk tier by hand to bypass the server-side calculation
- State-transition bypasses, such as completing an audit without a reviewer or moving it to review with unanswered items
- Data exposure through the dashboard REST API (`/api/x_312586_automot_0/dealer_audit/dashboard`) or the email notifications

## Out of scope

- Issues in ServiceNow itself. Report those to ServiceNow.
- Misconfiguration on your own instance, such as granting `x_312586_automot_0.dealer_audit_manager` broadly
