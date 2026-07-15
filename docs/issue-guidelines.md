# Issue guidelines

This guide explains how to choose an issue form and how the recommended labels can be used during triage.

## Choose the right form

- **Bug report:** A reproducible problem or unexpected behavior.
- **Feature request:** A new capability motivated by a user problem or workflow.
- **Improvement:** A change to an existing feature, workflow, interface, document, accessibility experience, or performance characteristic.
- **Support request:** A usage question or troubleshooting request.

Search first, use the smallest useful description, and remove credentials, tokens, private repository URLs, email addresses, usernames, proprietary code, and other sensitive information.

## Recommended labels

| Label | Use |
| --- | --- |
| `bug` | A reproducible defect or unexpected behavior. |
| `enhancement` | A request for a new capability. |
| `improvement` | A proposed change to an existing experience or behavior. |
| `support` | A usage question or troubleshooting request. |
| `documentation` | Documentation content, structure, or discoverability. |
| `accessibility` | Accessibility-related behavior or improvement. |
| `performance` | Responsiveness, resource use, or other performance concerns. |
| `security` | Security-related work; public vulnerability details still belong in the private process. |
| `needs-triage` | The issue needs an initial maintainer review. |
| `needs-information` | More information is needed before the issue can be assessed. |
| `confirmed` | The reported behavior or need has been verified. |
| `duplicate` | The issue repeats an existing report or request. |
| `invalid` | The report does not describe actionable project work or does not meet repository requirements. |
| `wont-fix` | The project will not pursue the request in its current form. |
| `planned` | The work is accepted for a future planning horizon. |
| `in-progress` | Work is actively being carried out. |
| `blocked` | Work cannot proceed until a dependency or decision changes. |
| `good-first-issue` | A scoped task suitable for someone new to the project or repository. |

Labels describe the current state of an issue; they do not replace a clear issue description or a maintainer decision.

## Suggested triage flow

1. Confirm that the issue uses the most suitable form and contains no sensitive information.
2. Keep `needs-triage` while the report is awaiting initial review.
3. Add `needs-information` when a specific follow-up is required.
4. Add `confirmed`, an area label, or a status label as evidence and planning develop.
5. Use `duplicate`, `invalid`, or `wont-fix` with a short explanation when closing for one of those reasons.

Security-sensitive reports should be redirected to the private process in [SECURITY.md](../SECURITY.md), not investigated through public issue comments.
