---
id: sa-6qmx
status: open
deps: [sa-ns1j, sa-f2et, sa-bvvf]
links: []
created: 2026-03-25T08:36:14Z
type: task
priority: 0
assignee: Austin Poulton
parent: sa-8ywn
---
# Test security workflows

Trigger scheduled scan manually. Test with intentional vulnerability. Verify SARIF uploads.

## Acceptance Criteria

- All scans run successfully
- Security tab populated
- Vulnerability detection works
- False positives documented


## Notes

**2026-12-27T15:21:20Z**

2026-12-27: found that pip-audit and pip-licenses were scanning their own tool environments, not this project. Fixed on chore/housekeeping-v0.1.0.
