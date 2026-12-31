# Sanitized research findings

**Evidence level:** project-recorded observations from existing technical reports dated 24–30 December 2026. The source documents were reviewed and selected figures cross-checked against the existing reports on 31 December 2026; raw traces and devices were not independently rerun or independently validated for this portfolio. These are not independent laboratory certifications.

## R01 — Offline ROM and firmware comparison (24 Dec)
**Question:** Was a candidate ROM migration sufficiently understood to proceed?  
**Method recorded:** file-level comparison of five logical partitions, checksum validation of 19 prior audit evidence entries, and firmware partition comparisons.  
**Results recorded:** 10,567 identical entries; 234 changed entries (181 modified, six added, 47 removed). Seventeen firmware partitions were byte-identical. The kernel configuration comparison reported 6,523 matching lines.  
**Limitations:** xattrs and SELinux labels were not compared by the ext4 parser; validation was not an independent external cross-check. Matching configurations or firmware do not establish equivalent kernel implementation. Exact integrated source could not be resolved at that stage.  
**Decision:** HOLD the candidate migration at that stage pending additional evidence. This was a historical decision, not a claim about the current installed ROM.

## R02 — Network reliability and application eviction (24 Dec)
**Question:** Could network drops and background application loss be attributed to a single cause?  
**Observations recorded:** four historical network crashes were reported by the operator. Available diagnostic permissions restricted access to kernel and vendor logs. The research could not establish a modem subsystem restart cause. Historical ApplicationExitInfo records included 1,989 entries categorized as low-memory exits; the diagnostic report also records low-watermark eviction messages. One separate memory snapshot had available memory and swap remaining.  
**Limitation:** snapshots are not time-aligned proof of the trigger, and historical exit records are not a count of distinct crash incidents. The relationship between memory pressure accounting and application kills remains a hypothesis.  
**Decision:** preserve rollback options and collect timestamp-aligned evidence before claiming a fix.

## R03 — Frame timing and graphics workload (26–28 Dec)
**Question:** Was memory reclaim the sole dominant source of scrolling hitches?  
**Observations recorded:** trace reports identify shader compilation/cache-related stalls and intra-app CPU contention as plausible competing contributors. A later notification-shade blur comparison records SurfaceFlinger misses per 1,000 frames changing from 10.16 to 0.62, with SystemUI graphics PSS reduced by 42.1 MiB in that sampled workload.  
**Limitation:** single-device, workload-specific observations; no independent replication or confidence interval. A multi-intervention experiment was not treated as isolating the effect of each change. Cold-start swap warm-up may confound reclaim metrics.  
**Decision:** investigate graphics work and app contention separately from memory pressure. Do not claim a universal scrolling improvement or recommend disabling accessibility.

## R04 — v0.7-series bounded deployment checks (30 Dec)
**Question:** Did candidate builds pass immediate boot and device sanity checks?  
**Observations recorded:** separate v0.7.0 and v0.7.1 deployment reports document boot-time checks and basic runtime observations. The reports label approximately 5 GiB of logical swap as ZRAM and record SwapTotal of 5,242,876 kB. This is not extra physical RAM; the cited SwapTotal alone does not establish the swap backing. The reports marked certain VM settings as PASS despite diagnostic permission denials. For this portfolio, those settings are classified NOT VERIFIED; their runtime values were not measured.  
**Limitation:** the reports are bounded checks, not long-duration reliability, a complete security audit, or independent verification of physical devices. A CI build alone does not verify a deployment.  
**Next step:** controlled repeated runs, longer monitoring and clear PASS/FAIL/NOT-VERIFIED classifications.

A separate v0.7.1 source and CI audit confirms successful patch application and compilation (B05); it does not independently establish runtime improvement. See [build evidence](BUILD_EVIDENCE.md).

## Research principle
A negative or inconclusive result is valuable. Each future public report should state device class and workload, baseline and intervention, measurement window, repeat count, raw-data availability, confounders, limitations and rollback decision. No private device logs or proprietary components are distributed here.
