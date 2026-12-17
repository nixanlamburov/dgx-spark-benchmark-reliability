# Evidence notes

This directory contains a selected public record of the NIXAN four-node DGX Spark benchmark incident. It is an editorial extraction from stored files, not a raw-log archive or an independently reproduced hardware investigation.

## Files

- [summary.json](summary.json) contains the sensor-triggered interruption, the collector change, the observer-interrupted attempt, the completed attempt, and their qualifications.
- [provenance.json](provenance.json) identifies the privately retained originals by role, original basename, byte size and SHA-256. Full internal paths are omitted.

Source identifiers beginning `C` refer to controller, collector, policy and incident records. Identifiers beginning `R` refer to run, delivery and validation records. Some originals appear in both groups because two read-only reviews independently collected them. An identical hash identifies identical source bytes.

Hashes preserve provenance for the owner. They do not independently authenticate the content for readers who do not possess the originals. The public JSON is intentionally not claimed to have the same bytes or hash as a private source.

## What completion means

The successful run's explicit native result records `COMPLETE`, `completed=true`, `delivery_complete=true`, `raw_exit_code=0` and a successful `turn.completed` event. Its final-answer artifact exists, is nonempty, and has the same SHA-256 as the artifact recorded in that result. The answer's contents are not published here.

The result uses `completion_scope=delivery_only`. Its `task_success`, `requirements_met` and `reference_tests_passed` fields are null. Its quality field was `NOT_SCORED` when the run ended. These execution records therefore establish delivery and operational completion; any later legal assessment is a separate review.

The reported cleanup checks cover the owned client, relay, tunnel and idle-engine drain. The result does not assert complete descendant tracking or complete job containment. An empty runner-level operational-fault list also does not claim that every internal agent tool call was error-free.

## Retained status-field inconsistencies

The public extraction preserves these fields rather than silently discarding them:

| Field | Stored value | Interpretation |
|---|---|---|
| Generic operator `lifecycle` | `RUNNING` | Stale alongside the dedicated terminal stage and end timestamp |
| Operator `live` | `true` | Live-execution configuration, not a claim that the process is still running |
| Native lifecycle `final_event` | `false` | Does not agree with the separate result's recorded successful terminal event |
| Dedicated benchmark stage | `KALINA_BENCHMARK_FINISHED` | Terminal benchmark-stage record |
| Native result `terminal_event` | `turn.completed`, success true | Explicit terminal-result evidence used with exit code, artifact and delivery fields |

The publication relies on the explicit native result, verified answer artifact and dedicated terminal fields. It does not infer a healthy running process from `live=true` or pretend all status fields were consistent.

## Counts and time intervals

The 87 completed requests are dynamically issued model calls within one legal-case task. The source relay log contains 87 begin events and 87 complete events. There is no established fixed plan of 87 test cases.

The completed run has a **1,322.53-second runner window** and a **1,309.354-second native-client interval**. The observer-interrupted run has corresponding intervals of **308.061** and **298.651 seconds**. The fan-triggered attempt's **45.733 seconds** is its native-client interval. These fields use different boundaries; they are not interchangeable end-to-end wall-clock measurements or a speed comparison.

The sensor-error and cancellation timestamps are approximately 14.5 milliseconds apart. That is a difference between log timestamps, not a measured physical-fault detection latency.

## Configuration and hardware limits

The first AIRAG disable receipt still reported `loaded_after=true`; the later receipt established `collector_loaded=false` and absence of old collector/transport processes. The follow-up, rather than the command return alone, supports the stopped-state claim.

Custom fan, RTC and ACPI observations were intentionally absent in the simplified run. Native NVIDIA UI health was `NOT_VERIFIED_BY_RUNNER`. Operational completion cannot establish that the EC firmware was repaired, that fan readings remained positive or that the cluster was continuously thermally healthy.

The earlier four-node episode and its reported recovery after AC power removal were unverified operator history in the supplied audit packet. The 16 December transient reading on Spark-02 has separate, directly inspected evidence.

## Publication boundaries

Raw legal documents, prompts, final legal answers, credentials, private host addresses, home-directory paths and full transcripts are omitted. No new cluster workload or configuration change was made to produce this publication. The stored offline validation receipt describes an earlier local test run; it is not a new hardware test.

For interpretation, read the [technical report](../docs/incident-report.md).
