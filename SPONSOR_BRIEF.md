# Project HOPE | Sponsorship brief

**Applicant:** StormySoul, independent researcher in India  
**Public profile:** https://github.com/StormySoul  
**Request:** Research grant support or in-kind development equipment for a proposed 90-day program

## The problem
Resource-constrained Android devices can encounter memory pressure, UI stutter and regressions after software changes. Comparing kernels and ROMs safely takes time, storage, compute resources and a dedicated test handset. Limited existing hardware constrains build throughput and repeatable device testing.

## Existing work
Five selected CI jobs confirm successful baseline, diagnostic, v0.7.0 and v0.7.1 builds. Both v0.7-series jobs have artifact listings. For v0.7.1, an upstream comparison reviewed seven patches touching 17 distinct source files (173 additions and 140 removals across the patch diffs), documenting targeted memory, resource management and CPU frequency changes. This verifies completion and metadata, not independent binary or device validation. Existing research records document an offline ROM comparison, investigations of memory and network symptoms, and bounded UI and device validation. The project reports negative findings and limitations rather than asserting a cure for every regression. See [build evidence](BUILD_EVIDENCE.md), [research findings](RESEARCH_FINDINGS.md) and [verified upstream provenance](UPSTREAM_ATTRIBUTION.md).

## What support would enable
A Linux-capable development laptop and a separate compatible Android test device would enable repeatable builds, offline image comparisons, controlled traces and recovery-safe validation without compromising the daily-use handset.

## Proposed outputs
- A documented baseline and comparison protocol with reproducible workload definitions.
- A sanitized CI evidence index and attribution/source provenance review.
- Controlled performance and reliability investigations, with limitations and regression reporting.
- A 90-day closing report and shareable scripts or patches only where licensing and safety permit.

Detailed budget and eligible expense categories are available privately to interested sponsors. Refurbished or suitable loan equipment is welcome if the total cost to the researcher is zero. Written correspondence and documentation are preferred for evaluation.

The proposed [90-day roadmap](ROADMAP.md) defines acceptance criteria for baseline builds, controlled comparisons and a closing report. No grant has been represented as awarded. The sponsor receives no implied endorsement, ownership of third-party code, guaranteed improvement or exclusive rights.
