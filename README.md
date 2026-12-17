<div align="center">

# 🧠 NeuroOS

### HETEROGENEOUS COMPUTING SIMULATOR

**CPU + GPU vs CPU + GPU + NPU**

Exploring the impact of Neural Processing Units on computational performance, workload scheduling, and energy efficiency through deterministic simulation.

<br>

[🌐 Live Website](YOUR_WEBSITE_LINK)

<br>

![Status](https://img.shields.io/badge/Status-Active%20Development-00d4ff?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Computer%20Architecture-8a2be2?style=for-the-badge)
![Type](https://img.shields.io/badge/Project-Simulation-2563eb?style=for-the-badge)

</div>

---

## 🌌 Overview

**Does adding an NPU to a CPU + GPU architecture actually improve performance and energy efficiency?**

NeuroOS investigates this question through a deterministic, simulation-based environment that compares heterogeneous computing architectures under identical workloads, platform profiles, and scheduling policies.

Instead of relying on theoretical TOPS ratings alone, the simulator considers execution time, workload compatibility, data transfer overhead, processor utilization, queueing, and estimated energy consumption.

NeuroOS is an educational research simulator. It does not control physical hardware or generate real-device benchmarks.

## ⚡ Architectures Under Comparison

### System A — Traditional Architecture

CPU + GPU

```text
       ┌──────────────┐
       │     CPU      │
       └──────┬───────┘
              │
       ┌──────▼───────┐
       │     GPU      │
       └──────────────┘
```

### System B — NPU-Enabled Architecture

CPU + GPU + NPU

```text
       ┌──────────────┐
       │     CPU      │
       └──────┬───────┘
              │
       ┌──────▼───────┐
       │     GPU      │
       └──────┬───────┘
              │
       ┌──────▼───────┐
       │     NPU      │
       └──────────────┘
```

Both configurations execute the same workload using the same selected scheduling policy.

## 🎯 Research Objectives

- Compare CPU + GPU and CPU + GPU + NPU configurations.
- Investigate the impact of NPU availability on AI workloads.
- Evaluate workload compatibility and processor selection.
- Measure the impact of offloading and dispatch overhead.
- Estimate system-level energy consumption.
- Identify scenarios where NPU integration improves performance and where its overhead outweighs the benefits.

## 🧩 Scheduling Policies

NeuroOS implements three scheduling strategies:

| Policy | Description |
|---|---|
| Traditional | Uses CPU and GPU only, even when an NPU is available. |
| Rule-Based | Uses workload-category rules to route compatible AI tasks to the NPU. |
| Intelligent | Scores compatible processors using execution time, energy, queue wait, and offloading overhead. |

The traditional policy provides an architecture-neutral baseline.

## 🔬 Simulation Model

### 1. Execution Time

The estimated execution time is calculated using:

`T_total = T_transfer + T_setup + T_compute + T_sync`

Components include:

- Data transfer time
- Dispatch and setup overhead
- Processor computation time
- Completion and synchronization overhead

### 2. Energy Consumption

The system-level energy estimate is:

`E_system = E_idle_baseline + E_incremental_compute + E_transfer`

The model considers:
- Processor idle power
- Active compute power
- Execution duration
- Data transfer energy

System B includes the modeled idle-power contribution of the NPU, even when it is not assigned tasks.

### 3. Performance Improvement

`Improvement (%) = ((System A Time - System B Time) / System A Time) × 100`

Positive values indicate improved modeled performance in System B. Negative values indicate regression.

Energy reduction is calculated using the same approach.

## 📊 Evaluation Metrics

NeuroOS evaluates the following parameters:

| Metric | Purpose |
|---|---|
| Total Makespan | Overall workload completion time |
| Average Latency | Average task execution latency |
| Waiting Time | Time spent waiting in processor queues |
| Turnaround Time | Total time from submission to completion |
| Processor Utilization | CPU/GPU/NPU compute utilization |
| System Energy | Estimated total energy consumption |
| Throughput | Tasks completed per unit of time |
| Offloading Overhead | Total modeled task offloading overhead |

## 🖥️ Technology Stack

- TypeScript
- Vite
- Tailwind CSS
- JavaScript
- HTML5
- CSS3

## 📈 Hardware Modeling & Research

Hardware profiles represent reference scenarios rather than exact replicas of commercial devices.

Selected platform capabilities draw on manufacturer material from Intel, Qualcomm, NVIDIA, and AMD.

However, several parameters are modeled assumptions, including:

- Workload-specific efficiency factors
- Dispatch latency
- Interconnect latency
- Idle and active power
- Processor compute-rate assumptions

**Important:** TOPS values across different vendors, precision formats, and accelerator architectures are not directly comparable.

All simulator results are estimates, not measured hardware benchmarks.

## 🛠️ Installation & Setup

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project:

```bash
cd NeuroOS
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

For production:

```bash
npm run build
npm run preview
```

## 🗺️ Project Roadmap

- [x] Project initialization
- [x] CPU + GPU architecture modeling
- [x] CPU + GPU + NPU architecture modeling
- [x] Multiple scheduling policies
- [x] Execution-time estimation
- [x] Energy estimation
- [x] Performance comparison metrics
- [ ] Extended workload evaluation
- [ ] Model validation and sensitivity analysis
- [ ] Further simulation improvements

## ⚠️ Known Limitations

- No physical CPU, GPU, or NPU hardware is benchmarked.
- No instruction-level or detailed cache hierarchy simulation.
- Memory contention and thermal behaviour are not modeled.
- Queueing uses a simplified single-execution-lane-per-unit model.
- Dynamic power-state transitions are not simulated.
- Hardware profiles combine public platform context with modeled parameters.
- Real vendor runtime compatibility is not guaranteed.

Results should be interpreted within the assumptions and limitations of the simulation model.

## 📚 Research References

The application includes an in-app research registry linking to manufacturer platform documentation and relevant academic context.

Individual sources should be reviewed before being used as evidence in research publications.

## 👨‍💻 Author

**Architt Gupta**

B.Tech — Computer Science & Engineering (AI/ML)

Interests: Artificial Intelligence, Computer Architecture, Heterogeneous Computing, and AI Hardware Acceleration.

---

<div align="center">

### 🧠 NeuroOS

**More Processing Units ≠ Automatically Better Performance.**

*Simulate. Compare. Analyze. Understand.*

</div>
