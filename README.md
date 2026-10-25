<p align="center">
  <img src="assets/profile-banner.svg" alt="Harkiran Panesar — ML Systems, GPU Performance, Developer Tooling" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/Harkiran11"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:harkiran.kps@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/Harkiran11?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repositories" /></a>
</p>

Software Engineering Technology student at **McMaster University** (graduating April 2027), focused on ML systems, GPU performance engineering, and developer tooling. I like taking profiler data and custom silicon workloads and turning them into tools engineers can actually use to find bottlenecks faster.

---

## Featured Projects

| Project | What It Does | Stack & Links |
| :--- | :--- | :--- |
| **[ParquetPulse](https://github.com/Harkiran11/ParquetPulse)** | Trace analyzer for PyTorch and Neuron profiles: computes Roofline metrics, flags low-bandwidth HtoD copies, and renders an interactive flamegraph and timeline viewer with zero backend. 1M events: 412.8 MB → 16.8 MB Parquet at 68K rows/s. | `Python` `DuckDB` `PyArrow` `Parquet` `React` `TypeScript` · [Live Report](https://harkiran11.github.io/ParquetPulse/) |
| **[CUDA Matrix Multiplication Engine](https://github.com/Harkiran11/cuda-matmul-engine)** | Shared-memory tiled and register-blocked FP32 GEMM kernels benchmarked against cuBLAS on RTX 3080, with Nsight Compute and Roofline analysis. Up to 22.3× over the naive kernel. | `CUDA` `C++` `Nsight Compute` · [Live Roofline Explorer](https://harkiran11.github.io/cuda-matmul-engine/) |
| **[OmniDoc](https://github.com/Harkiran11/omnidoc)** | Multimodal document intelligence running Llama 3.2 Vision and Qwen-VL concurrently on AMD MI300X for cited Q&A over charts, tables, and scanned pages (340 pages/min). | `Python` `ROCm` `vLLM` `Gradio` · [Live Walkthrough](https://harkiran11.github.io/omnidoc/) |
| **[SimpleKafka](https://github.com/Harkiran11/Simple_Kafka)** | Partitioned append-only message broker built from scratch: custom length-prefixed TCP protocol, 1 MB segmented logs with sparse indexing, ZooKeeper controller election, and leader-follower replication. | `Java 11` `NIO` `ZooKeeper` · [Live Protocol Explorer](https://harkiran11.github.io/Simple_Kafka/) |
| **[PathFinderAI](https://github.com/Harkiran11/PathFinderAI-RAG-chatbot)** | LangGraph + FastAPI career RAG assistant grounded in McMaster career documents, salary data, and live job tools (1.0 relevance@3, 5.4 ms mean retrieval). | `Python` `FastAPI` `LangGraph` · [Live Demo](https://harkiran11.github.io/PathFinderAI-RAG-chatbot/) |
| **[Ride Matching Engine](https://github.com/Harkiran11/ride-match)** | Dispatch simulation implementing a hash table registry, BFS zone search, Dijkstra with a min-heap, merge-sort ETA ranking, and a BST trip log — no external libraries. | `Python` `Data Structures` · [Live Dispatch Demo](https://harkiran11.github.io/ride-match/) |
| **[load_pilot](https://github.com/Harkiran11/load_pilot)** | Freight dispatch platform with live load-board ingestion, atomic truck scheduling, ML bid pricing, and a full audit trail. 1st place at the McMaster SFI Challenge. | `FastAPI` `React` `PyTorch` `SQLite` |
| **[ML Experiment Tracker](https://github.com/Harkiran11/ml-experiment-tracker)** | High-throughput dashboard for ML training runs with Redis read caching in front of PostgreSQL and write invalidation (sub-100 ms reads under load). | `React` `Flask` `Redis` `PostgreSQL` `Docker` · [Live Demo](https://ml-experiment-tracker-1.onrender.com) |

---

## Technical Focus

- **Performance & Profiling:** Roofline modeling, Nsight Compute, DuckDB query profiling, Parquet row-group pruning, latency quantiles (p50/p95/p99), CI regression gates
- **Systems & Kernels:** CUDA C++ (shared memory tiling, coalescing, register blocking), Java NIO, ZooKeeper coordination, replication, custom binary protocols
- **ML Infrastructure:** PyTorch traces, AWS Neuron / Neuron Explorer, vLLM vision serving, ROCm, LangGraph agentic workflows
- **Developer Tools:** React + TypeScript interactive visualizations (flamegraphs, timelines, protocol explorers), FastAPI, pytest, mypy strict, GitHub Actions

---

## Experience Snapshot

- **TD Bank** — Software Engineer Intern (Jan–Apr 2026): rebuilt Java Spring Boot identity services (30% faster login), led a zero-downtime Transmit Security cutover across two production sites, verified 25+ dependent services with automated pytest/JUnit tests.
- **City of Toronto** — IT Trainee, Infrastructure & Platform Services (Sep–Dec 2025): built Node.js health telemetry APIs for 500 Linux servers, centralized Splunk logging and alerting (35% faster incident resolution).

---

<p align="center">
  <sub>Open to ML Systems, Performance Engineering, and Developer Tooling internships &amp; new-grad roles.</sub>
</p>
