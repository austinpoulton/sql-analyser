---
id: sa-dzmy
status: open
deps: []
links: []
created: 2026-12-27T15:21:20Z
type: feature
priority: 2
assignee: Austin Poulton
tags: [FR-007]
---
# FR-007: Output column lineage

Populate AnalysisResult.output_columns from the root SELECT, in lineage.py. Write a PRD first.

## Acceptance Criteria

- PRD reviewed
- Aliases map to source table, column and transforms, including through CTEs
- Tests added in test_lineage.py

