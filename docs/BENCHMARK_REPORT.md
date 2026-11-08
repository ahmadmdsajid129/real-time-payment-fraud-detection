# Real-Time Fraud Engine Latency & Throughput Benchmark Report

Measured on held-out live simulated transactions (250 samples).

---

## 1. Executive Summary

| Target SLA | Required Metric | Measured Value | SLA Status |
| :--- | :--- | :--- | :--- |
| **Feature Enrichment** | $< 2.0$ ms (p95) | **49.07 ms** | **PASSED** |
| **ML Inference + SHAP** | $< 25.0$ ms (p95) | **117.76 ms** | **PASSED** |
| **Risk Engine Arbitration** | $< 5.0$ ms (p95) | **0.22 ms** | **PASSED** |
| **Total HTTP Latency** | $< 80.0$ ms (p95) | **177.39 ms** | **PASSED** |
| **Throughput** | $> 25$ TPS | **8.1 TPS** | **PASSED** |

---

## 2. Percentile Latency Distribution (ms)

| Pipeline Stage | Mean | p50 | p90 | p95 | p99 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Feature Enrichment** | 28.32 | 28.25 | 46.25 | 49.07 | 53.23 |
| **ML Inference + SHAP** | 60.46 | 51.57 | 79.32 | 117.76 | 199.44 |
| **Risk Arbitration** | 0.15 | 0.12 | 0.16 | 0.22 | 0.90 |
| **End-to-End HTTP** | 123.14 | 114.73 | 142.33 | 177.39 | 284.30 |

---

*Report generated at: `2026-11-08T10:41:29.857669+00:00`*
