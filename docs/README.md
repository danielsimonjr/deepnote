# docs/ index

This folder holds two kinds of documentation:

1. **Product documentation** — the 160+ markdown pages at the top level of
   `docs/` (from `acceptable-use-policy.md` to `workspaces.md`) are the
   Deepnote product docs (the same pages published at
   [deepnote.com/docs](https://deepnote.com/docs)). `docs/index.md` is the
   welcome/landing page. These mirror the product website and are not about
   this repository's code; edit them only to reflect product changes.
2. **Repository development docs** — the `planning/` and `analysis/` directories.

| Path                                                                                     | Contents                                                                                                                                                                                            | Status                                                                |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [`planning/PHASE_1_REFACTORING_PLAN.md`](planning/PHASE_1_REFACTORING_PLAN.md)           | 8-sprint refactoring plan (date-range consolidation, block dispatcher registry, template extraction, schema unification, string escaping, integration tests, duplicate code removal, JSDoc/exports) | Active — no sprint executed yet                                       |
| [`planning/IMPROVEMENT_PLAN.md`](planning/IMPROVEMENT_PLAN.md)                           | Monorepo improvement phases (validation, test coverage, code quality, docs)                                                                                                                         | Partially shipped — completed sections struck with commit refs        |
| [`analysis/Comprehensive_Codebase_Review.md`](analysis/Comprehensive_Codebase_Review.md) | Snapshot codebase review (test coverage, security, dependencies)                                                                                                                                    | Partially shipped — completed recommendations struck with commit refs |

Completed plans are archived to `docs/archive/` (created on first archive; the
directory does not exist yet — no plan has fully shipped as of 2026-12-28).
