# Roadmap and honesty

Executed: deterministic policy simulator; disposable kind; Kueue `v0.19.6` ResourceFlavor/ClusterQueue/LocalQueue/Workload experiments; quota exhaustion and borrowing; fair-share weighted status; cohort reclaim preemption; starvation avoidance; and Volcano `v1.12.0` PodGroup gang success/failure.

Not claimed as executed: physical GPUs, node-level extended-resource advertisement, GPU topology-aware placement, Prometheus/Grafana, real accelerator metrics, MIG/NVLink/RDMA, or production scheduler benchmarks. The simulator remains a companion for topology/fragmentation what-if analysis.

## Proposed real-workload stages

These are future experiments; existing Kueue and Volcano evidence uses simulated accelerator capacity and does not establish GPU execution.

1. Package existing quota, preemption, starvation and gang evidence with its simulated-hardware boundary.
2. Run a real distributed CPU job with Ray; interrupt a worker, restore a checkpoint from object storage, and record queue wait, completion time, resource use and recovery.
3. Demonstrate Slurm as a separate backend: queue priority, allocation limits, cancellation and job accounting. Do not imply it behaves identically to Ray or Kubernetes.
4. Measure fairness and scheduling of actual workload pods under Kueue/Volcano; distinguish pod execution from accelerator placement.
5. Consider a real GPU only for a defined question that CPU work cannot answer; document hardware, budget, cost, teardown and observed limitations.
