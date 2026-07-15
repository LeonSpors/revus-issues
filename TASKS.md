# Tasks

## Backlog

None.

## Planned

### REPO-002 — Review public issue-tracker operation

**Status:** Planned  
**Priority:** Medium  
**Dependencies:** Public repository feedback  
**Related files:** `README.md`, `docs/issue-guidelines.md`

Review the forms, label usage, and guidance after the tracker has received real community feedback.

**Completion criteria**

- Common report patterns are reviewed.
- Guidance and forms are updated where the evidence supports a change.
- Any change is recorded in `HISTORY.md` and a Git commit.

## In Progress

None.

## Completed

### REPO-001 — Initialize the public issue tracker

**Status:** Completed  
**Priority:** High  
**Dependencies:** None  
**Related files:** `.gitignore`, `LICENSE`

Initialize a clean Git history and establish baseline repository files.

**Completion criteria**

- The repository has a `main` branch.
- Git commits use the requested author name and configured global email.
- An MIT license is present.
- Local configuration and generated files are ignored.

**Completed:** 2026-07-15

### DOC-001 — Add the public tracker README

**Status:** Completed  
**Priority:** High  
**Dependencies:** REPO-001  
**Related files:** `README.md`

Explain the repository purpose, scope, issue forms, support path, security path, status, labels, and license.

**Completion criteria**

- The README explains that application source code is not stored here.
- Required public links and placeholders are present.
- Bug, feature, improvement, support, security, and community guidance is discoverable.

**Completed:** 2026-07-15

### ISSUE-001 — Create bug report form

**Status:** Completed  
**Priority:** High  
**Dependencies:** REPO-001  
**Related files:** `.github/ISSUE_TEMPLATE/bug_report.yml`

Create a structured form for reproducible bug reports with environment, reproduction, evidence, and confirmation fields.

**Completion criteria**

- Required environment fields exist.
- Reproduction steps, expected behavior, and actual behavior are required.
- Sensitive-data and duplicate-search confirmations are required.
- Default labels are configured.

**Completed:** 2026-07-15

### ISSUE-002 — Create feature, improvement, and support forms

**Status:** Completed  
**Priority:** High  
**Dependencies:** REPO-001  
**Related files:** `.github/ISSUE_TEMPLATE/feature_request.yml`, `.github/ISSUE_TEMPLATE/improvement.yml`, `.github/ISSUE_TEMPLATE/support_request.yml`

Create structured forms for new feature proposals, changes to existing experiences, and usage questions.

**Completion criteria**

- Each form collects the fields required for its issue type.
- Feature and improvement forms capture the problem, desired outcome, and context.
- The support form distinguishes Git questions from Revus questions and excludes security reports.
- Default labels are configured.

**Completed:** 2026-07-15

### REPO-003 — Configure issue intake

**Status:** Completed  
**Priority:** High  
**Dependencies:** ISSUE-001, ISSUE-002  
**Related files:** `.github/ISSUE_TEMPLATE/config.yml`

Disable blank issues and provide links for security, website, documentation, and discussions.

**Completion criteria**

- Blank issues are disabled.
- Security reports are directed away from public issues.
- Website and documentation links are available.

**Completed:** 2026-07-15

### DOC-002 — Add contribution, support, security, and community guidance

**Status:** Completed  
**Priority:** High  
**Dependencies:** DOC-001  
**Related files:** `.github/CONTRIBUTING.md`, `.github/SUPPORT.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `docs/issue-guidelines.md`

Document how to submit useful issues, ask for support, report vulnerabilities privately, and participate constructively.

**Completion criteria**

- Required contribution and support topics are covered.
- Public vulnerability reporting is explicitly prohibited.
- Recommended labels and triage flow are documented.

**Completed:** 2026-07-15

### DOC-003 — Record repository tasks and implementation history

**Status:** Completed  
**Priority:** Medium  
**Dependencies:** REPO-001, DOC-001, ISSUE-001, ISSUE-002, REPO-003, DOC-002  
**Related files:** `TASKS.md`, `HISTORY.md`

Maintain a source of truth for setup work and a human-readable history separate from Git commits.

**Completion criteria**

- Tasks have IDs, status, priority, dependencies, criteria, related files, and completion dates.
- Backlog, planned, in-progress, and completed sections are present.
- Initial setup history is recorded.

**Completed:** 2026-07-15

### REPO-004 — Publish the public GitHub repository and recommended labels

**Status:** Completed  
**Priority:** High  
**Dependencies:** DOC-003  
**Related files:** `TASKS.md`, `HISTORY.md`, `.github/ISSUE_TEMPLATE/config.yml`

Create `LeonSpors/revus-issues` as a public repository, push the validated `main` branch, and create the recommended labels when GitHub access is available.

**Completion criteria**

- The remote repository is public and named `revus-issues`.
- The local `main` branch is pushed and tracks the remote.
- The recommended labels exist with clear descriptions.
- Publication is recorded in `TASKS.md`, `HISTORY.md`, and a Git commit.

**Completed:** 2026-07-15
