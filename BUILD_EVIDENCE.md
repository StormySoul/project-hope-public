# Build evidence index

**Evidence classification:** connected GitHub API records reviewed 31 December 2026; selected builds, not a full historical audit. The five selected runs, build jobs and artifact listings were rechecked on the same date. Original private CI links and commit identifiers are withheld; independently resolvable public upstream pins are listed in [upstream attribution](UPSTREAM_ATTRIBUTION.md). The records establish build job outcomes, not the safety or runtime performance of the resulting kernel.

| ID | Workflow/build purpose | Job result | Artifact record |
|---|---|---|---|
| B01 | HOPE v0.1 baseline kernel | Completed / success | No artifact returned by queried endpoint |
| B02 | HOPE v0.2 LineageOS baseline kernel | Completed / success | No artifact returned by queried endpoint |
| B03 | HOPE v0.1-D diagnostic kernel | Completed / success | No artifact returned by queried endpoint |
| B04 | HOPE v0.7.0 build, using the historical v0.5 unified-kernel workflow | Completed / success | One artifact listed, 30,245,712 bytes; non-expired at review time | 
| B05 | HOPE v0.7.1 build, using the historical v0.5 unified-kernel workflow | Completed / success | One artifact listed, 30,243,471 bytes; non-expired at review time |

The build labels above are descriptive summaries of the historical workflow names. The B04 version label is supported by the workflow's artifact name and project deployment report; the historical workflow title still identifies v0.5. For B04 the CI job step status records successful dependency setup, pinned-source fetch, patch verification/application, AOSP Clang r547379 fetch, kernel configuration/build, workflow-specific configuration checks and artifact upload. This establishes reported CI step completion only; no independent binary audit, signature verification or fresh reproduction was performed.

## B05 — v0.7.1 contribution audit
CI records show successful pinned-source fetch, patch verification/application, AOSP Clang r547379 fetch, kernel configuration/build and artifact upload. Seven checked-in patch files were reviewed against the pinned upstream source: 20 diff entries across 17 distinct source files, with 173 added and 140 removed lines cumulatively across those patch diffs. Counts exclude workflow and configuration preparation and are not final-tree net changes. Original blob prefixes matched for 15 distinct files before their first patch; the remaining two ION files matched original patch context, with a two-line offset in one case.

The workflow's source-manifest template retained older patch labels; the patch identities used in this audit come from the executed workflow definition and checked-in patch files. Generated manifest contents were not independently inspected. Updating the manifest template is a future task. The successful build is not evidence that all defects are fixed, and no independent binary or runtime verification was performed for this audit.

## Release discipline
A build is not a release. Before a reproducible public release, record the exact upstream commit, toolchain version, patch series, configuration, build instructions, results and output checksums; review all rights and dependencies; validate runtime separately. Failed runs and regressions should also be documented. No binaries are included in this portfolio.
