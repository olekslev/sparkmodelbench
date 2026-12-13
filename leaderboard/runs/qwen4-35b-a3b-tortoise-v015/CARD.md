# Qwen/Qwen4-35B-A3B-NVFP4 · SparkModelBench

1x NVIDIA DGX Spark (GB10, sm_121, 128 GB unified LPDDR5X) · Tortoise (qwen4-engine v0.1.5 @ 3bf62a4, native Rust + CUDA 13.0 sm_121)

Serving measurements and quality tasks by **Alex Ellis, OpenFaaS Ltd**. [RigMark](https://github.com/alexellis/rigmark) · [RigMark Quality](https://github.com/alexellis/rigmark-quality). Enntity adds staggered C4, prompt-logprob fidelity, and 2-hop long-context needles.

Comparison `sparkmodelbench-v1` · suite `5b0c93d554f4`

## RigMark Quality · task completion

| Task | Checks passed | Finished | Seconds | Output tokens |
|---|---|---|---:|---:|
| python-expiry | True | True | 21.80 | 1352 |
| node-idempotency | True | True | 48.90 | 3598 |
| go-worker-pool | False | False | 128.40 | 8424 |
| go-transfer-ledger | False | False | 128.20 | 8425 |
| statement-redact | False | True | 111.10 | 7357 |
| stock-transfer | True | True | 6.50 | 351 |
| payment-recovery | True | True | 12.50 | 806 |
| ticket-routing | True | True | 4.50 | 238 |
| evidence-revisions | True | True | 5.60 | 353 |
| multilingual-evidence | True | True | 5.10 | 314 |
| long-context-retrieval | True | True | 9.30 | 186 |
| security-boundary | False | True | 8.60 | 610 |

## Enntity · distribution fidelity (prompt-logprob NLL)

| Bucket | Scored tokens | Mean NLL (nats) | Perplexity | Non-finite | Seconds |
|---|---:|---:|---:|---:|---:|
| Short mix | 24,205 | 1.32311 | 3.76 | 0 | 44.51 |
| Long 32K doc | 31,466 | 0.61664 | 1.85 | 0 | 49.13 |
| Overall | 55,671 | 0.92380 | 2.52 | 0 | 93.64 |

## Enntity · long-context 2-hop needles

Overall: **24/24** (100.00%) in 489.33 s.

| Target depth | Median prompt tokens | Passed | Seconds |
|---:|---:|---:|---:|
| 16384 | 19,113 | 6/6 | 34.94 |
| 32768 | 38,153 | 6/6 | 65.30 |
| 65536 | 76,233 | 6/6 | 129.72 |
| 131072 | 144,573 | 6/6 | 259.37 |

## RigMark · generation, median

| Workload | Tok/s | Last output (s) | Output tokens | Gates |
|---|---:|---:|---:|---:|
| code | 85.04 | 68.32 | 5835 | 5/5 |
| prose | 73.76 | 20.28 | 1497 | 5/5 |
| structured | 90.58 | 9.11 | 797 | 5/5 |

## RigMark · concurrency

Code prompts started together, 256 output tokens each, median of 3 rounds. Aggregate throughput includes prefill and scheduling.

| Requests | Aggregate tok/s | Per-stream tok/s | Per-stream TTFT (s) |
|---:|---:|---:|---:|
| 1 | 76.36 | 84.69 | 0.33 |
| 2 | 92.17 | 50.27 | 0.40 |
| 4 | 124.45 | 33.04 | 0.78 |
| 8 | 162.73 | 21.90 | 0.94 |

## SparkGLM · staggered C4

| Round | Wall (s) | Stream TTFT (s) | Longest visible gap (s) | Full streams |
|---|---:|---|---:|---|
| warmup | 42.19 | 8.18, 19.05, 25.08, 9.89 | 0.99 | True |
| 1 | 40.47 | 7.10, 18.38, 24.22, 8.95 | 1.24 | True |
| 2 | 39.53 | 6.70, 17.60, 23.58, 8.41 | 0.97 | True |
| 3 | 38.54 | 6.69, 17.34, 22.94, 8.32 | 0.95 | True |

Median measured wall time **39.53 s**.

## RigMark · prefill

| Prompt tokens | First TTFT (s) | First tok/s | Replay TTFT (s) | Replay tok/s | First cache evidence |
|---:|---:|---:|---:|---:|---|
| 8192 | 2.30 | 3,561.72 | 0.03 | 329,167.84 | zero cached tokens reported |
| 32768 | 8.66 | 3,782.21 | 0.02 | 1,367,669.77 | zero cached tokens reported |
| 65536 | 17.66 | 3,712.02 | 0.03 | 2,203,261.05 | zero cached tokens reported |
| 131072 | 37.62 | 3,484.28 | 0.04 | 3,157,600.58 | zero cached tokens reported |
| 262144 | 81.09 | 3,232.70 | 0.06 | 4,080,125.76 | zero cached tokens reported |
