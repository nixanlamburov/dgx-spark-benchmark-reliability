# Four DGX Sparks: restoring benchmark reliability

**NIXAN AI engineering report**  
Incident evidence: 13–16 December 2026 · Publication: 17 December 2026  
All incident timestamps below use UTC.

## Executive finding

The benchmark system had acquired observation dependencies that could terminate useful work: a custom hardware-sensor guard and a mandatory screenshot/UI observer. We removed custom hardware polling from the revised runner, disabled the additional custom collector, removed the observer lease and separated benchmark execution from the chat session. The runner was also changed to support a genuine until-complete mode.

The subsequent recorded run delivered its final answer, completed **87 of 87 relay requests**, and finished with verified cleanup. Its recorded elapsed run time was **1,322.53 seconds**, or **22 minutes 2.53 seconds**. The native harness recorded `COMPLETE`, delivery complete and exit code 0.

This establishes recovery of the benchmark workflow in that run. It does not settle the separate investigation into embedded-controller, RTC and fan-tachometer behavior. Selected operational evidence is published in [summary.json](../evidence/summary.json); source identifiers and original-file hashes are in [provenance.json](../evidence/provenance.json).

## System and scope

The deployment consists of four NVIDIA DGX Spark GB10 nodes with 128 GB unified memory per node. The incident notes describe a DeepSeek V4.1 Flash 1214 Uncensored inference workload distributed across all four nodes with TP4 and a switched ConnectX-7 200 Gb/s RDMA network. A Mac Studio acts as the operator workstation.

The workload is the **Bulgarian Law Case Benchmark**. This report evaluates execution and completion, rather than legal-answer quality. Request counts describe the relay's model requests within one workload; they are not independent legal test cases.

The notes record DGX OS 7.5.0, kernel `7.0.0-1027-nvidia-64k`, driver `580.196.07`, CUDA `13.0.3`, EC `3.13.7` and SoC firmware `2.158.15`. Those entries were not re-inventoried for this publication. No new cluster test, firmware change or monitoring change was performed to write this report.

## The incident sequence

### A transient reading triggered immediate cancellation

On 16 December, a benchmark started at **12:41:00**. At **12:41:40.634858**, Spark-02's fan sensor returned **0 RPM**. At **12:41:40.649354**, the custom guard initiated cancellation. The two recorded timestamps are approximately **14.5 milliseconds** apart; this is a log timestamp gap, not a measured physical-fault detection latency.

The client ended at approximately **12:41:45** with a recorded duration of **45.733 seconds**, before final delivery. Around **12:41:46**, the two fan readings were again **2,081 and 2,117 RPM**, without an intervening reboot or AC power removal.

The highest recorded GPU temperature on Spark-02 in this attempt was **63°C**. Recorded thermal/power-brake counters did not increase, and the inspected kernel-log interval contained no matching NVIDIA Xid, RTC-read or OOM event. These observations constrain the diagnosis; they do not prove that the zero reading was harmless or that the physical fan never paused.

The separate visual collector was already disabled at this point. The V1 benchmark guard nevertheless continued to read fan, RTC and ACPI interfaces using a nominal three-second polling delay, alongside NVIDIA's monitoring interface. Actual cycles also included collection and transport time. Disabling one dashboard had therefore not removed the benchmark's own hardware-reading and cancellation path.

The support draft preserving these facts was an internal draft. This publication does not represent a submitted NVIDIA support case or vendor-confirmed diagnosis.

### The extra collector was stopped and verified

Later on 16 December, a recorded disable/stop action for the custom AIRAG telemetry collector completed at **14:45:11 UTC**. A follow-up check at **14:46:00 UTC** recorded that the collector was not loaded and that the old collector and transport processes were absent.

This is a verified configuration change. It is not, on its own, evidence that the embedded-controller symptoms disappeared.

### A required observer became a second failure path

The later full-run attempt recorded **23 requests sent and 22 completed**, then entered `HOLD` with reason **`OBSERVER_STALE`**. Its recorded elapsed time was **308.061 seconds** and the native lifecycle was interrupted.

The observation policy required fresh UI/screenshot evidence on a short lease. When that requirement became stale, the benchmark control layer stopped the client. A model or GPU failure was not needed to trigger this interruption.

That runner had a **21,600-second overall budget**. The observed interruption occurred after about five minutes; the six-hour limit did not expire. Observer removal and unlimited-duration support were distinct changes, even though both were included in the simpler execution policy.

### The simplified run finished

The next recorded simplified run completed **87 requests sent / 87 completed**. It ended with `BENCHMARK_COMPLETED`, dedicated benchmark stage `KALINA_BENCHMARK_FINISHED`, native lifecycle `COMPLETE`, delivery complete and native exit code **0**.

The terminal status was recorded at **16:37:28.276 UTC** on 16 December. The runner's elapsed-time field was **1,322.53 seconds**. The native client interval was separately recorded as **1,309.354 seconds**. Its operational-fault list was empty, Memory Guard was `ACTIVE_VERIFIED`, and cleanup checks confirmed client exit, relay closure, tunnel closure, owned-resource cleanup and an idle engine. The result scope was `delivery_only`: task adequacy and legal correctness were not established by completion. Cleanup verification concerned the owned dispatch and listed resources; full descendant tracking and complete job containment were not asserted.

The original operator snapshot retained a stale generic `lifecycle=RUNNING` value. Its `live=true` field comes from live-execution configuration and does not indicate a still-running process. The native lifecycle also retained `final_event=false`, while the separate result receipt records `turn.completed` with success and exit code 0. Completion is supported by that explicit result, the final-answer artifact and the dedicated terminal fields. These residual reporting inconsistencies are retained in the public evidence notes.

## The engineering change

The revised policy makes execution independent of manual observation:

| Area | Revised behavior |
|---|---|
| Process lifetime | Detached operating-system session with persistent logs |
| Hardware telemetry | No custom fan, RTC or ACPI polling by the simplified benchmark runner |
| UI observation | No mandatory screenshot, observer handoff, chat lease or observation heartbeat |
| Runtime budget | Until-complete mode uses actual `None` / `null` overall limits and deadlines |
| Status queries | Read saved state and logs without stopping or restarting the workload |
| Operator monitoring | NVIDIA's native UI remains available as an advisory interface |
| Completion | Requires natural final delivery, successful native completion and verified cleanup |

The earlier runner and historical records were preserved. The change introduced a simplified runner and a recorded native-harness revision, rather than rewriting the outcomes of interrupted attempts.

### Protections that remain active

The retained controls include the existing Memory Guard, source/plan identity checks, model/rank/engine identity checks, exclusive workload admission, explicit STOP, engine-metrics freshness, owned-process cancellation and confirmed engine drain. Owner-loss cleanup remains independent of the UI observer.

Per-operation I/O timeouts also remain. A **361-second cleanup-phase budget** applies only after actual cancellation or finish begins; it is not an overall benchmark deadline and is not armed during a healthy running workload. An optional explicitly bounded test mode remains available.

NVIDIA's native thermal and power behavior was not replaced. Its documentation describes automatic fan-speed management, power/clock reduction and protective shutdown. It also distinguishes a GPU's `T.Limit` value—remaining thermal headroom—from its measured temperature. A lower GPU clock by itself is insufficient to identify thermal throttling. [NVIDIA hardware guidance](https://docs.nvidia.com/dgx/dgx-spark/hardware.html#thermal-management).

The local use of NVIDIA's native monitoring interface is supported by the operational records. NVIDIA separately documents real-time monitoring through its [DGX Dashboard](https://docs.nvidia.com/dgx/dgx-spark/dgx-dashboard.html). That documentation does not imply that the dashboard duplicates every custom measurement or that a successful benchmark verifies its readings.

## Embedded-controller symptoms and the limits of the diagnosis

Earlier operator history described all four nodes showing zero fan-tachometer readings, RTC readings that stopped advancing, and GPU clocks around **520–721 MHz** under load. Recovery was reported after complete AC power removal. The later audit packet explicitly treated the severe four-node event and its recovery as **unverified operator history**; it did not contain sufficient artifacts to validate that sequence independently.

The directly inspected 16 December incident is narrower: a zero-RPM reading on **Spark-02** triggered cancellation by the custom guard. A subsequent sample returned nonzero readings without a reboot. It should not be merged into the earlier four-node event as though both had a proven common cause.

The internal audit considered several possibilities: an RTC-write/EC-mailbox interaction, contention involving reads, a tachometer or EC reporting glitch, and an actual brief fan interruption. It did not confirm an EC firmware defect. Parallel collection across separate nodes also does not by itself prove contention inside any individual node's embedded controller.

A relevant [independent investigation on NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/stuck-gpu-clock-on-gb10-500-850-mhz-traced-to-a-clock-write-in-the-ec-mailbox-workaround-and-firmware-request/391208) reports EC/RTC interactions and a similar symptom pattern. Its later follow-up reports a further trigger despite the initial workaround. The author is an independent community contributor; this is external context, not NVIDIA confirmation or proof of the mechanism on the NIXAN cluster.

## Interpreting the result

**Supported conclusion:** removing observation-dependent cancellation paths allowed the recorded distributed benchmark to complete naturally, with all relay requests completed and cleanup confirmed.

**Remaining uncertainty:** the simplified runner intentionally stopped collecting custom hardware channels. It marked fan, RTC and ACPI state as `NOT_OBSERVED`, positive fan RPM as `NOT_CLAIMED`, and native NVIDIA UI health as `NOT_VERIFIED_BY_RUNNER`. Its success cannot establish that the EC was repaired or that zero-RPM events ceased.

This sequence is not a controlled experiment isolating each change. It does not quantify a speedup, establish a new accuracy score, demonstrate long-term stability, or provide continuous-production qualification. The practical lesson is to keep advisory observation separate from test execution while preserving the explicit controls that govern real process ownership, model identity, memory protection and cleanup.

## Evidence and publication method

This report was assembled from saved operational records, policy files and the native lifecycle. Selected fields are published as sanitized JSON. Original-file SHA-256 values preserve the connection to the privately retained records; hashes alone do not let an external reader independently validate unpublished content.

The public package excludes raw case documents, prompts, generated legal answers, credentials, home-directory paths, network identifiers and full client transcripts. It publishes the operational event sequence and its limitations. The [evidence notes](../evidence/README.md) explain field selection and the legacy status inconsistency.

---

**[NIXAN AI](https://www.nixan.ai/) · Applied Intelligence**  
[Repository](https://github.com/nixanlamburov/dgx-spark-benchmark-reliability) · [Designed case study](https://nixanlamburov.github.io/dgx-spark-benchmark-reliability/)
