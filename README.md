# Java performance on Windows

Reproducible investigations of Java build and runtime performance on Windows,
with explicitly scoped cross-platform controls and evidence-backed optimization
proposals.

**Status: methodology templates and draft research reports.** Raw study
artifacts, traces, and runnable measurement tools have not been imported.
A PetClinic confirmation narrowed the Windows/Mac test gap by 1.407 s with
Tier 1 in the Surefire fork only. The newer full-volume diagnostic has not
established another optimization.

## Reading guide

- [Apache Dubbo: narrowing the Windows/WSL2 build gap, 4 December 2026](docs/investigations/2026-12-04-dubbo-build-gap.md):
  from forked javac and repeated Git calls to an optimized ReFS build; paired results,
  output-equivalence checks, and the remaining file-open and path-resolution costs.
- [PetClinic Windows/Mac progress, 1 December 2026](docs/investigations/2026-12-01-petclinic-full-volume.md):
  verified change, remaining build and startup gaps, five-round volume baselines,
  Windows trace acceptance, and the missing Mac diagnostic.
- [Research results and performance gaps, 9 November 2026](docs/investigations/2026-11-09-java-windows-performance-summary.md):
  PetClinic and Dubbo baselines, HOBL workload reruns, gap attribution,
  observer corrections, and unresolved questions.
- [PetClinic HOBL and Dev Drive comparisons](docs/investigations/2026-11-09-petclinic-hobl-comparison.md):
  Windows NTFS, WSL2, partial and full Dev Drive placement, and retained
  run-to-run variability.
- [Methodology](docs/methodology.md): measurement boundaries, comparability,
  accounting, and publication rules.
- [Findings](docs/findings.md): the future index of supported, provisional, and
  withdrawn conclusions.
- [Optimization ideas](docs/optimization-ideas.md): hypotheses and their
  validation requirements, separate from measured improvements.
- [Benchmark contracts](benchmarks/README.md): what each workload must pin.
- [Results policy](results/README.md): immutable, sanitized experiment snapshots.

## Organization

```text
benchmarks/             Pinned workload definitions
docs/
  methodology.md       Shared measurement and interpretation rules
  findings.md          Findings index and corrections
  optimization-ideas.md Hypotheses, validation plans, and delivery status
  investigations/      Detailed reports for individual investigations
scripts/               Future runners, tracing, analysis, and export tools
results/               Reviewed, sanitized evidence grouped by study
patches/               Future minimal optimization candidates
tests/                 Future measurement and analysis regression tests
```

Keep build time, test execution, and application runtime performance separate.
A faster build does not establish faster application execution. WSL2 results
must be identified as WSL2, not described as bare-metal Linux measurements.

Every reported result should lead to its experiment definition, measurement
mode, retained samples, correctness checks, and limitations. Diagnostic traces
locate costs; matched uninstrumented runs establish performance changes.

## Publication boundary

Do not commit machine-wide traces, credentials, personal paths, dependency
caches, installed toolchains, or build outputs. Publish only reviewed,
workload-specific evidence. Local raw artifacts remain outside the published
results.

## Reference

The organization is informed by
[marcpems/OpenCV-perf-tests](https://github.com/marcpems/OpenCV-perf-tests):
separate reproducible experiments, evidence, interpretation, and upstream
patches. This is not a fork; no code or results from that repository are included.

## License

No license has been selected yet.
