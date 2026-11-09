# Java Performance on Windows: Findings and Performance Gaps

Prepared and updated on 2026-11-09. The original baselines and diagnostics were collected on 2026-11-04 and 2026-11-05. Additional Windows HOBL PetClinic runs and a WSL-equivalent workload were measured on 2026-11-09 and are reported separately in [Section 8](#8-hobl-petclinic-workload-reruns-on-2026-11-09).

Subsequent partial- and full-Dev-Drive experiments are retained in the [PetClinic HOBL and Dev Drive comparison report](2026-11-09-petclinic-hobl-comparison.md), including slower batches and repeat-run variability.

**Status: interim research summary, draft.** This report summarizes retained local evidence. It does not imply that raw data, traces, or measurement tools have been published in this repository. Evidence locations and key artifact hashes are listed at the end.

## 1. Current findings

**Java build performance differs between native Windows ARM64 and WSL2 Linux ARM64 on the same machine, but the size of the gap depends on the workload and run conditions.**

- **PetClinic:** Across 10 uninstrumented pairs, the mean build gap was **1.473 seconds**; the mean build-plus-test-command gap was **2.359 seconds**.
- **HOBL PetClinic workload on NTFS, separate follow-up:** The repeat five-loop Windows NTFS batch averaged **23.674 seconds** for build + test, versus **20.386 seconds** in the WSL batch, a descriptive gap of **3.288 seconds (16.1%)**. An earlier Windows batch averaged **35.644 seconds**, including a slow **76.32-second** first loop that did not recur in the repeat batch. All three batches are retained; they are not a randomized paired benchmark.
- **Dubbo core modules:** Across 10 uninstrumented pairs, the mean build gap was **26.131 seconds**, with Windows taking approximately **2.196 times** as long as WSL. This excludes test execution.
- **The gap is not confined to javac's language-analysis phases.** Compiler file operations and process lifecycles, input-file opens during parallel JAR packaging, per-module Git commands, and dependency/plugin preparation all contribute to elapsed time.
- **The strongest task-level critical-path evidence so far:** In one separate diagnostic run, **1.472 seconds of the Windows packaging main thread's 1.547 seconds inside Future.get corresponded to file opens by the specific task being awaited**, rather than compression.
- **Low-level causal attribution remains incomplete, and no workload optimization has a validated performance benefit.** The fix delivered so far removes redundant queries in the observer itself; it is not a Dubbo, Maven, or JDK optimization.

Three questions must remain separate:

| Question | Current evidence |
|---|---|
| How much slower is the workload overall? | Two workloads, each with 10 uninstrumented paired measurements |
| Where is the time spent? | Complete phase-level accounting, exclusive compiler timing, and task-correlated packaging critical paths |
| Why are these operations slower on Windows, and how can the gap be reduced safely? | Some call paths are identified; kernel-level causes and optimization benefits remain unverified |

## 2. Measurement scope and comparability

### Shared conditions

The comparison uses native Windows ARM64 and Ubuntu ARM64 under WSL2 on the same machine. The host has approximately 32 GiB of memory; WSL has approximately 16 GiB. Both expose 12 logical CPUs, and WSL uses ext4. **This is not a fully matched bare-metal Windows/Linux comparison.**

Each formal benchmark used one excluded warm-up per platform, followed by 10 serial pairs: five Windows-first and five WSL-first. Execution order used a fixed random seed. Build outputs were cleaned between runs, but OS/security caches were not cleared. Inputs and dependencies were read and verified before timing. These are warm repeated builds, not first-time installation or cold-cache tests.

The formal benchmarks loaded no observers and collected no JFR, ETW, or perf traces. Defender settings, power settings, and WSL resource limits were not changed. Temperature, frequency, and background load were not continuously recorded.

### The two workloads are different experiments

The following configuration table describes the original formal baselines. The November 9 HOBL workload runs use a newer JDK, platform Maven Wrappers, and default JVM options, as detailed in Section 8; they must not be pooled with these baselines.

| Item | PetClinic | Dubbo core modules |
|---|---|---|
| Source revision | Commit `6feeae0f13e0e258eedc99832416b42bb13779b1` | 3.3.6, commit `f1585880bee4ca7776f44380c47c994217721ffe` |
| JDK | Microsoft OpenJDK 25+36-LTS | Microsoft OpenJDK 21.0.13.0.2+1-LTS |
| Maven | 3.9.11 | 3.9.11 |
| Main commands | clean; offline package -DskipTests; offline test | clean; offline package -Dmaven.test.skip=true |
| Test scope | package skips test execution, not test compilation; test runs separately | Both test compilation and execution are skipped |
| Dubbo build size | Not applicable | 21 reactor projects, 16 actual javac invocations, 1,103 Java source files, 1,257 class files, 16 JARs |
| Service throughput/latency | Not measured | Not measured |

The selected Dubbo modules are `dubbo-rpc-dubbo`, `dubbo-remoting-netty4`, `dubbo-serialization-fastjson2`, `dubbo-serialization-hessian2`, and `dubbo-rpc-injvm`, with `-am` including their reactor dependencies.

Modules requiring the unavailable Windows ARM64 protoc package were excluded to avoid introducing x64 emulation. This is therefore not a full Dubbo distribution build. The upstream forked-javac configuration was preserved, with initial/maximum heaps standardized to 256/2048 MiB. Spotless, Checkstyle, and RAT checks were skipped. Java/Classworlds was launched directly; timing excludes the Maven Wrapper and platform shell.

The projects use different JDKs, test scopes, and compiler-launch strategies. **The difference between their performance ratios cannot, by itself, quantify the effect of project size on Windows performance.**

## 3. Formal baselines: overall gaps

All results below use 10 formal pairs. A positive Windows-minus-WSL difference means Windows was slower. Ratios are geometric means of paired elapsed-time ratios, not ratios of platform medians.

| Workload and metric | Windows mean (s) | WSL mean (s) | Mean gap (s) | Geometric W/L |
|---|---:|---:|---:|---:|
| PetClinic build command | 6.679 | 5.206 | **1.473** | 1.283 |
| PetClinic test command | 15.228 | 14.342 | **0.886** | 1.062 |
| PetClinic build + test, excluding clean | 21.907 | 19.548 | **2.359** | 1.121 |
| Dubbo core build, excluding clean | 47.950 | 21.819 | **26.131** | 2.196 |
| Dubbo clean + core build | 50.944 | 23.692 | **27.252** | 2.147 |

The PetClinic test command includes Maven prerequisite phases, test-process overhead, and related work. It is not pure test-method execution time, and it is not a backend-service load test.

Windows took longer in **10/10 pairs** for both build benchmarks:

| Metric | Conditional 95% CI for paired mean gap | Conditional 95% CI for geometric ratio |
|---|---|---|
| PetClinic build | 1.334-1.612 s | 1.254-1.313 |
| PetClinic test command | 0.785-0.986 s | 1.055-1.069 |
| PetClinic build + test | 2.133-2.585 s | 1.109-1.133 |
| Dubbo core build | 23.412-28.850 s | 2.062-2.338 |
| Dubbo clean + core build | 24.009-30.495 s | 2.008-2.296 |

Ten pairs remain a small sample. These intervals depend on statistical assumptions, including approximate independence. They do not capture all systematic errors or establish a fixed Windows/Linux performance multiplier.

Dubbo inputs, dependencies, toolchain identities, configuration, compilation scope, and the bytes of all 1,257 class files passed cross-platform consistency checks. JAR path sets were verified; **byte-for-byte identity of the JAR containers is not claimed**.

Evidence: P10, D10.

## 4. Where Dubbo's 20-plus-second gap occurs

### 4.1 Original 26.131-second gap: module-level distribution

The original uninstrumented runs did not collect function-level traces. Unrecorded call timings cannot be reconstructed afterward. Maven reactor logs provide the following mean module-level differences:

| Module scope | Mean gap across 10 pairs (s) |
|---|---:|
| dubbo-common | 7.014 |
| dubbo-parent | 2.370 |
| dubbo-cluster | 2.361 |
| dubbo-remoting-netty4 | 1.536 |
| Remaining modules and time outside the summaries | 12.850 |
| **Total** | **26.131** |

Module summaries are rounded to milliseconds. The residual includes time outside those summaries and rounding error. This table locates the original gap by module; it does not identify the root cause inside each module.

### 4.2 A separate 22.653-second diagnostic gap: complete phase accounting

Every row below comes from **the same Maven-only diagnostic pair**. Only the parent Maven JVM loaded EventSpy/JFR; javac did not load the TaskListener later found to contain an observer bug. Components from different runs have not been combined into one total.

| Non-overlapping scope | Windows (s) | WSL (s) | Gap (s) |
|---|---:|---:|---:|
| compiler:compile, including the full forked-javac lifecycle | 25.618 | 16.484 | **9.134** |
| JAR packaging | 4.892 | 0.432 | **4.460** |
| Outside goals: startup, project/dependency preparation, scheduling, shutdown, etc. | 4.785 | 2.267 | **2.518** |
| antrun: version resources and per-module Git commands | 2.949 | 0.983 | **1.966** |
| site:attach-descriptor | 2.140 | 0.571 | **1.569** |
| checkstyle:check | 1.623 | 0.339 | **1.284** |
| All remaining goals | 3.531 | 1.810 | **1.722** |
| **Total package-process elapsed time** | **45.540** | **22.887** | **22.653** |

The gap outside the compiler plugin in this pair was approximately **13.519 seconds**, larger than the compiler-plugin gap itself. Small items inside javac alone cannot explain the overall build difference.

Skipping checks or tests does not eliminate plugin preparation costs. Relevant goals may still include dependency resolution, loading, parameter injection, and skip-condition evaluation. Their presence in this table does not mean the skipped checks or tests actually ran.

**This is not an exact function-level decomposition of the original 26.131-second mean gap, and it must not be scaled proportionally to claim one.**

Evidence: D-GOALS, D-GAP.

## 5. Direct evidence within the major contributors

Each subsection below identifies its own diagnostic run. These measurements explain work inside the higher-level phases; they must not be added to the overall gap again.

### 5.1 Compilation: file operations and process boundaries are substantial

`D-GAP/trace-02` used exclusive elapsed-time probes without JFR or a TaskListener. Child-JVM components replace the corresponding parent wait interval rather than being added on top of it. The compiler-goal gap was **8.173 seconds**:

| Non-overlapping component within the compiler goal | Windows (s) | WSL (s) | Gap (s) |
|---|---:|---:|---:|
| File opens, attributes, paths, permissions, reads, writes, closes, etc. | 6.113 | 1.296 | **4.817** |
| Lifecycle boundaries within the parent wait but outside the child-JVM probe window | 3.656 | 2.062 | **1.594** |
| Parent Maven preparation/startup work, excluding child-process waits | 0.967 | 0.317 | **0.650** |
| Exclusive portions of javac parse/enter/attribute/flow/desugar/generate and related methods | 12.399 | 11.632 | **0.767** |
| Exclusive portions of class loading and ZipFS initialization | 3.418 | 3.010 | **0.408** |
| Other unprobed child-JVM methods | 0.672 | 0.736 | **-0.063** |
| **Total** | **27.227** | **19.054** | **8.173** |

Within the file-related gap, opens account for approximately **2.588 seconds**, path canonicalization for **0.722 seconds**, and attribute queries for **0.584 seconds**. Reads, writes, closes, permissions, and other operations account for the remainder.

These are exclusive **wall-clock times**, not pure CPU times. Methods may still include GC, scheduling, or lower-level waits that have not been separated. Some file APIs operate on the ZIP virtual filesystem. The 1.594-second boundary includes OS/JVM/agent initialization, shutdown, and process handoff; it is not an established cost of a single startup mechanism.

### 5.2 Packaging: the main thread waits for workers to open input files

Within the 4.892-second Windows packaging phase in D-GOALS, JFR recorded **3.401 seconds of ThreadPark** on the main thread, with this call path:

```text
ParallelScatterZipCreator.writeTo
  -> FutureTask.get / awaitDone
  -> LockSupport.park
```

Worker-thread samples concentrated on the input-file-open path:

```text
Packaging task -> PlexusIoFileResource.getContents
  -> Files.newInputStream / newByteChannel
  -> WindowsNativeDispatcher.CreateFile0
```

The corresponding WSL run recorded no matching ThreadPark events above the recording threshold. **That does not mean total wait time was zero.** Its entire packaging phase took 0.432 seconds. Native sample counts cannot be converted directly into seconds of waiting.

The later `D-GAP/trace-03` correlated each main-thread Future.get with the execution segments of its specific FutureTask using object identity. It counted only the intersection of that task's segments with the get interval:

| Activity associated with the awaited task during main-thread get intervals | Windows (s) | WSL (s) |
|---|---:|---:|
| Input-file opens | **1.471794** | **0.000341** |
| Compression | 0.022176 | 0.005006 |
| File reads and closes | 0.019075 | 0.000594 |
| Before task start, after task completion, and other execution | 0.034082 | 0.013355 |
| **All get intervals** | **1.547126** | **0.019295** |

Approximately **95.1%** of Windows get-interval time in this run corresponded to file opens by the awaited task, not compression. Both platforms had 1,471 tasks, with no unmatched get records.

In another diagnostic pair, D-IO, packaging workers opened input channels **1,454 times** on each platform, covering 1,257 class files and other resources. Summed call durations across workers were **31.228 thread-seconds** on Windows and **0.021 thread-seconds** on WSL. These parallel thread-seconds **must not** be interpreted as the build's wall-clock gap. The critical-path table above does not sum all workers.

The earlier description that packaging was mainly slow because of main-thread owner queries was therefore incomplete. Owner/SID/permission queries have a cost, but that description missed the substantial contribution from parallel input-file opens and the main thread waiting for them.

### 5.3 Maven Resolver: offline builds still repeatedly open dependency-tracking files

In D-IO, both platforms performed **3,224** readability checks on `_remote.repositories`, covering 828 distinct paths. The pair collected after correcting the observer showed:

| Operation | Windows (s) | WSL (s) |
|---|---:|---:|
| Accumulated time inside Files.isReadable | **5.085** | **0.019** |

```text
EnhancedLocalRepositoryManager.readRepos
  -> DefaultTrackingFileManager.read
  -> Files.isReadable
  -> WindowsFileSystemProvider.checkReadAccess
  -> Open a FileChannel, then close it
```

Source code/bytecode for the installed versions shows that, after a successful readability precheck, Resolver opens a separate FileInputStream to read the tracking file. These costs occur outside goals and within phases such as Site and Checkstyle; they are not confined to downloading dependencies.

The cost is highly state-dependent: the same Windows call count previously took **4.260, 0.160, and 5.085 seconds**. This does not establish a fixed five-second penalty per build, and the time must not be added again to the phase accounting above.

### 5.4 Version resources and Git subprocesses

Version-resource generation and Git commands run across 21 modules. In D-GAP trace-02, the antrun gap was **1.830 seconds**, of which **1.547 seconds** was the difference in parent-thread Process.waitFor time. The remainder includes startup, reading, and resource processing.

This repeated-process cost is worth investigating. However, reading the commit once and reusing it remains only a candidate direction; its effects on all generated resources and build semantics have not been validated.

## 6. Corrections and changes in run conditions

### 6.1 The observer itself distorted javac phase measurements

The old TaskListener repeatedly called JavaFileObject.toUri while matching phase events. The Windows implementation queries file attributes, causing observer work to be charged to phases that had not yet finished.

The observer was corrected to cache URIs by JavaFileObject identity and compute source/type once before matching. Related Windows nativeAttributes calls fell from **147,182 to 2,492**, a reduction of approximately 98.3%.

**The earlier attribution of Enter as a major intrinsic javac hotspot is withdrawn.** The original 10-pair uninstrumented baselines and Maven-only phase measurements are unaffected by this bug. Timing differences before and after the correction, under different run conditions, must not be presented as a Dubbo optimization benefit.

### 6.2 A smaller gap does not automatically demonstrate an optimization

D-GAP retains the following five pairs in actual execution order:

| Mode | Windows (s) | WSL (s) | Gap (s) |
|---|---:|---:|---:|
| Uninstrumented control-01 | 46.158 | 22.476 | **23.682** |
| Exclusive probes, trace-01 | 39.766 | 24.985 | 14.781 |
| Extended file probes, trace-02 | 39.800 | 25.535 | 14.265 |
| Task critical-path probes, trace-03 | 38.583 | 28.652 | 9.931 |
| Uninstrumented control-02 | 37.134 | 24.490 | **12.644** |

No Dubbo/Maven/JDK optimization was applied, and security software was not disabled. The uninstrumented gap itself changed from 23.682 seconds to 12.644 seconds, demonstrating that state drift cannot be ignored. This change cannot be attributed solely to caching, Defender, or probe overhead.

The probes still affect CDS, loading/JIT, allocation, and shutdown output. Precise overhead calibration that controls for state drift has not been completed. These diagnostics are therefore not new performance baselines, and their ratios must not replace the formal 10-pair results.

## 7. Unresolved attribution and optimization directions

### Open questions

| Unresolved issue | What is established | What is still needed |
|---|---|---|
| Causes of waits inside Windows file opens | Opens are identified in compiler input handling and critical packaging tasks | Evidence connecting those waits to the filesystem, filter drivers, security scanning, or scheduling |
| Compiler-process boundary gap | trace-02 explicitly retains a 1.594-second boundary difference | Separate measurement of OS startup, JVM/agent initialization, shutdown, and pipe handoff |
| Changes between early and later runs | Even uninstrumented gaps change substantially | Control or continuous recording of cache/scanning state, temperature, frequency, and background load |
| Dubbo test and service-runtime performance | The current build explicitly skips tests | Separately defined test, startup, or throughput/latency experiments |
| Optimization benefits | No matched comparison of a workload optimization exists yet | A minimal candidate change, correctness validation, and new uninstrumented paired measurements |

The existing ETW capture has no lost events. ReadyThread decoding was added, allowing some waiting and ready-queue time to be distinguished. However, no usable off-CPU wait stacks were recovered. Defender/filter-driver activity during the capture **does not establish that it caused all, or any fixed percentage, of the gap**.

Accounting for total elapsed time through phases and explicit residuals does not mean the original 26.131-second mean gap has been fully attributed to specific Windows components.

### Candidate directions: no validated benefits yet

| Direction | Motivation | Semantics and validation requirements |
|---|---|---|
| Maven Resolver tracking-file prechecks/repeated reads | The same read path checks readability before opening the file again to read it | Unreadable-file behavior, concurrent changes, locking, and error handling |
| Plexus/Commons Compress packaging input path | Critical tasks wait while opening newly generated class files/resources | Entry contents, resource completeness, exception propagation, archive correctness, and memory use |
| javac/ZipFS paths, permissions, and repeated opens | File-related exclusive time contributes substantially to the compiler gap | Path/link/permission semantics, visibility of file changes, and compilation-output equivalence |
| Repeated Git commands for version resources | Per-module process creation and waiting | Generated content across all modules, source-revision consistency, and concurrent-build behavior |

Prioritization should consider measured cost, change risk, and the component responsible. Observed time alone is not a validated estimate or bound for recoverable savings. None of these directions can currently be claimed to eliminate the entire 26-second gap.

## 8. HOBL PetClinic workload reruns on 2026-11-09

### 8.1 What ran, and where the numbers came from

**Windows per-loop measurements are direct outputs from the unmodified HOBL `spring_petclinic_run.ps1`, not reconstructed compiler timings.** A local driver invoked that script five times, matching the scenario's default `loops = 5`, and preserved each loop's logs, metrics CSV, and test reports. The full HOBL host/RPC/power-measurement framework was not started.

The script is `scenarios\windows\spring_petclinic\spring_petclinic_resources\spring_petclinic_run.ps1`, from HOBL commit `8ae245bec85dde9e1760c004003b2f006fc7c220`. Its SHA-256 remained unchanged across both Windows batches:

```text
f55c0e7a5250ad3fed6cb3fc373c93cc44f41bd760fc12c47e1142f2894cba26
```

For example, the first loop of the repeat Windows batch directly printed:

```text
Build Time:       7.83s
Test Time:        16.08s
Architecture:     ARM64
Scenario Runtime: 23.91s
```

**WSL used an equivalent workload, not the Windows PowerShell script or a native HOBL Linux scenario.** The repository has Windows and macOS PetClinic scenarios, but no Linux PetClinic scenario. A separate Python launcher ran the corresponding Linux Maven Wrapper commands and measured subprocess wall time. Source, JDK, and the isolated dependency cache were placed on WSL's native filesystem, not executed from the mounted Windows filesystem.

The three batches shared these workload settings:

| Setting | Windows and WSL |
|---|---|
| PetClinic source | Commit `6feeae0f13e0e258eedc99832416b42bb13779b1` |
| JDK | Microsoft OpenJDK `25.0.5.0.2+1-LTS`, native ARM64 |
| Maven | 3.9.11, invoked through the platform's Maven Wrapper |
| Work per loop | clean, one offline package command, one offline test command |
| JVM overrides | No additional heap, GC, or Java-agent flags supplied by the measurement drivers |
| Measured loops | Five per batch; none excluded |

Windows used the already-installed JDK selected by the original HOBL script. WSL used the matching official Linux ARM64 archive, verified against Microsoft's published SHA-256. Its private cache was seeded from the Windows HOBL cache, followed by online `dependency:go-offline` and `clean verify` preparation before the five measured loops.

The build mechanism and command semantics were matched, but platform wrappers, native JDK implementations, filesystem/security paths, available memory, and default JVM ergonomics were not made identical.

### 8.2 HOBL timing and loop semantics

Each loop runs the following commands, with the local Maven-cache argument omitted here for readability:

| Step | Windows command | WSL equivalent | Included in reported runtime? |
|---|---|---|---|
| Clean previous build outputs | `mvnw.cmd clean` | `./mvnw clean` | No |
| Build and package | `mvnw.cmd -o -DskipTests package` | `./mvnw -o -DskipTests package` | Yes: build_time |
| Execute tests | `mvnw.cmd -o test` | `./mvnw -o test` | Yes: test_time |

On Windows, PowerShell `Measure-Command` measures each complete build/test command. The script rounds each duration to two decimal places, then calculates:

```text
scenario_runtime = round(build_time + test_time, 2)
```

The WSL launcher uses a monotonic wall-clock timer around each Wrapper subprocess and applies the same two-decimal metric convention. These are command-level measurements: Wrapper/JVM startup, plugin work, and output redirection are inside the measured commands. They are not pure javac CPU time or pure test-method execution time.

`-DskipTests` skips test execution during package, but not test compilation. The subsequent test command normally reuses the compiled outputs, while still performing Maven prerequisite phases and starting the test runtime. Thus **each loop contains one build command and one test command; the default scenario contains five such loops**.

The original Windows script does not compute a five-loop average or automatically discard the first loop. With its default output paths, the metrics CSV is overwritten each loop, while `result_time.trace` appends one timing row per loop. For this investigation, the driver retained separate per-loop files. **The averages below were calculated afterward from those recorded metrics; they are not additional summary values printed by the HOBL script.**

### 8.3 All measured loops

The batches ran sequentially in this order: **W1**, initial Windows batch at approximately 18:07; **L1**, WSL batch at approximately 18:28 after setup; **W2**, repeat Windows batch at approximately 18:36. Times are local, UTC+08:00. Rows with the same loop number are not matched cross-platform pairs.

All durations below are seconds. Total means build + test and excludes clean.

| Batch | Loop | Build | Test | Total |
|---|---:|---:|---:|---:|
| W1: Windows initial | 1 | 43.68 | 32.64 | **76.32** |
| W1: Windows initial | 2 | 9.94 | 16.34 | 26.28 |
| W1: Windows initial | 3 | 7.93 | 16.38 | 24.31 |
| W1: Windows initial | 4 | 7.75 | 16.43 | 24.18 |
| W1: Windows initial | 5 | 7.53 | 19.60 | 27.13 |
| L1: WSL | 1 | 5.64 | 14.84 | 20.48 |
| L1: WSL | 2 | 5.64 | 14.68 | 20.32 |
| L1: WSL | 3 | 5.65 | 14.49 | 20.14 |
| L1: WSL | 4 | 5.35 | 15.06 | 20.41 |
| L1: WSL | 5 | 5.85 | 14.73 | 20.58 |
| W2: Windows repeat | 1 | 7.83 | 16.08 | 23.91 |
| W2: Windows repeat | 2 | 7.43 | 16.20 | 23.63 |
| W2: Windows repeat | 3 | 7.43 | 15.86 | 23.29 |
| W2: Windows repeat | 4 | 7.43 | 15.91 | 23.34 |
| W2: Windows repeat | 5 | 7.42 | 16.78 | 24.20 |

The distinction between an average loop and the sum of five loops is:

| Batch | Mean build (s) | Mean test (s) | Mean build + test per loop (s) | Sum of five loops (s) |
|---|---:|---:|---:|---:|
| W1: Windows initial | 15.366 | 20.278 | **35.644** | **178.22** |
| L1: WSL | 5.626 | 14.760 | **20.386** | **101.93** |
| W2: Windows repeat | 7.508 | 16.166 | **23.674** | **118.37** |

Five-loop sums also exclude clean, environment preparation, and work between measured phases. They are not the complete elapsed time of the driver.

**Test-count correction:** the archived manifests sum Surefire suite-level `tests` attributes to 42, but the individual XML `testcase` entries contain **56 outcomes per loop: 54 passed, two skipped, and no failures or errors**. Those entries and their outcomes match across all 15 measured loops. The earlier interpretation of 42 tests as 40 executed plus two skipped is withdrawn; original manifests and timing measurements remain unchanged.

Final compiled-output snapshots contained 55 main/test class files whose SHA-256 values matched between WSL and both Windows batches. These checks support workload equivalence; they do not establish equal machine state.

### 8.4 What the follow-up establishes, and what it does not

The repeat Windows NTFS batch, W2, compared descriptively with L1:

| Metric | Windows mean (s) | WSL mean (s) | Windows minus WSL (s) |
|---|---:|---:|---:|
| Build | 7.508 | 5.626 | **1.882** |
| Test command | 16.166 | 14.760 | **1.406** |
| Build + test | **23.674** | **20.386** | **3.288** |

The total ratio of means is approximately **1.161**, or **16.1% longer on Windows** in these two batches. Unlike Section 3, this is not a geometric mean of paired ratios.

The initial Windows mean of **35.644 seconds** was strongly affected by its **76.32-second first loop**; it does not mean every loop took about 35 seconds. The repeat batch ranged from **23.29 to 24.20 seconds**, and the slow first-loop behavior did not recur.

For completeness, the earlier post-hoc comparison of loops 2-5 gave **25.48 seconds for W1 versus 20.36 seconds for L1**, a difference of approximately **5.11 seconds**. This subset is descriptive only. No first loop was removed from any full-batch result, and W2 does not erase or replace W1.

**No workload optimization or security-setting change was applied between these batches.** The reason for the earlier slow first loop remains unestablished; it must not be attributed to Defender, caching, or a specific Windows component without further evidence.

These are sequential batches, not a randomized paired study. WSL completed an online verification build immediately before measurement, whereas Windows preparation happened earlier. Cache/scanning state and other background conditions were not matched. Consequently, the **3.288-second gap is an observation from these batches, not a new controlled baseline or a proven optimization benefit**.

The earlier formal PetClinic baseline used JDK `25+36-LTS`, direct Java/Classworlds launching, and fixed JVM options. These follow-up runs use JDK `25.0.5.0.2+1-LTS`, platform Wrappers, and default JVM options. Neither the timing change nor the gap change can be attributed solely to the JDK version, and these results must remain separate from the original 10-pair study. Service throughput and latency were not measured.

Evidence: PH-W1, PH-L1, PH-W2.

## 9. Evidence index

The locations below are **relative to the local evidence root**, not published results directories in this repository. This report references checked reports and structured results; it does not include raw logs, ETL/JFR files, personal paths, or toolchains.

| ID | Local dataset/files | Use in this report |
|---|---|---|
| P10 | `java_paired_10_20261104_183559`: REPORT.md, statistics.json, pairs.csv, per-pair manifests | PetClinic 10-pair build and test baseline |
| D10 | `dubbo_paired_10_20261104_204320`: REPORT.md, statistics.json, pairs.csv, per-pair manifests | Dubbo 10-pair build baseline |
| D-GOALS | windows-goals-01 / wsl-goals-01 in `dubbo_diagnostic_20261104`; `dubbo_gap_20261105_1545\earlier-22s-goal-waterfall.json` | Same-pair accounting of the 22.653-second gap |
| D-IO | `dubbo_diagnostic_20261104`: CORRECTED-REPORT.md, corrected-io-comparison.json, io-cached-01 records | Resolver, observer corrections, worker input-file opens |
| D-GAP | `dubbo_gap_20261105_1545`: REPORT.md, historical-module-waterfall.json, verification-and-comparisons.json, trace-02/03-comparison.json | Original module distribution, exclusive timing, task critical paths, state drift |
| D-KERNEL | `dubbo_gap_20261105_1545`: kernel-worker-summary.json; earlier ETW and thread mappings retained locally | Scope and limitations of kernel-level attribution |
| PH-W1 | `spring_petclinic_hobl_rerun_20261109_180745`: manifest.json, summary.json, results.csv, per-loop script/Maven logs and test reports | Initial five-loop Windows HOBL batch, including the 76.32-second first loop |
| PH-L1 | `spring_petclinic_hobl_wsl_20261109_181630`: setup.json, comparison.json, wsl-prep logs, wsl-results containing manifest.json, summary.json, results.csv, class hashes and per-loop evidence | Matching-JDK WSL setup and five-loop equivalent workload |
| PH-W2 | `spring_petclinic_hobl_rerun_20261109_183605`: manifest.json, summary.json, comparison.json, results.csv, class hashes and per-loop evidence | Repeat Windows HOBL batch and descriptive comparison with WSL |

The following SHA-256 hashes identify the original structured artifacts used for this summary, not published sanitized copies:

```text
P10/statistics.json
3216fb81aa78384135bd82a8e50e0f61a0175bcb5ffc45d0a9d099b30f5e6023

D10/statistics.json
26c13ee4ddcaca548b93f2f5fcccda7b09391cb1a4518c7274d4b6c11ae4762b

D-GAP/earlier-22s-goal-waterfall.json
78233e1723823ac697b4cee89a6f9aebe18c048c509e86300d80b7f511883113

D-GAP/verification-and-comparisons.json
31af06be3bdf0551daec38974bf5f90db33ea4852d4b7a2a1ae35034e05eb0d8

D-GAP/trace-03-comparison.json
2686beaedc13b7d3fcb66ac2800abe412ae35f92a42e3b1a2e413b8904821284

D-IO/corrected-io-comparison.json
549656c8667dcb934c121dab315d0787872be51c2342a1cc146b9db0a15b1695

PH-W1/manifest.json
ac82ee5e1de4a7f953e27275af0c8bcdf7480f207f1f69832bcd16c054ea404e

PH-L1/wsl-results/manifest.json
f4a002b5794e2266d375be9947466ea3ac4f498c9c36c03d9675ffe647badd6f

PH-W2/manifest.json
9ddabbaa429626f25dd26de5f66b7c989e885a63bf184b73a387b103a584b3cb
```

Future publication of auditable data should retain a separate configuration, every attempt and its status, measurement mode, statistical scripts, and a sanitized evidence inventory for each study. Values from different runs or probe configurations must not be combined into a single accounting total.
