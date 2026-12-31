# Proposed reproducible research protocol

This protocol is proposed for future work; it is not a claim all prior experiments followed every step.

1. **Define:** specify hypothesis, device class, ROM and kernel versions, one independent variable, workload, observation window and measurable success/failure thresholds.
2. **Preserve:** establish recovery and rollback options before experimental changes; use a dedicated test handset where feasible. Record baseline and avoid destructive changes on a daily-use device.
3. **Control:** record thermal, battery, charging, network and app states; match workload and warm-up sequence; avoid simultaneous interventions except when marked exploratory.
4. **Collect:** record frame timing/miss rate, process and memory pressure indicators, network events and boot health where authorized and accessible. Record missing data explicitly.
5. **Repeat:** target at least three comparable runs per condition; report median, range and sample count, not only best run. Record any failed run with reason.
6. **Analyze:** distinguish observations, correlations, hypotheses and causal evidence. Do not equate logical swap capacity with RAM, absence of a log match with absence of failures, or successful CI with safe deployment.
7. **Report:** publish sanitized summaries, negative results, limitations, upstream attribution and reproducibility requirements where permission permits.
8. **Decide:** retain, revise or roll back; mark untested gates NOT VERIFIED. No forced upgrade or guaranteed improvement.

The blank CSV is a data collection template, not measured data.
