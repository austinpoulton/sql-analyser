---
id: sa-fdvy
status: open
deps: [sa-l2fx]
links: []
created: 2026-03-25T08:38:22Z
type: task
priority: 0
assignee: Austin Poulton
parent: sa-qp1j
---
# Test release workflow end-to-end

Test with v0.1.0-test tag, verify all steps, document process.

## Acceptance Criteria

- Full workflow tested
- All error conditions tested
- Release process documented in RELEASING.md


## Notes

**2026-12-27T15:21:20Z**

2026-12-27: fixed CITATION.cff version parsing and the wheel audit, both of which would have failed. PyPI is now opt-in via PUBLISH_TO_PYPI. v0.1.0 will be the first real run.
