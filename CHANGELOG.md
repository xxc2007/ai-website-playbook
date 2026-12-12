# Changelog

## v2 - 2026-12-12

Updated to the current shape of the reference deployment: one small reader node (nginx + PostgreSQL + api + web) behind a CDN, several executor nodes including an idle-suspending sandbox, an English edition, and two sibling static sites on the same origin.

**Changed**

- Publishing now goes through branch + PR with strict required checks; the merge commit is the release object. Direct fast-forward publishing is described as an exception that depends on branch-protection settings.
- The changelog lives with the industry data (`industry/changelog.json`); version numbers are derived from it and tags are synced by a workflow.
- Deploy commands use `<APP>_SSH_TARGET` / `<APP>_SSH_KEY` placeholders and add `verify-config-drift.sh` to the acceptance steps.

**Added**

- SKILL.md: deploy hard rules (build on the deploying machine, never kill or overlap a deploy, confirm database headroom), executor-node updates, topology and connection budgets, sandbox keep-alive, reader resilience, same-origin multi-site and static-site release, English / multi-language operations, read-only security audit.
- `references/topology-and-roles.md`: role table, connection budget, role windows, what not to run on the reader node, three-layer sandbox keep-alive, model pools, out-of-band access.
- `references/reader-resilience.md`: defence layers, shared cache, triage order, rate limits, periodic-job budgets, the `ALTER SYSTEM` override layer.
- `references/multi-site-static-release.md`: same-origin isolation, response headers and CSP, edge nginx as code, atomic symlink release, byte budgets.
- `references/i18n-operations.md`: strict mode, paired switches, queue priorities, visible-text acceptance.
- `references/incident-cases.md`: 24 new cases (19–42), from the reader avalanche and cache gaps to silent idle workers, frozen sandboxes, login lockout and audit numbers that were wrong until re-measured.
- `references/security-review-checklist.md`: sections K–Q (dependencies and platform settings, response headers and CSP, same-origin isolation, sessions and login, systemd hardening, repository weight, read-only audit method).

## v1 - 2026-11-21

Initial release: the playbook for a single-VPS deployment — build and verification ladder, three-way sync deploy, systemd / pool / timer operations, performance governance cases, cleanup discipline, browser acceptance.
