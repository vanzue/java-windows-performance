# PetClinic: Windows vs WSL2 Linux

The initial Windows batch showed substantially higher run-to-run variability, driven by an unusually slow first run. The table below compares the **second Windows batch** with **WSL2 Linux**, using the average of all five runs in each batch.

| Metric | Windows (s) | WSL2 Linux (s) | Difference (s) |
|---|---:|---:|---:|
| Build | 7.51 | 5.63 | +1.88 |
| Test | 16.17 | 14.76 | +1.41 |
| **Build + test** | **23.67** | **20.39** | **+3.29 (+16.1%)** |

*This is a descriptive comparison of sequential batches, not a randomized paired benchmark.*

## Windows Dev Drive (partial placement): additional five-run batch

A new Dev Drive batch started at **2026-11-09 19:15 +08:00**. The table uses the average of all five new runs, with no excluded runs or additional workload warmup. The Windows NTFS and WSL2 columns retain the reference batches above; they were not rerun for this addition.

| Metric | Windows NTFS (s) | Windows Dev Drive (s) | WSL2 Linux (s) |
|---|---:|---:|---:|
| Build | 7.51 | 6.77 | 5.63 |
| Test | 16.17 | 14.67 | 14.76 |
| **Build + test** | **23.67** | **21.44** | **20.39** |

Dev Drive's mean total was **2.23 seconds lower than NTFS (-9.4%)** and **1.06 seconds higher than WSL2 (+5.2%)**, calculated from unrounded means. The five Dev Drive totals were **22.21, 21.38, 21.16, 21.14, and 21.32 seconds**.

This ran directly on the same local Surface's host Windows, using the existing **D: ReFS Dev Drive partition on the same physical SSD as C: NTFS**, not a VHDX or a GitHub-hosted VM. Source, dependency cache, and build outputs used D:; the JDK, Maven wrapper distribution, and system temporary directory remained on C:.

The batch used the same unmodified HOBL scenario script, Microsoft JDK **25.0.5.0.2+1-LTS**, Maven **3.9.11**, and PetClinic commit `6feeae0f13e0e258eedc99832416b42bb13779b1`. The Dev Drive setup had been synchronized with the NTFS source and dependency cache before the preceding batch; all 131 source files were rechecked before this batch. The 55 compiled class files and individual test outcomes matched the Windows and WSL2 references.

*The existing warmed Dev Drive setup was reused after an earlier five-run batch. These are sequential, non-interleaved batches with different cache histories; the observed 9.4% reduction is not an isolated or universally established Dev Drive contribution. No security settings were changed.*

Raw results: `D:\hobl_data\spring_petclinic_hobl_rerun_20261109_191522` (`results.csv`, `summary.json`, `comparison.json`, and per-loop logs). Reference batches: Windows `C:\hobl_data\spring_petclinic_hobl_rerun_20261109_183605`; WSL2 `C:\hobl_data\spring_petclinic_hobl_wsl_20261109_181630\wsl-results`.

## Full Dev Drive: Java toolchain and supporting directories

The preceding Dev Drive batch moved only the workload, dependency cache, and build outputs. A new **five-run batch starting at 2026-11-09 19:30 +08:00** also placed the JDK, Maven wrapper distribution, Java user home, and temporary directories on the existing physical D: Dev Drive partition. All five runs are included; no additional workload warmup or slow-run exclusion was applied.

| Metric | Windows NTFS reference (s) | Partial Dev Drive, 19:15 (s) | Full Dev Drive, 19:30 (s) | WSL2 reference (s) |
|---|---:|---:|---:|---:|
| Build | 7.51 | 6.77 | 8.30 | 5.63 |
| Test | 16.17 | 14.67 | 18.45 | 14.76 |
| **Build + test** | **23.67** | **21.44** | **26.74** | **20.39** |

The full-Dev-Drive mean was **3.07 seconds higher than NTFS (+13.0%)**, **5.30 seconds higher than partial placement (+24.7%)**, and **6.36 seconds higher than WSL2 (+31.2%)**. Means, totals, and differences are calculated before display rounding.

| Full-Dev-Drive run | Build (s) | Test (s) | Total (s) |
|---|---:|---:|---:|
| 1 | 7.26 | 16.56 | 23.82 |
| 2 | 8.88 | 21.06 | 29.94 |
| 3 | 8.81 | 20.08 | 28.89 |
| 4 | 8.27 | 18.90 | 27.17 |
| 5 | 8.27 | 15.63 | 23.90 |

### Actual Java-related paths

| Component | Location |
|---|---|
| JDK and Java native libraries | `D:\hobl_bin\spring_petclinic_full_devdrive\jdk` |
| Maven wrapper distribution | `D:\hobl_bin\spring_petclinic_full_devdrive\user-home\.m2\wrapper\dists\apache-maven-3.9.11\...` |
| Java `user.home` / process-local user profile | `D:\hobl_bin\spring_petclinic_full_devdrive\user-home` |
| Java `java.io.tmpdir`, `TEMP`, `TMP`, `TMPDIR` | `D:\hobl_bin\spring_petclinic_full_devdrive\tmp` |
| Process-local `APPDATA` / `LOCALAPPDATA` | Under the D: experiment user home |
| Maven dependency cache | `D:\temp\m2-spring-petclinic` |
| Workload and build outputs | `D:\spring-petclinic` and its `target` directory |
| Logs and result artifacts | `D:\hobl_data\spring_petclinic_full_devdrive_20261109_193013` |

The copied **452 JDK files** and **96 Maven distribution files** were hash-verified against the original C: installations. Microsoft JDK **25.0.5.0.2+1-LTS**, Maven **3.9.11**, and the workload commit remain unchanged.

Because the original HOBL script forcibly discovers Java under Program Files, this run used an **isolated scenario copy with JDK selection and PATH adjusted**. The clean/build/test commands and timing region remain byte-identical to the original script; the HOBL repository scripts were not modified. `JAVA_TOOL_OPTIONS` sets only `user.home` and `java.io.tmpdir`; no heap, GC, or compiler tuning was introduced. Environment/profile changes are limited to the benchmark processes, not the machine's global configuration.

The actual Maven version output confirms both its distribution and JDK are on D:. All **75 Surefire XML reports** across the five runs confirm D: values for `java.home`, `user.home`, `java.io.tmpdir`, `sun.boot.library.path`, and `maven.repo.local`. All **158 nonempty test classpath entries** are on D: and match the earlier partial-placement classpath. The 55 compiled class files and per-test outcomes match the NTFS, partial-Dev-Drive, and WSL2 references.

**Scope:** "Full Dev Drive" means the benchmark's configurable Java toolchain, user/cache/temp directories, workload, and output paths. Windows system files/DLLs and non-Java host utilities such as PowerShell and Git still reside on C:. This is not a claim of zero C: I/O.

**Interpretation:** this batch was slower and more variable (23.82-29.94 seconds; median 27.17 seconds). It does not establish that moving the JDK or temporary files to Dev Drive causes a regression: the reference batches were not rerun or interleaved, cache history differs, the toolchain was newly copied, and background activity was not controlled or traced. No security settings were changed.

Raw results: `D:\hobl_data\spring_petclinic_full_devdrive_20261109_193013`, including `results.csv`, `summary.json`, `comparison.json`, `paths.json`, toolchain hashes, `maven-version.txt`, and each loop's `jvm-paths.json` and test reports.

Reusable full-Dev-Drive runner:

```powershell
pwsh -NoProfile -File D:\hobl_bin\spring_petclinic_full_devdrive\run-full-devdrive.ps1 -RepositoryRoot D:\HOBL
```

## Full Dev Drive: unchanged repeat at 19:38

At the user's request, the **same full-Dev-Drive configuration** was run for another five iterations starting at **2026-11-09 19:38 +08:00**. Before execution, the scenario, runner, environment script, and path configuration were checked against the archived 19:30 batch; their hashes matched. The 452 JDK files, 96 Maven files, and 131 workload source files were also reverified. No configuration change, additional workload warmup, or run exclusion was introduced.

| Metric | Full Dev Drive, 19:30 (s) | Full Dev Drive repeat, 19:38 (s) | Windows NTFS reference (s) | WSL2 reference (s) |
|---|---:|---:|---:|---:|
| Build | 8.30 | 6.81 | 7.51 | 5.63 |
| Test | 18.45 | 14.86 | 16.17 | 14.76 |
| **Build + test** | **26.74** | **21.67** | **23.67** | **20.39** |

| Repeat run | Build (s) | Test (s) | Total (s) |
|---|---:|---:|---:|
| 1 | 6.65 | 14.78 | 21.43 |
| 2 | 7.38 | 14.98 | 22.36 |
| 3 | 6.65 | 14.89 | 21.54 |
| 4 | 6.67 | 14.77 | 21.44 |
| 5 | 6.68 | 14.90 | 21.58 |

The repeat's mean total was **2.00 seconds lower than NTFS (-8.5%)** and **1.28 seconds higher than WSL2 (+6.3%)**. Its median was **21.54 seconds**, with a **21.43-22.36 second** range. All 75 runtime-path reports again passed the D: path checks; compiled classes and individual test outcomes matched the earlier full-Dev-Drive batch.

**Both full-Dev-Drive batches are retained.** Their combined ten-run mean is **24.21 seconds**, not 21.67 seconds. The unchanged configuration produced substantially different batch means, so neither the earlier slowdown nor the later improvement establishes a causal effect of moving the Java toolchain. Cache state, background activity, and other time-varying conditions were not held constant or attributed.

Repeat artifacts: `D:\hobl_data\spring_petclinic_full_devdrive_20261109_193812`, including `results.csv`, `summary.json`, `comparison.json`, `unchanged-configuration-sha256.json`, and per-loop `jvm-paths.json`. The original 19:30 batch remains unmodified.

## Full Dev Drive: third unchanged batch at 19:48

Another user-requested five-run batch started at **2026-11-09 19:48 +08:00**, using the same full-Dev-Drive scripts, toolchain selection, JVM path properties, and source. No additional workload warmup or exclusion was applied.

| Run | Build (s) | Test (s) | Total (s) |
|---|---:|---:|---:|
| 1 | 6.63 | 14.75 | 21.38 |
| 2 | 6.58 | 14.49 | 21.07 |
| 3 | 12.12 | 27.23 | 39.35 |
| 4 | 7.28 | 14.73 | 22.01 |
| 5 | 6.48 | 15.36 | 21.84 |
| **Mean, all five runs** | **7.82** | **17.31** | **25.13** |

The total-time median was **21.84 seconds**. **Run 3's 39.35 seconds remains included**; both build and test were slower in that iteration, but its cause was not established. The batch mean was **6.2% higher than the earlier NTFS reference** and **23.3% higher than WSL2**. These references were not rerun or interleaved with this batch.

| Full-Dev-Drive batch | Runs retained | Mean total (s) |
|---|---:|---:|
| 19:30 | 5 | 26.74 |
| 19:38 | 5 | 21.67 |
| 19:48 | 5 | 25.13 |
| **All three batches** | **15** | **24.51** |

All 75 test-JVM path records in this batch passed the D: checks, and compiled classes and individual test outcomes matched the earlier batches. The observed variability persists without a configuration change; it is not sufficient evidence to attribute a consistent speedup or slowdown to the filesystem.

Artifacts: `D:\hobl_data\spring_petclinic_full_devdrive_20261109_194840`, including all five runs, `results.csv`, `summary.json`, `comparison.json`, configuration hashes, and per-loop path evidence. Earlier batches remain preserved.
