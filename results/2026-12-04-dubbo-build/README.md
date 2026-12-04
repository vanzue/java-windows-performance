# Apache Dubbo build study: evidence index

[Investigation, measurement contract and interpretation](../../docs/investigations/2026-12-04-dubbo-build-gap.md). These are independent experiment families; block numbers only pair rows **within the same file and experiment**. Positive gap means Windows slower. Save time on a platform = control minus treatment; gap reduction = Windows saved minus WSL2 saved.

| File | Samples and interpretation |
|---|---|
| [reactor.csv](reactor.csv) | Four blocks of A (original), G (Git reuse), J (in-process javac), GJ (both). `win`, `wsl`, `gap` are build wall seconds. |
| [volumes.csv](volumes.csv) | Six complete-working-set blocks. `C`, `D`, `L` are Windows NTFS, Windows ReFS and WSL2 ext4 wall seconds. |
| [class-buffer.csv](class-buffer.csv) | Eight blocks: `D` = ReFS, `L` = ext4, `0` = control, `1` = buffered. Seconds. |
| [native-write.csv](native-write.csv) | Native replay by block, volume and write mode. `write_ns` times only writes; `total_ns` includes file lifecycle. Block 0 is warm-up; use 1-12 for contrasts. |
| [source-handle.csv](source-handle.csv) | Windows-only: stock, hooked control and restricted fast build wall seconds; `_scope` columns are nested time for the allowlisted source paths. |
| [zip-input.csv](zip-input.csv) | Eight ReFS (`D`) / ext4 (`L`) blocks. A = control, B = immutable inputs. `_op` columns are nested target seconds, not additional build time. |
| [combined.csv](combined.csv) | Four blocks, rows in run order. `ws/wf` = Windows control/fast, `ls/lf` = WSL2 control/fast. Compute a gap per block before averaging contrasts. |
| [operation-budget.csv](operation-budget.csv) | Pre-combination (two pairs) and post-combination (four pairs) exclusive categories, summed across goals. Sum categories **within a pair and platform** to recover build wall time. `uncovered` includes time outside the observed session. |
| [path-sites.csv](path-sites.csv) | Two separate post-combination pairs, four nested path sites. Counts and elapsed seconds are aggregated over goals. Zero WSL2 case-check calls is measured, not missing data. These are not additional rows in the operation budget. |
| [test-fixture.csv](test-fixture.csv) | Two blocks, five test methods only. `original` vs `alias` is the refusal-destination experiment; seconds are summed method times, not build or full-suite wall time. |

The CSV snapshots contain numerical measurements and workload labels only. Raw ETL/JFR, stacks, logs, local paths, JARs, class files and toolchains are not published. Timings in the report are rounded after calculation; derive contrasts from the unrounded samples.
