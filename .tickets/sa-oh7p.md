---
id: sa-oh7p
status: open
deps: []
links: []
created: 2026-12-27T15:21:20Z
type: chore
priority: 3
assignee: Austin Poulton
tags: [release]
---
# Configure PyPI trusted publishing

Register trusted publishers on PyPI and TestPyPI, create the production environment with a required reviewer, then set PUBLISH_TO_PYPI=true. See RELEASING.md.

## Acceptance Criteria

- A version tag publishes to TestPyPI, then PyPI after approval

