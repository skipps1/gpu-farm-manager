# GPU Farm Manager

GPU Farm Manager is a diploma thesis project for running large language model (LLM) inference across a shared fleet of machines with different GPUs and memory capacities. Users submit workloads to a central API, and the platform decides where they can run based on model memory requirements, GPU availability, and per-user limits. Ollama is the initial inference backend.

## What it does

- **GPU inventory and monitoring** — Agents register compute nodes, discover NVIDIA GPUs, and report node health, GPU utilization, and VRAM usage through periodic heartbeats. Simulated GPUs support development without NVIDIA hardware.
- **Model and workload management** — The backend tracks registered models, their estimated VRAM requirements, inference services, and workload status.
- **VRAM-aware scheduling** — The scheduler can reuse an active service for the requested model. When provisioning a new service, it selects the GPU on an online node with the smallest available VRAM that meets the requirement, accounting for existing allocations.
- **Access and usage controls** — The REST API uses JWT authentication and role-based access. The backend checks user quotas before scheduling and stores input and output token usage by workload.

## Architecture

```text
REST client → Spring Boot control plane → PostgreSQL
                      ↑
               GPU node agents ↔ Local Ollama instances
```

- **Control plane** — The [Java 21 and Spring Boot backend](backend/) owns the REST API, scheduling decisions, and persistent state. Flyway manages the PostgreSQL schema.
- **Compute nodes** — Each node runs a [Python agent](agent/) that reports hardware and telemetry to the control plane and communicates with its local Ollama instance.

## Local development

To start the backend, use Java 21 and a PostgreSQL database. Set `FARM_DB_URL` to the JDBC URL and configure `FARM_DB_USERNAME`, `FARM_DB_PASSWORD`, and `FARM_JWT_SECRET`.

```bash
cd backend
./mvnw spring-boot:run
```

See the [agent setup guide](agent/README.md) for Python dependencies, Ollama configuration, and GPU simulation.

## Project status

The project is in active development. The first end-to-end milestone covers workload submission, quota validation, GPU selection, inference with Ollama, and GPU and token usage reporting. Planned extensions include a CLI for submitting and monitoring workloads, additional inference backends such as vLLM, and more scheduling strategies.
