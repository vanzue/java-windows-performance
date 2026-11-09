# Benchmark contracts

No workload definitions have been imported yet.

Give each workload its own definition rather than putting unrelated studies
under a single global configuration. A future contract should record:

- Source repository and immutable revision.
- Included modules, build goals, test policy, and output checks.
- JDK vendor, version, architecture, JVM options, and tool hashes.
- Build-tool and dependency versions, cache policy, and offline/online mode.
- Platform-specific commands and intentional differences.
- Timed boundaries, preparation steps, and repetition protocol.

Keep host-local installation paths configurable. A contract describes the
required work; study-specific machine metadata belongs with the study.
