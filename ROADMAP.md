# 90-day research roadmap

**Start:** on an agreed funding or equipment availability date. Targets are proposed, not completed milestones.

| Window | Work | Acceptance criteria |
|---|---|---|
| Days 1–15 | Hardware compatibility, recovery plan, evidence and source inventory | Baseline configuration, provenance checklist, test matrix and rollback plan recorded |
| Days 16–30 | Reproduce selected builds and baseline workloads | One documented reproducible build attempt, toolchain/configuration notes, three baseline runs per chosen workload where feasible; report failures |
| Days 31–45 | Controlled memory pressure and app eviction investigation | At least one controlled comparison with aligned observation windows; identify missing or inaccessible data |
| Days 46–60 | Frame timing and graphics investigation | At least one controlled comparison with repeated observations, median/range, confounders and negative results |
| Days 61–75 | Regression and network stability checks | Bounded monitoring, gate outcomes, rollback decision and documented unresolved issues |
| Days 76–90 | Closeout and approved dissemination | Sanitized research reports, evidence index, spending/milestone summary and reproducibility notes; share scripts/patches only after license and privacy review |

Minimum deliverable: a truthful, reproducible documentation package, including unsuccessful experiments and unresolved results. If hardware, permissions, data quality or sponsor terms prevent a test, record why and revise the plan in writing rather than fabricate a result.
