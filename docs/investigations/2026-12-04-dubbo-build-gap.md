# Apache Dubbo: narrowing the Windows / WSL2 build gap

**Result, 4 December 2026.** On the same ARM64 machine, removing repeated Git and compiler work cut the Dubbo build gap from **21.765 to 10.928 s**. In a separate six-block study, putting the complete Windows working set on ReFS instead of NTFS cut the gap from **11.802 to 6.102 s**. In the final four-block experiment on ReFS, five targeted changes made Windows faster in every block (mean **1.761 s**); the cross-platform gap went from **4.295 to 2.599 s**, but the improvement in the gap was not statistically resolved. **Parity is not established.** These are three within-study comparisons, not a single cumulative waterfall.

The workload is **Apache Dubbo**, not Spring PetClinic. These are local build experiments, not upstream Dubbo, Maven or JDK changes, a new HOBL default score, or an application-throughput result. [Retained samples and column definitions](../../results/2026-12-04-dubbo-build/README.md).

## What ran and what was checked

- Apache Dubbo 3.3.6 at `f1585880bee4ca7776f44380c47c994217721ffe`; Microsoft JDK `21.0.13+1-LTS`, Maven 3.9.9 on Windows 11 ARM64 and WSL2 Ubuntu ARM64 on the same Snapdragon host. WSL used native ext4, **not** a Windows mount. NTFS and ReFS were on the same physical disk. The guest is not bare-metal Linux.
- Serial, offline reactor: `-pl :dubbo-rpc-dubbo,:dubbo-remoting-netty4,:dubbo-serialization-fastjson2,:dubbo-serialization-hessian2,:dubbo-rpc-injvm -am` (21 projects). Time the Maven wrapper running `-o package -DskipTests`: compile main **and test** classes but do not execute tests. Run `clean` separately before each timed build. Use pinned local dependencies/settings, `skip-spotless`, skip Checkstyle and RAT, and fix `project.build.outputTimestamp=2025-10-17T00:00:00Z`.
- Timings are wall seconds; gap = Windows minus WSL2. Run arms serially, interleave platform/variant order, and keep repeated blocks, including reversals. OS caches were not flushed. The two OSes have different memory visibility, defaults and filesystem semantics even on the same hardware.
- Compare against each platform's own control: 2,319 class hashes, contents of all entries of 16 JARs, and generated version resources. The final combination additionally checked **whole JAR bytes** (including archive metadata), unchanged tracking-file content, 29 in-process compilations and the expected optimization hit counts. This establishes output equivalence for this workload, not general API equivalence.

## 1. Remove repeated work before tuning I/O

Four balanced blocks per platform, same workload. G reuses a single `git rev-parse HEAD` for the pinned checkout rather than launching Git for each module's version file. It retains the output and falls back for unsupported configurations such as nested repositories. J runs javac inside the Maven JVM rather than forking it.

| Variant | Windows s | WSL2 s | Gap s |
|---|---:|---:|---:|
| A: original | 57.689 | 35.924 | +21.765 |
| G: Git reuse | 54.949 | 34.725 | +20.223 |
| J: in-process javac | 26.607 | 12.436 | +14.171 |
| GJ: both | 22.870 | 11.942 | +10.928 |

J was the larger change; G alone was noisy. A separate process census showed **29 compiler JVMs plus a javac version check** with G, none with GJ. This removes repeated VM startup, class loading and warmup and allows reuse of heap/JIT state; it is **not** a measurement of process creation alone. In-process compilation also gives up per-fork heap and isolation boundaries. Later build comparisons keep GJ in both arms.

## 2. Move the working set, then locate the expensive calls

| Placement experiment (six blocks each) | Windows NTFS s | Windows ReFS s | WSL2 ext4 s | NTFS gap -> ReFS gap s |
|---|---:|---:|---:|---:|
| Source and generated outputs only | 23.473 | 20.067 | 13.652 | 9.821 -> 6.415 |
| Complete working set, including JDK, Maven, Git, repository, home and temp | 29.395 | 23.695 | 17.593 | 11.802 -> 6.102 |

The latter is the historical **uninstrumented** baseline. Moving the working set mattered; this intervention did not isolate ReFS from filters or cache state. In separate JFR runs, matching heap, collector and active processor count did not eliminate the gap. A 30-byte JAR read took about 414 ms in one slow Windows build, but did not recur in the later kernel capture: a tail event, not a fixed cost.

Two paired pre-combination Maven EventSpy/Java-agent traces measured **20.941/16.291 s** and **18.876/14.731 s** (Windows/WSL2). Outermost main-thread file operations accounted for **3.861/4.650 s** and **3.371/4.145 s** of the respective gaps. Even hypothetically making *all* path and write operations as fast as WSL2 left **3.002 s** and **2.566 s** in those builds. This motivated experiments on access checks, tracking files and opens, not just small writes.

## 3. Test five candidates, retaining their correctness boundaries

| Candidate and layer | What the intervention established | Boundary / end-to-end status |
|---|---|---|
| Buffer class writes (javac) | 2,319 class files, 7,977,068 bytes, 11,591 writes; 6,954 writes were at most 8 bytes. Buffering cut observed channel writes by about 75%. In eight build blocks Windows saved 0.790 s on average, WSL2 lost 0.472 s. | Estimated gap reduction 1.262 s, paired interval crosses zero. A buffer does not remove file creation or close. |
| Resolve known source paths by handle (Windows JDK experiment) | At fixed path length, seven additional components produced **22,568** additional `FindFirstFileW` calls on 3,224 Resolver requests. Of 4,993 javac requests, 1,854 were distinct Java sources, 599 dependency JAR requests, and 2,233 virtual ZIP paths; not every request walks a real directory. A JAR-only trial saved about 41 ms locally. The source-only path returned identical results for all 1,854 inputs; **0.323 -> 0.059 s**, faster in 12/12 blocks. | A restricted allowlist, not a drop-in replacement for `toRealPath` across links, missing paths or casing rules. No stable isolated whole-build gain. |
| Treat known immutable inputs as read-only (JDK ZipFS) | For private offline dependency JARs and `ct.sym`, skip the writable probe but keep the read-access check; **629/778** opens qualified. Target-operation gap fell by **0.288 s** in eight balanced blocks. | Do not apply to writable reactor outputs. Whole-build gap **4.400 -> 3.917 s**, paired approximate 95% interval for reduction **[-0.885, 1.853] s**. |
| Defer owner lookup (Plexus-IO 3.4.2 / Maven JAR plugin) | WSL2 used `unix:*`; Windows used `basic:*` plus **3,698** `owner:*` queries. In the audit these queries took **0.364 s** on Windows and the owner name was consumed **zero times**. In two focused comparisons the *net* attribute gap was 0.239/0.267 s, not the entire Windows owner time. | Retrieve owner only if consumed; whole JAR bytes unchanged in the combination. Not evidence that other archive formats never need owner metadata. |
| Reuse tracking-file reads (Maven Resolver) | `_remote.repositories`: **3,224 requests, 828 distinct paths**. On the fixed private offline repository, 828 initial reads followed the normal synchronized/file-lock path and 2,396 repeated reads reused cloned properties. | Cache hits do not reacquire the OS lock or observe concurrent writes. Do not deploy as-is against shared, mutable repositories. No standalone whole-build gain claimed. |

**Independent write control.** Replay the real file bytes and write lengths with native Windows `WriteFile` and Linux `write`, without a JVM. Across 12 balanced blocks, merging writes changed the write loop from **0.1580 to 0.0766 s** on ReFS and **0.0143 to 0.0106 s** on ext4: **0.0776 s** of gap removed. Including create and close, the remaining lifecycle gap was **0.2919 s**. This demonstrates sensitivity to call granularity below Java; it does not explain a six-second build gap.

## 4. Combine the candidates: does the whole build improve?

Both platforms kept GJ and applied applicable changes; only Windows had the source-handle path. Control had no candidate agents, treatment included their hooks. Times include that overhead. Four order-balanced blocks, warm-up excluded:

| Block | Windows control / fast s | WSL2 control / fast s | Control gap s | Fast gap s | Gap reduction s |
|---|---:|---:|---:|---:|---:|
| 1 | 16.523 / 15.879 | 13.690 / 12.211 | 2.833 | 3.668 | -0.835 |
| 2 | 17.227 / 16.039 | 12.009 / 12.055 | 5.218 | 3.984 | +1.234 |
| 3 | 17.427 / 15.084 | 14.037 / 12.600 | 3.391 | 2.484 | +0.907 |
| 4 | 17.809 / 14.940 | 12.072 / 14.681 | 5.737 | 0.259 | +5.478 |
| **Mean** | **17.247 / 15.485** | **12.952 / 12.887** | **4.295** | **2.599** | **+1.696** |

Windows improved 4/4 times. The gap narrowed 3/4 times; block 4 includes a **2.609 s WSL2 slowdown**. The observed 39.5% reduction uses **4.295 s**, not the earlier 6.102 s, as denominator. The approximate paired 95% t interval for reduction is **[-2.568, 5.960] s**. Do not add the five local effects or interpret the combination as five independent product fixes.

## 5. What remains after all five changes?

Four **new** interleaved pairs with the combination active, the same Maven goal/operation observers on both platforms, and output verification. Each row is an exclusive outermost main-thread category or the wall-time remainder. The paired wall gaps were **-2.601, +2.420, +1.596, +2.577 s**. Their **+0.998 s mean**, not 2.599 s, is the denominator below. Positive contributions can sum to more than 100% because other rows favor Windows.

| Exclusive category | Windows s | WSL2 s | Gap s | Share of this traced gap |
|---|---:|---:|---:|---:|
| File/stream open | 0.770 | 0.210 | +0.560 | 56% |
| Path normalization | 0.592 | 0.065 | +0.527 | 53% |
| Metadata | 1.066 | 0.855 | +0.211 | 21% |
| Write | 0.240 | 0.082 | +0.158 | 16% |
| Close | 0.241 | 0.123 | +0.118 | 12% |
| ZipFS open | 0.492 | 0.395 | +0.096 | 10% |
| Read | 0.989 | 1.077 | -0.088 | -9% |
| Directory listing / mutation | 0.318 | 0.488 | -0.171 | -17% |
| Uncovered wall time | 12.409 | 12.821 | -0.413 | -41% |
| **Build wall** | **17.116** | **16.118** | **+0.998** | **100%** |

**Open and path were slower on Windows in every pair**, by 0.462-0.657 s and 0.511-0.556 s respectively. Within open, 2,318 javac output-stream opens cost **0.318 vs 0.070 s**, a **0.247 s** gap before writing any bytes (44% of open). Within path, two further paired call-site traces explained about 95% of their own **0.529/0.540 s** path gaps:

| Path site (subset, not extra wall time) | Calls/build Windows / WSL2 | Windows s | WSL2 s | Gap s |
|---|---:|---:|---:|---:|
| javac `FSInfo.toRealPath` | 4,993 / 4,993 | 0.194 | 0.040 | +0.154 |
| javac `caseMapCheck` call to `toRealPath` | 4,080 / 0 | 0.144 | 0.000 | +0.144 |
| Resolver canonical lock key | 828 / 828 | 0.127 | 0.011 | +0.117 |
| ZipFS removal/close: resolve path again | 778 / 778 | 0.103 | 0.009 | +0.094 |

The case check is **additional work**: this javac returns immediately on its case-sensitive branch, otherwise resolves the actual spelling with `NOFOLLOW_LINKS`. Dropping that check would change semantics. The other three sites make **the same number of requests at different costs**. ZipFS close is distinct from the writable check already avoided at open.

**Unresolved:** read gaps ranged from -0.870 to +1.160 s and uncovered gaps from -3.039 to +1.087 s. Uncovered does not mean non-I/O. A separate Windows WPR ETL/JFR build (zero lost events/buffers) showed 1.338 s and 1.243 s of aggregate `WdFilter` and `mssecflt` callbacks across JVM threads. Those are neither additive main-thread stalls nor evidence that disabling a filter would recover that time. WSL user-mode CPU samples are not an equivalent kernel I/O/scheduler trace. To attribute the variable remainder, capture synchronized per-run build windows and runnable/running/blocked time on **both** platforms. No system or Defender settings were changed.

## Separate result: Dubbo test execution, not build time

With the same 409 suites, 4,859 cases, 40 skipped, zero failures and the same pre-existing `NetUtilsTest#testRepeatedStatusChecking` exclusion, a focused test-only pair took **377.043 vs 378.053 s** (Windows **1.010 s faster**). An earlier single full build+test pair took **415.413 vs 396.701 s** (Windows **18.712 s slower**). Neither is a stable test mean; do not combine them with the build budget.

The test investigation found opposing effects. Four pre-refusal log intervals totaled **8.251 vs 0.029 s**, while `BitListTest` took **12.650 vs 39.370 s**. Dubbo rewrote a nominal loopback address to a non-loopback local interface. An independent socket control reproduced slow Windows refusal there, but not on loopback or on successful connects. In two test-only A/B blocks, a private hosts-file alias kept two test classes' refusal destination on loopback. With assertions unchanged, the **sum of five method times** went from **16.652/7.511 s** to **8.521/7.453 s** (Windows/WSL2). Separately, a JVM-private hosts fixture took three name-resolution methods from **7.856/2.977 s** to **0.285/0.281 s**. These fixture changes were not applied to the reported full build or full test. No production networking or global DNS change was required.
