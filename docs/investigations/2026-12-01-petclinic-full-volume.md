# PetClinic: Windows/Mac progress, 1 December 2026

The largest gap in the current full-volume baseline is the independent `test`
command: **8.655 s**, or **67.9%** of the 12.751 s ReFS/APFS package-plus-test
gap. We have a usable detailed Windows recording, but **no matching Mac
recording**. There is no new verified optimization from this diagnostic.

## Current workload and baseline

PetClinic `6feeae0f13e0e258eedc99832416b42bb13779b1`, Microsoft JDK 25,
Maven 3.9.11, stock JVM policy and JaCoCo 0.8.13. Clean is outside the timers.
Offline `package -DskipTests` compiles and packages the application; a separate
offline `test` runs the tests. Do not remove repeat validation goals. JDK,
workspace, Maven cache, per-run home and temp are on the selected local
volume. Five retained rounds per placement, without the new method probes.
[Individual command times](../../results/2026-12-01-petclinic-full-volume/baseline.csv).

| Phase (mean seconds) | Windows ReFS | Mac APFS | W-M | Share of 12.751 s ReFS/APFS gap |
|---|---:|---:|---:|---:|
| Test | 15.770 | 7.115 | 8.655 | 67.9% |
| Package | 6.958 | 2.862 | 4.096 | 32.1% |
| Total | 22.728 | 9.977 | 12.751 | 100% |

The phase rows are additive; the total is not an extra phase. A separate
Windows NTFS baseline averaged 7.702 s package and 16.724 s test (24.426 s
total). These are separate placements/runs, not an isolated filesystem
optimization. Do not add the NTFS/ReFS difference to the Windows/Mac budget.

## What earlier experiments established

- **Verified configuration change:** in five paired rounds on the original
  workload, limiting only the Surefire test JVM to Tier 1 narrowed the test
  gap by **1.407 s** (14.6% of the default 9.654 s test gap). This is not a
  compiler speedup, and Tier 1 is not enabled in the new full-volume baseline.
- **Clean logs:** of an earlier 9.371 s test gap, 3.760 s preceded the test
  JVM and 5.557 s fell between JVM start and the last Spring-ready marker.
  JVM start was inferred from Spring timestamps, not directly instrumented.
  Repeated formatting, nohttp and Git metadata work are candidates, not
  demonstrated savings. Reuse must retain the validation and its inputs.
- **Local candidate, parked:** a directory-miss index saved 0.838 s in 60
  local Windows pairs; there is no matched Mac result. It is not a second
  verified cross-platform improvement.

### Why build and Bean creation were instrumented

Earlier five-round method-probe cohort: Tier 1 in the test fork, no JFR or
JaCoCo, 79 test cases. The following **disjoint** rows divide that cohort's
13.014 s package-plus-test gap, not the current 12.751 s baseline gap.

| Phase | Windows s | Mac s | W-M s | Share |
|---|---:|---:|---:|---:|
| Build: Maven-reported package time | 5.520 | 2.169 | 3.351 | 25.7% |
| Test: before test JVM start | 4.950 | 1.879 | 3.070 | 23.6% |
| Test: Bean creation within startup windows | 2.993 | 1.269 | 1.725 | 13.3% |
| Test: between Spring startup windows | 2.243 | 0.990 | 1.253 | 9.6% |
| Test: bean factory post-processing | 2.054 | 0.892 | 1.162 | 8.9% |
| Test: JVM start to first Spring window | 1.550 | 0.413 | 1.137 | 8.7% |
| Build: outside Maven-reported time | 1.450 | 0.553 | 0.898 | 6.9% |
| Test: other Spring startup | 0.562 | 0.241 | 0.321 | 2.5% |
| Test: shutdown | 0.542 | 0.453 | 0.089 | 0.7% |
| Test: timer reconciliation | -0.0003 | -0.0084 | 0.008 | 0.1% |

The often-quoted Bean percentage is **1.7246 / 3.2074 = 53.8%** of the
gap inside **nine Spring startup windows**. It is 19.7% of the 8.766 s test
gap and 13.3% of the overall gap. It is neither half the benchmark nor an
estimate of recoverable time.

A separate five-round Maven/JFR study with stock coverage measured a 3.602 s
Maven-reported package gap. Main and test compilation contributed 1.208 s
(1.901 vs 0.693 s); validation 0.834 s; time outside goals 0.700 s; Git and
build metadata 0.411 s; packaging 0.312 s; remaining goals 0.138 s (rounded).
Within compilation, `enterTrees` accounted for 0.369 s; recorded nested
`readAttributes` explained only 0.024 s of it. The remaining 0.345 s is
unattributed, not necessarily CPU. These are nested measurements, not
additional rows in either budget.

## Diagnostic implementation and acceptance

The same opt-in Java agent runs in the package Maven JVM, the independent
test Maven JVM and its Surefire fork. It records method wall time, thread CPU,
parent/child spans and clock anchors. Targets include Maven goals, javac
enter/type/attribute work, JUnit bodies, Spring configuration and named Beans.
This path retains stock JaCoCo and JVM tiering. Native CPU/scheduler evidence
is separate from Java spans. Neither samples nor nested wall times are additive.

| Attempt | Workload outcome | Evidence and limits |
|---|---|---|
| Windows local ReFS, probes off/on | Both completed; same 56 cases, two skips | Application class bytes and JaCoCo application report matched. Functional check, not a speedup test. |
| Mac APFS, native-only preflight | Failed before package/test | `xcrun --find xctrace` returned 72. No Instruments trace or method-probed Mac timing. |
| Windows ReFS, first full diagnostic | Package/test succeeded; plan failed during result transfer | Controller failed to extract a Surefire XML at a 261-character destination path. Partial archive; not an accepted complete recording. |
| Windows ReFS, full diagnostic after transfer fix | Passed; one round, package 8.15 s, test 18.14 s (26.29 s total) | Three JFRs and three span tables, JaCoCo execution data, ETL and 15 XMLs recovered; 56 cases, two skipped, no failures or errors. |

The transfer fix packages the original XMLs in a short-named ZIP **after**
timing. It does not change validation or the workload. The two Windows and
one Mac attempt archives (prep and workload, 87 files) were checked by
relative path, size and SHA-256. Raw logs and system-wide traces stay private.

### Downloadable trace evidence

| Export | Scope and interpretation |
|---|---|
| [Windows ETL health](../../results/2026-12-01-petclinic-full-volume/etl-health.csv) | File size and total lost-buffer/event counts from `xperf -a tracestats`. The earlier power recording and the full-ReFS recording are different profiles. Zero reported loss does not establish JVM stack coverage or scheduling attribution. |
| [Windows and Mac JFR intervals](../../results/2026-12-01-petclinic-full-volume/paired-hibernate-jfr.csv) | Five measured pairs, stock coverage and probes on. One `SessionFactoryBuilderImpl.build` on the test-fork main thread in `PetClinicConcurrencyTests`; **not** the Maven build. `load_union_ns` merges nested class-load intervals; `outside_ns` is the rest of the same wall interval. `cpu_ns` overlaps both. `count`, `zero` and `unique_names` count load events, zero-duration events and distinct loaded class names. |
| [Windows and Mac startup probes](../../results/2026-12-01-petclinic-full-volume/paired-startup-spans.csv) | Earlier five-round Tier 1 probe-on cohort. Windows and Mac columns are means in seconds; `gap` is Windows minus Mac, and columns `1` through `5` give that difference per pair. `window` totals nine startup windows; `stage:bean` and `stage:post` are nested within it. These are method probes, not ETL samples. |

These are reviewed aggregates, not raw trace downloads. There is no matching
Mac Instruments recording for the full-ReFS diagnostic; the older paired JFR
and startup exports cannot fill that missing observation.

The accepted Windows package recording contains 14 Maven goal invocations,
2 `enterTrees` and 48 `attribute` calls; the test parent has 11 goals. The
fork shows 54 JUnit test-body and 1,432 `doCreateBean` invocations. These are
whole-recording invocation counts, not durations or unique Bean counts; they
cannot be substituted for the older startup-window accounting.

**Next decision:** obtain a Mac run on the same revision, stock coverage and
method probes. Restore Instruments for the native comparison; if a Java-only
run is used, label it separately and do not compare scheduler samples.
Align method, thread and phase boundaries, calibrate probe overhead on both
platforms, then test one proposed change in uninstrumented full-workload pairs.
