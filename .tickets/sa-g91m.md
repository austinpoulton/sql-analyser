---
id: sa-g91m
status: open
deps: [sa-te4r]
links: []
created: 2026-03-25T09:02:18Z
type: task
priority: 1
assignee: Austin Poulton
parent: sa-2rds
---
# Test Dependabot integration

Enable Dependabot, trigger manual check, verify CI runs on PRs.

## Acceptance Criteria

- Dependabot PRs trigger CI
- All security checks run
- Merge process documented


## Notes

**2026-12-27T15:21:20Z**

2026-12-27: Dependabot ran weekly but never opened a PR, because the pip ecosystem ignores uv.lock. Switched to the uv ecosystem; close once a PR arrives and CI runs on it.
