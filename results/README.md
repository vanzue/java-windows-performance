# Published results

No measurements have been imported. This directory is reserved for reviewed,
sanitized evidence, not raw machine-wide captures.

Use a new directory for each study, for example:

```text
YYYY-MM-DD-workload-study/
  README.md                 Scope, result summary, caveats, and report links
  protocol.json             Frozen configuration, order, and timing contract
  environment.json          Reviewed hardware/software context
  attempts.json             Every attempt, status, and exclusion rationale
  summary.json              Derived statistics and accounting
  samples.csv               Individual retained measurements
  provenance.json           Original and sanitized artifact hashes
  runs/
    <run-id>/               Reviewed per-run metadata and relevant text evidence
```

This is a proposed layout, not an implemented schema or exporter.

Never overwrite an existing study to replace its results. Keep warm-up,
uninstrumented, and diagnostic samples identifiable and separate. Preserve
failure and correction history without publishing sensitive raw artifacts.

Do not commit ETL/JFR recordings, process-wide dumps, user-profile paths,
credentials, private endpoints, caches, installed tools, or generated binaries.
`results/local/` is ignored for unpublished working data.
