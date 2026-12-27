---
id: sa-eod8
status: open
deps: []
links: []
created: 2026-12-27T15:21:20Z
type: feature
priority: 1
assignee: Austin Poulton
tags: [FR-005]
---
# FR-005: Type inference

Infer column data types: aggregates to numeric, CAST to target type, otherwise varchar. Write features/07-type-inference/PRD.md first.

## Acceptance Criteria

- PRD reviewed, TODO and tickets created
- SUM(amount) gives numeric; CAST(d AS date) gives date
- Tests cover conflicting types

