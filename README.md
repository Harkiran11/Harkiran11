# 👋 Hello, I'm Harkiran Panesar

<p align="center">
  <img src="assets/profile-banner.svg" alt="Harkiran Panesar — Software Engineering, ML Systems, Performance" width="100%" />
</p>

**Software Engineering Technology Student** @ McMaster University · Graduating April 2027

I build high-performance backend systems, GPU kernels, and profiling tools for machine learning workloads — turning raw traces and hardware measurements into signals engineers can act on.

> **Selected impact:** 95.9% smaller PyTorch/Neuron traces at 68K rows/s · 22.3× CUDA GEMM speedup over naive · 340 pages/min multimodal inference on AMD MI300X · 30% faster login at TD Bank.

### 📫 Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjlWMTRjMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjZIOS4zNTFWOUgxMi43NnYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzg2IDEzLjAxOUgzLjU1MVY5aDMuNTcyVjIwLjQ1MnpNMjIuMjI1IDBIMy43NzFDMi43OTIgMCAyIC43NzQgMiAxLjcyOXYyMC41NDJDMiAyMy4yMjcgMi43OTIgMjQgMy43NzEgMjRoMTguNDUxQzIzLjIwOCAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMjA4IDAgMjIuMjI1IDB6Ii8+PC9zdmc+&logoColor=white)](https://www.linkedin.com/in/Harkiran11)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harkiran.kps@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Harkiran11?tab=repositories)
[![Live Demos](https://img.shields.io/badge/Live_Demos-2F6FED?style=for-the-badge&logo=githubpages&logoColor=white)](https://harkiran11.github.io/ParquetPulse/)

---

### 📌 Featured Projects

| Project | What I Built | Stack & Live Demo |
| :--- | :--- | :--- |
| **[ParquetPulse](https://github.com/Harkiran11/ParquetPulse)** | Trace analyzer for PyTorch and Neuron profiles with a Trace-to-Roofline profiler, host-to-device copy checks, and a zero-backend React flamegraph and timeline viewer. 1M events: 412.8 MB → 16.8 MB Parquet at 68K rows/s; prunes 19/20 row groups. | `Python` `DuckDB` `PyArrow` `Parquet` `React` `TypeScript` · **[Live Report](https://harkiran11.github.io/ParquetPulse/)** |
| **[CUDA Matrix Multiplication Engine](https://github.com/Harkiran11/cuda-matmul-engine)** | Shared-memory tiled and register-blocked FP32 GEMM kernels benchmarked against cuBLAS on RTX 3080, analyzed with Roofline modeling and Nsight Compute. Up to 22.3× over the naive kernel. | `CUDA` `C++` `Nsight Compute` · **[Live Roofline Explorer](https://harkiran11.github.io/cuda-matmul-engine/)** |
| **[OmniDoc](https://github.com/Harkiran11/omnidoc)** | Multimodal document intelligence running Llama 3.2 Vision and Qwen-VL concurrently on AMD MI300X for cited Q&A over charts, tables, and scanned pages (340 pages/min, 18× CPU baseline). | `Python` `ROCm` `vLLM` `Gradio` · **[Live Walkthrough](https://harkiran11.github.io/omnidoc/)** |
| **[SimpleKafka](https://github.com/Harkiran11/Simple_Kafka)** | Partitioned append-only message broker built from scratch: custom length-prefixed TCP protocol, 1 MB segmented logs with sparse indexing, ZooKeeper controller election, and leader-follower replication. | `Java 11` `NIO` `ZooKeeper` · **[Live Protocol Explorer](https://harkiran11.github.io/Simple_Kafka/)** |
| **[PathFinderAI](https://github.com/Harkiran11/PathFinderAI-RAG-chatbot)** | LangGraph + FastAPI career RAG assistant grounded in McMaster documents, salary data, and live job tools (1.0 relevance@3, 5.4 ms mean retrieval latency). | `Python` `FastAPI` `LangGraph` · **[Live Demo](https://harkiran11.github.io/PathFinderAI-RAG-chatbot/)** |
| **[Ride Matching Engine](https://github.com/Harkiran11/ride-match)** | Dispatch simulation with a hash table registry, BFS zone search, Dijkstra + min heap, merge-sort ETA ranking, and a BST trip log — no external libraries. | `Python` `Data Structures` · **[Live Dispatch Demo](https://harkiran11.github.io/ride-match/)** |
| **[load_pilot](https://github.com/Harkiran11/load_pilot)** | Freight dispatch platform with live load-board ingestion, atomic truck scheduling, ML bid pricing, and a full audit trail. 1st place at the McMaster SFI Challenge. | `FastAPI` `React` `PyTorch` `SQLite` |
| **[ML Experiment Tracker](https://github.com/Harkiran11/ml-experiment-tracker)** | High-throughput dashboard for ML training runs with Redis read caching in front of PostgreSQL and write invalidation (sub-100 ms reads under load). | `React` `Flask` `Redis` `PostgreSQL` `Docker` · **[Live Demo](https://ml-experiment-tracker-1.onrender.com)** |

---

### 🛠️ Technologies & Tools

| Area | Technologies |
| :--- | :--- |
| **Languages & Compute** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" /> <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" /> <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" /> <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" /> |
| **AI & Machine Learning** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" /> <img src="https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" /> |
| **Cloud & Architecture** | <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0ZGOTkwMCI+PHBhdGggZD0iTTE5LjUgMTYuNmMtMi4yIDEuNi01LjQgMi41LTguMiAyLjUtMy45IDAtNy40LTEuNC0xMC4xLTMuOC0uMi0uMiAwLS41LjItLjMgMi45IDEuNyA2LjUgMi43IDEwLjIgMi43IDIuNSAwIDUuMy0uNSA3LjgtMS42LjQtLjIuNy4zLjEuNXptLjktMS4xYy0uMy0uNC0xLjktLjItMi42LS4xLS4yIDAtLjItLjIgMC0uMyAxLjMtLjkgMy40LS42IDMuNi0uMy4yLjMtLjEgMi40LTEuMyAzLjQtLjIuMS0uMyAwLS4yLS4yLjMtLjcuOS0yLjMuNi0yLjd6Ii8+PC9zdmc+" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" /> <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" /> |
| **Data & Databases** | <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" /> <img src="https://img.shields.io/badge/Apache_Parquet-0D1F2D?style=for-the-badge&logo=apacheparquet&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" /> <img src="https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white" /> |
| **Frameworks & APIs** | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" /> |

---

### 💼 Experience

- **TD Bank — Software Engineer Intern** (Jan – Apr 2026): Rebuilt Java Spring Boot identity services (30% faster login), led a zero-downtime security migration cutover across two production sites, and verified 25+ dependent services with automated pytest/JUnit suites.
- **City of Toronto — IT Trainee, Infrastructure & Platform Services** (Sep – Dec 2025): Built Node.js health telemetry APIs and dashboards for 500 Linux servers; centralized Splunk logging and alerting (35% faster incident resolution).

---

### 🎓 Education
**McMaster University** — Bachelor of Software Engineering Technology *(Expected April 2027)* · **Centennial College** — Advanced Diploma, Computer Systems Technology *(2024)*

---

<p align="center">
  <sub>Open to ML Systems, Performance Engineering, and Developer Tooling internships &amp; new-grad roles.</sub>
</p>
