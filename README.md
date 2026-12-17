<p align="center">
  <a href="https://www.nixan.ai/">
    <img src="assets/brand/nixan-logo.webp" alt="NIXAN AI — Applied Intelligence" width="360">
  </a>
</p>

# Four DGX Sparks: restoring benchmark reliability

**NIXAN AI · Engineering incident report · 16 December 2026**  
Published 17 December 2026. All incident times are UTC.

**A distributed benchmark completed after we removed custom hardware-sensor polling and mandatory observer deadlines from its execution path.** The successful run recorded **87 requests sent, 87 completed, and 1,322.53 seconds of elapsed run time**, with final delivery and cleanup confirmed.

This is the operational resolution of a benchmark-control problem. The underlying embedded-controller (EC), fan-tachometer and RTC symptoms remain an open hardware diagnosis.

**[Read the designed case study](https://nixanlamburov.github.io/dgx-spark-benchmark-reliability/)** · [Full technical report](docs/incident-report.md) · [Evidence summary](evidence/summary.json) · [Source provenance](evidence/provenance.json)

## The deployment

Four NVIDIA DGX Spark GB10 systems, with 128 GB unified memory per node, running a distributed DeepSeek V4.1 Flash 1214 Uncensored workload using tensor parallelism across four nodes (TP4). The recorded network configuration used switched ConnectX-7 200 Gb/s RDMA. The workload was the **Bulgarian Law Case Benchmark**.

The software and firmware inventory in the incident notes is historical: DGX OS 7.5.0, kernel `7.0.0-1027-nvidia-64k`, NVIDIA driver `580.196.07`, CUDA `13.0.3`, EC `3.13.7`, and SoC firmware `2.158.15`. It is not a newly collected inventory or a recommended version matrix.

## What interrupted the tests

Two distinct mechanisms were recorded:

1. **A hardware reading became an immediate cancellation decision.** At 12:41:40.634858 UTC, Spark-02 returned an explicit zero fan-speed reading. The recorded sensor-error and cancellation timestamps are about 14.5 milliseconds apart. The client ended after 45.733 seconds without a final answer. Fan readings returned to 2,081 / 2,117 RPM around 12:41:46, without a reboot. Physical fan stoppage was not established.
2. **The observation process became a runtime dependency.** A later run stopped with `OBSERVER_STALE` after 308.061 seconds. It had sent 23 requests and completed 22. Mandatory screenshot/UI observation could therefore interrupt the workload independently of a model failure.

The earlier four-node history included reported frozen RTC readings, zero fan tachometers and low GPU clocks. The incident packet does not establish a firmware root cause or independently verify the reported recovery after AC power removal. See the [technical report](docs/incident-report.md#embedded-controller-symptoms-and-the-limits-of-the-diagnosis).

## What changed

| Component | Earlier behavior | Revised behavior |
|---|---|---|
| Custom visual telemetry collector | Additional collection alongside the vendor interface | Disabled; stopped state verified |
| Benchmark hardware polling | Custom fan / RTC / ACPI readings could trigger cancellation | Removed from the simplified runner |
| Screenshot and chat observer | Required fresh observation; stale observation could stop the run | No external observer or screenshot lease required |
| Test duration | Overall runtime budget in the previous runner | Explicit until-complete mode, with overall limits set to `null` |
| Chat and status checks | Observation was coupled to execution | Detached process; read-only status queries do not control the run |
| Native NVIDIA monitoring | Available for the operator | Remains advisory; the runner does not certify its readings |
| Execution protections | Memory, identity, ownership and cleanup checks | Retained, including explicit STOP and engine-metrics freshness |

The earlier observer-interrupted run had a six-hour budget and stopped after about five minutes. **That interruption was caused by the stale observer, not by expiry of the runtime budget.** Removing the overall deadline was a separate policy change.

## Recorded outcome

| Recorded attempt | Runner window | Native client | Requests sent / completed | Terminal result |
|---|---:|---:|---:|---|
| Fan-reading guard, 16 December | — | 45.733 s | 7 / 6 | Cancelled before final delivery |
| Required observer, 16 December | 308.061 s | 298.651 s | 23 / 22 | `OBSERVER_STALE` · interrupted |
| Simplified until-complete runner, 16 December | **1,322.53 s** | 1,309.354 s | **87 / 87** | **`BENCHMARK_COMPLETED` · native lifecycle `COMPLETE`** |

The final run recorded exit code 0 in the native lifecycle evidence, no operational faults, an active Memory Guard, and verified client, relay, tunnel and engine-drain cleanup. **87 is a count of relay requests, not a count of legal cases or a model-quality score.** Runner windows and native-client intervals have different boundaries. These are separate recorded attempts, not a controlled performance comparison. The native result is explicitly scoped to `delivery_only`; task requirements and legal correctness were not validated by its completion status.

One legacy status snapshot retained a stale generic `lifecycle=RUNNING` field. Its `live=true` field denotes live-execution mode, while a separate lifecycle flag remained `final_event=false`. The publication establishes completion from the explicit result receipt, final-answer artifact and dedicated terminal fields. The [evidence notes](evidence/README.md) preserve these reporting inconsistencies.

## What the result establishes

The revised execution path allowed the recorded benchmark to deliver its final answer and clean up normally without a mandatory chat/UI observer. This is evidence of workflow recovery for that run.

It does **not** establish a repaired EC firmware defect, prove that all zero-RPM readings were false, quantify a throughput improvement, or qualify the cluster for continuous production operation. The simplified runner explicitly recorded hardware channels as `NOT_OBSERVED` and native UI health as `NOT_VERIFIED_BY_RUNNER`.

Factory thermal and power protections were not replaced by this change. NVIDIA documents automatic fan control, power/clock management and protective shutdown in its [DGX Spark hardware guidance](https://docs.nvidia.com/dgx/dgx-spark/hardware.html#thermal-management).

## Repository contents

| Resource | Purpose |
|---|---|
| [Technical report](docs/incident-report.md) | Incident timeline, engineering changes and scope of the conclusion |
| [Evidence summary](evidence/summary.json) | Selected, sanitized machine-readable findings |
| [Provenance manifest](evidence/provenance.json) | Source identifiers and hashes of the privately retained originals |
| [Evidence notes](evidence/README.md) | Extraction method, limitations and the residual status-field inconsistency |
| [Designed case study](https://nixanlamburov.github.io/dgx-spark-benchmark-reliability/) | NIXAN-branded public reading view |

The public package contains aggregate operational evidence. Original legal documents, prompts, model responses, authentication material and host-identifying configuration are excluded. The source hashes identify retained originals; they are not a substitute for independent access to those originals.

---

**[NIXAN AI](https://www.nixan.ai/) · Applied Intelligence**  
[GitHub profile](https://github.com/nixanlamburov) · [Bulgarian Law Case Benchmark](https://nixanlamburov.github.io/bulgarian-law-case-benchmark/)
