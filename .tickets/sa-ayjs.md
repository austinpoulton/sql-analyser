---
id: sa-ayjs
status: open
deps: []
links: []
created: 2026-12-27T15:21:20Z
type: bug
priority: 1
assignee: Austin Poulton
tags: [analyser]
---
# Find the cause of 'Unresolved alias' warnings on UNION queries

The alias-warnings branch (unmerged, 2 commits) adds a complex UNION test and a write-up. The write-up suggests lowering the log level but did not find the cause. Check whether the UNION's outer scope re-reads columns from its SELECT arms without their aliases.

## Acceptance Criteria

- Cause identified
- Fixed, or log level changed with a documented reason
- complex_union_implicit_joins test merged to main

