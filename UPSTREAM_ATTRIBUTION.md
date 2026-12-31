# Upstream attribution and provenance

Project HOPE credits the original developers and contributors. The maintainer integrates, modifies, diagnoses and evaluates upstream-derived software; original authorship of the Linux or Android kernel is not claimed.

## Verified upstream references

The source references below were read from the workflow definitions at the historical build commits for B01–B05 and from the separate public E404 build workflow. The three pinned upstream commits were independently resolved through GitHub on 31 December 2026.

| Evidence or component | Upstream credit | Verified source reference |
|---|---|---|
| B01, B03, B04, B05 — baseline, diagnostic and unified build workflows | [Danda420/kernel_xiaomi_sm8250](https://github.com/Danda420/kernel_xiaomi_sm8250) and its upstream contributors | [Pinned upstream commit 01cbd21](https://github.com/Danda420/kernel_xiaomi_sm8250/commit/01cbd2157daa54b46154be5c5c7ef5ff6a283a15) |
| B02 — LineageOS baseline comparison | [LineageOS/android_kernel_xiaomi_sm8250](https://github.com/LineageOS/android_kernel_xiaomi_sm8250) and its upstream contributors | [Pinned upstream commit 71b13e6](https://github.com/LineageOS/android_kernel_xiaomi_sm8250/commit/71b13e62f057a649b77fe4062feb73ee72ad609c); workflow fallback branch lineage-23.2 |
| Separate E404-derived build project | [kvsnr113/xiaomi_sm8250_kernel_e404](https://github.com/kvsnr113/xiaomi_sm8250_kernel_e404) and its upstream contributors | [Pinned upstream commit fed88a6](https://github.com/kvsnr113/xiaomi_sm8250_kernel_e404/commit/fed88a6024cd4d46c52eda607a95d97d7371ba81) reference verified in the separate E404 build workflow |
| Foundational kernel | [Linux kernel contributors](https://www.kernel.org/) | Original notices, individual file licensing and applicable exceptions remain in force |
| Android ecosystem and Clang toolchain | [Android Open Source Project](https://source.android.com/), [AOSP Clang prebuilts](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86) | Selected workflow definitions reference AOSP Clang; B04 and B05 record successful fetch of r547379 |
| HOPE-specific work | StormySoul | Build orchestration, integration and diagnostic evaluation supported by private project records; individual patch authorship and AI assistance require further audit before source distribution |

The pinned workflow inputs and successful build jobs are verified; this is not a byte-level verification of a resulting kernel image. E404 is a distinct upstream-derived project configured for reproducible builds, not the entire HOPE research repository. Credit the repository owners and their contributor histories rather than inferring sole individual authorship or endorsement.
 
## HOPE v0.7.1 — upstream comparison
The v0.7.1 workflow uses the same verified pinned Danda420 upstream revision listed for B05. The seven reviewed patch files introduce changes in 17 distinct source files (20 diff entries; 173 added and 140 removed lines cumulatively). Source-context checks support the relationship to the pinned upstream. The series covers synchronous memory reclaim cleanup, PCIe MSI resource leakage mitigation, release identification, memory/ZRAM/reclaim and application-retention tuning, removal of a compression-worker implementation, schedutil frequency hysteresis and camera memory heap management. These describe changes and intended behavior, not independently proven fixes. The upstream tree remains foundational; the review does not establish individual patch authorship, uniqueness against every other kernel, or a byte-level audit of the compiled artifact.

For future source or binary distribution, review exact source lineage, patch authorship, license notices, toolchain materials and third-party dependencies per file and per release. This documentation-only portfolio contains no kernel source, patches, binaries or proprietary firmware.
