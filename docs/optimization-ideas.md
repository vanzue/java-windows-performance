# Optimization ideas

Candidate directions are described in the
[draft research summary](investigations/2026-11-09-java-windows-performance-summary.md).
No workload optimization has a validated performance improvement yet; detailed
proposal entries remain to be populated here.

Use the following structure for each future proposal:

1. **Hypothesis:** the operation or behavior believed to cause avoidable cost.
2. **Evidence:** linked findings and the limits of their attribution.
3. **Candidate:** the smallest intended change and its owning component.
4. **Invariants:** correctness, concurrency, error handling, security, and
   workload semantics that must remain unchanged.
5. **Experiment:** pinned baseline and candidate, timing boundaries, ordering,
   repetitions, observer controls, and success criteria.
6. **Outcome:** individual measurements, variability, correctness checks,
   regressions, and remaining uncertainty.
7. **Delivery:** patch, upstream discussion, and actual integration status.

Track proposals as proposed, investigating, implemented-unmeasured, measured,
rejected, or delivered. Do not label a suspected hotspot as an optimization
result, and do not equate a local patch with an upstream release.
