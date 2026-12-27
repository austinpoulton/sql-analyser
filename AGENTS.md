# AI Agent Instructions — SQL Analyser

## Project Overview

SQL Analyser deterministically extracts a source data model from a single SQL statement using sqlglot's AST and scope analysis. It does **not** execute, validate, or optimise SQL.

**Current state (v0.1.0):** table/column extraction, relationships, complexity metrics, model merging and rendering are implemented. Type inference, measure/dimension classification and output column lineage are **not** — see [Implementation Status](#implementation-status).

## Tech Stack

- **Python ≥ 3.12**, managed with **uv**
- **sqlglot** — SQL parsing and AST traversal
- **pydantic** — domain model classes (serialisation, validation)
- **Jinja2** — rendering templates (Mermaid ERD, DBML, Markdown report)
- **pytest**, **ruff**, **mypy** — testing, linting/formatting, type checking

`notebook` and `pandas` are development-only dependencies for local exploration. Do not import them from `src/`.

## Issue management and tracking
This project uses a CLI ticket system for task management. Run `tk help` when you need to use it.

**Important:** After completing a task, always update the corresponding ticket status to `closed` using the `tk` command.

## Feature Specifications
Feature specifications live in features/XX-feature-name/ where XX is increasing numbers like 01, 02. Typically we write a PRD.md (use best practices). After I have reviewed it, I will ask you to break down the PRD into a detailed TODO.md plan in the same directory.  This should contain all the tasks necessary to complete the feature. After creating the TODO, we should also create tickets (`tk --help`) to track the work. Tickets should be as complete as possible, with Acceptance Criteria, and have the dependencies linked.

## Feature Branch Workflow

**Critical:** For each new feature, you MUST:

1. Create a feature branch from `main` using the naming convention `feature/XX-feature-name` (matching the feature directory name)
2. Set up git commit hooks on the feature branch to enforce code quality:
   - Pre-commit hook must run linting checks
   - Pre-commit hook must run all tests (`uv run pytest`)
   - Commits should be blocked if either linting or tests fail
3. Work on all feature implementation in the feature branch
4. Only merge to `main` after all tests pass and the feature is complete


## Module Layout

```
src/sql_analyser/
├── __init__.py          # public API: analyse(), domain classes, __version__
├── domain.py            # Pydantic domain classes, enums, merge logic, render methods
├── analyser.py          # scope traversal, base table resolution, column extraction,
│                        #   relationship extraction (JOIN + WHERE)
├── metrics.py           # complexity metrics computation
└── templates/           # Jinja2 templates
    ├── mermaid_erd.j2
    ├── dbml.j2
    └── markdown_report.j2

tests/
├── conftest.py                # shared fixtures (parsed ASTs for test SQL)
├── test_domain_model.py       # domain classes, serialisation, merge logic (FR-009)
├── test_source_data_model.py  # table/column extraction (FR-001, FR-008)
├── test_relationships.py      # relationship extraction (FR-002)
├── test_metrics.py            # complexity metrics (FR-004)
└── test_rendering.py          # Mermaid ERD, DBML and Markdown output (FR-003)
```

> Planned modules: `lineage.py` and `test_lineage.py` (FR-007). Type inference (FR-005) belongs in `analyser.py`. Create modules when implementing a feature — do not create empty placeholder files.
>
> **Consolidation rationale:** Merge logic is tightly coupled to domain classes, so `domain.py` co-locates both. Table/column extraction and relationship extraction share the same scope traversal loop and alias resolution, so `analyser.py` handles both.

## Analysis Pipeline

The analyser processes a `sqlglot.Expression` through these stages:

```
sqlglot.Expression (input)
        │
        ▼
┌─────────────────────┐
│  traverse_scope()   │  Enumerate all scopes (root, CTEs, subqueries, unions)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Resolve base tables│  Walk scopes; resolve CTE/subquery aliases to physical tables
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Extract columns    │  For each base table, collect columns from all clauses
└────────┬────────────┘  (SELECT, WHERE, HAVING, ORDER BY, GROUP BY, JOIN ON)
         │
         ▼
┌─────────────────────┐
│  Infer data types   │  PLANNED (FR-005): aggregates→numeric, CAST→target type.
└────────┬────────────┘  Today every column is varchar
         │
         ▼
┌───────────────────────┐
│  Extract relationships│  From explicit JOINs and implicit WHERE equi-joins
└────────┬──────────────┘
         │
         ▼
┌──────────────────────┐
│  Build output lineage│  PLANNED (FR-007): map each SELECT alias to its source.
└────────┬─────────────┘  Today output_columns is always empty
         │
         ▼
┌─────────────────────┐
│  Compute metrics    │  AST node count, scope count/types
└────────┬────────────┘
         │
         ▼
   AnalysisResult (output)
```

## Implementation Status

| FR | Feature | Status | Where | Feature directory |
|---|---|---|---|---|
| FR-009 | Domain model, JSON serialisation, merge | ✅ Complete | `domain.py` | `features/01-domain-model` |
| FR-001, FR-008 | Table/column extraction, wildcard detection | ✅ Complete | `analyser.py` | `features/02-core-extraction` |
| FR-002 | Relationships (JOIN, implicit WHERE, through CTEs) | ✅ Complete | `analyser.py` | `features/03-relationships` |
| FR-004 | Complexity metrics | ✅ Complete | `metrics.py` | `features/04-metrics` |
| FR-003 | Rendering (Mermaid, DBML, Markdown report) | ✅ Complete | `domain.py`, `templates/` | `features/05-rendering` |
| — | CI, security scanning, releases | ✅ Complete | `.github/workflows/` | `features/06-cicd-setup` |
| FR-005 | Type inference | Planned — next | `analyser.py` | — |
| FR-006 | Measure/dimension/attribute classification | Planned | — | — |
| FR-007 | Output column lineage | Planned | `lineage.py` | — |

The `OutputColumn` and `ColumnClassification` classes exist in `domain.py`, but nothing populates them yet.

When a feature has a `PRD.md`, treat it as the source of truth over the spec for that feature's details.

## CI/CD and Releases

| Workflow | Runs on | Purpose |
|---|---|---|
| `ci.yml` | Every push, PRs to `main` | ruff, mypy, tests (3 OSes × Python 3.12/3.13), package build |
| `security.yml` | Pushes and PRs to `main`, weekly | pip-audit, Bandit, licence check, Trivy |
| `claude-review.yml` | PRs to `main` | Claude code review comments; needs an API key or OAuth token secret |
| `release.yml` | `v*.*.*` tags | Build, audit, install test, GitHub Release; PyPI is opt-in |

- The version lives in `pyproject.toml`, `CITATION.cff` and `src/sql_analyser/__init__.py`, and all three must match the tag. See [RELEASING.md](RELEASING.md).
- pip-audit blocks on runtime dependencies and only warns on development ones.

## Key Conventions

- Input is always a `sqlglot.Expression` (pre-parsed AST). Dialect handling is the caller's responsibility.
- CTEs and subqueries are resolved to **base tables**; the domain model never contains CTE aliases.
- Every column's data type is currently `varchar`. Once FR-005 is implemented, columns inside aggregates become `numeric` when inferable and explicit `CAST` types are honoured.
- `SELECT *` is flagged as an unresolved wildcard — never invent columns.
- Merging two `DataModel` instances: union of tables and relationships; columns matched by name with type-specificity resolution (non-`varchar` wins over `varchar`).

## Coding Style

- **Type hints** on all function signatures and return types. Use `list[X]` not `List[X]`.
- **Docstrings** on all public classes and functions (Google style).
- **Imports**: stdlib → third-party → local, separated by blank lines. Use `from __future__ import annotations` at the top of each module.
- **Naming**: `snake_case` for functions/variables, `PascalCase` for classes. No abbreviations in public API names.
- **No star imports** (`from x import *`).
- **Keep modules focused**: one responsibility per module, aligned with the module layout above.

## Domain Model

All classes are Pydantic models defined in `domain.py`, serialisable to/from JSON.

| Class | Key Fields | Notes |
|---|---|---|
| `ColumnUsage` | StrEnum: `SELECT`, `WHERE`, `HAVING`, `ORDER_BY`, `GROUP_BY`, `JOIN_ON` | Tracks which SQL clause a column was referenced in |
| `ColumnClassification` | StrEnum: `MEASURE`, `DIMENSION`, `ATTRIBUTE` | Output column classification |
| `QueriedColumn` | name, data_type (`"varchar"` default), usages (`set[ColumnUsage]`) | |
| `QueriedTable` | name, schema_name, catalog_name, columns, has_wildcard | `qualified_name` property joins non-empty parts with `"."` |
| `Relationship` | left_table, left_columns, right_table, right_columns | `canonical_key` property for symmetric deduplication |
| `DataModel` | tables, relationships | `merge(other)`, `render_mermaid()`, `render_dbml()` |
| `OutputColumn` | alias, source_table, source_column, transforms, classification | Column lineage tracking; not populated yet |
| `ComplexityMetrics` | node_count, scope_count, scope_types | AST complexity |
| `AnalysisResult` | data_model, output_columns, metrics | Returned by `analyse()`; `render_markdown_report(sql)` |

`QueriedTable` stores namespace parts separately (`name`, `schema_name`, `catalog_name`) mirroring sqlglot's `exp.Table` properties (`name`, `db`, `catalog`). The `qualified_name` computed property provides the dotted string (e.g. `"core_facts.orders"`) used for merge matching and Relationship references.

## Testing

```bash
uv run pytest
```

- Each implemented functional requirement must have unit tests. See [SQL-ANALYSER-SPEC.md](SQL-ANALYSER-SPEC.md) §6 and §8 for requirements and test patterns.
- Use **fixtures** in `conftest.py` for shared parsed ASTs — do not repeat SQL parsing in every test.
- Test both the happy path and edge cases (self-joins, `SELECT *`, nested CTEs, correlated subqueries).
- Assert on domain model objects, not string output. Rendering tests are separate.

**Critical:** After completing any implementation task, you MUST run all tests using `uv run pytest`. If test failures occur, you MUST NOT SKIP or ignore them. All test failures must be resolved before considering the task complete.

## Common Pitfalls

- Do not confuse CTE aliases with base tables — always resolve through scope analysis.
- Columns may appear only in `WHERE`, `HAVING`, or `ORDER BY` — they must still be captured in the source model.
- Self-joins: same table appears once in the model; the relationship references the same table on both sides.
- Implicit joins (`FROM a, b WHERE a.id = b.id`) must produce relationships, not just table references.
- When merging, conflicting non-`varchar` types should warn but not fail — prefer the left-hand operand.

## Reference

- Full specification: [SQL-ANALYSER-SPEC.md](SQL-ANALYSER-SPEC.md)
- Domain model & module plan: [docs/DOMAIN-MODEL-PLAN.md](docs/DOMAIN-MODEL-PLAN.md)
- Feature PRDs and plans: `features/XX-feature-name/`
- Contributing, releasing, security: [CONTRIBUTING.md](CONTRIBUTING.md), [RELEASING.md](RELEASING.md), [SECURITY.md](SECURITY.md)
