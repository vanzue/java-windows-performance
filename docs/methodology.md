# Measurement methodology

This defines requirements for future studies. It does not certify any existing
measurement; raw study artifacts have not been imported.

## Define the workload before measuring

Record the source revision, selected modules, dependency state, toolchain
versions and hashes, native process architecture, JVM options, and exact
commands. State whether tests are compiled, executed, or skipped.

Define separate boundaries for preparation, clean, build, test execution,
packaging, and application runtime. A build command can contain several of
these phases; name the reported metric accordingly.

For cross-platform comparisons, document filesystem placement, virtualization,
available resources, and differences that cannot be controlled. Equal version
strings alone do not prove equal toolchains or equivalent work.

## Design and retain the experiment

- Predeclare repetitions, run order, warm-up handling, and failure policy.
- Run competing configurations serially on the same host; balance order when
  comparing conditions.
- Preserve every attempted run and its status. Exclude samples from a primary
  comparison only with a documented reason, not because of their timing.
- Keep different hardware, configurations, instrumentation modes, and
  materially changed environments in distinct studies.
- Report individual observations and variability. State the assumptions and
  limits of any confidence interval.

## Check that the work is comparable

Verify inputs, effective commands, actual compilation scope, and output
correctness. Hash comparable outputs where appropriate; explicitly distinguish
class-file equivalence from archive-container byte equivalence.

Record environment changes and interventions. Do not silently change security
settings, power plans, caches, toolchains, or workload semantics.

## Account for time without double counting

- Keep wall time, process CPU time, thread CPU time, and sample counts distinct.
- Do not add a parent's child-process wait to the child's execution time.
- Do not add parallel worker durations as if they were elapsed build time.
- Use exclusive intervals or a documented hierarchy for nested operations.
- Associate asynchronous waits with their actual tasks when making
  critical-path claims.
- Reconcile the breakdown with total elapsed time, preserving unmeasured
  boundaries and unknown costs as explicit residuals.

Numerical reconciliation locates time; it does not by itself establish the
underlying operating-system cause.

## Treat observers as part of the experiment

Record observer versions, hashes, options, event loss, and coverage.
Bracket diagnostic runs with uninstrumented controls where feasible. Test
observers for changes to outputs, work performed, and timing.

Do not pool diagnostic timings with baseline samples. Separate instrumentation
cost from environment drift where the evidence permits; otherwise state that
the contributions remain unresolved.

## Validate optimization proposals

A hotspot is not a measured improvement. Compare an explicit baseline and
candidate under matched conditions, verify correctness and semantics, and
measure end-to-end effects rather than only an optimized micro-operation.

Distinguish proposed, implemented, measured, and upstream-delivered changes.
Do not infer runtime, energy, or security outcomes from build-time results.

## Preserve provenance without publishing private data

Export only reviewed, relevant artifacts. Redact identifying paths, machine
names, private endpoints, and credentials. Retain the original artifact hashes
separately from hashes of sanitized exports, without committing the originals.

Keep corrections visible and link superseded findings to their replacements.
