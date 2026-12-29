# Advait Mishra

I’m a third-year computer science student at **ABV-IIITM Gwalior** (B.Tech, 2028). I enjoy debugging systems, understanding where performance is lost, and building software that holds up under load.

**Rust · Go · C/C++ · Python** &nbsp; | &nbsp; [LinkedIn](https://www.linkedin.com/in/advait-mishra-43b576219/) · [All repositories](https://github.com/Advait2912?tab=repositories)

[Open source](#open-source) &nbsp; / &nbsp; [Selected projects](#selected-projects) &nbsp; / &nbsp; [More work](#more-work) &nbsp; / &nbsp; [Technical writing](#technical-writing)

---

## Measured results

- **[Apache DataFusion #28442](https://github.com/apache/datafusion/pull/28442) (merged):** Cut a multi-column hash-join query from 655.11 ms to 49.88 ms (13.1× faster) by compacting string buffers used in dynamic filters.
- **[Tomato Live](https://github.com/Advait2912/tomato-live):** Completed all 300 simulated orders in 30.26 seconds on AWS with 100 riders, ranked by proximity and filtered for availability and capacity. Zero duplicate assignments or capacity violations.
- **[Apache DataFusion #28627](https://github.com/apache/datafusion/pull/28627) (open):** Reduced Parquet row-group pruning from 721.7 ms to 56.6 µs in an isolated benchmark with 1,000 row groups and an unchanged query filter. Replaced 500,500 repeated pruning calls with one batched call.

## Open source

### Apache DataFusion · Rust / Arrow / Parquet

| Contribution | What changed |
| :--- | :--- |
| [#28442](https://github.com/apache/datafusion/pull/28442) · **Merged** | Reduced redundant buffer-handle cloning in hash-join dynamic filters. Repro: **655.11 ms → 49.88 ms**. |
| [#28627](https://github.com/apache/datafusion/pull/28627) · **Open** | Batch row-group pruning and skip repeated evaluation when the dynamic predicate is unchanged. Avoid quadratic work in the unchanged-filter case. |
| [#28539](https://github.com/apache/datafusion/pull/28539) · **Merged** | Fixed an async spill-reader hang on disk-write failure; readers are notified and prior flushed batches can drain. |
| [#28541](https://github.com/apache/datafusion/pull/28541) · **Merged** | Fixed timestamp-series endpoint loss on overflow and added checked list offsets. |

### Dapr · Go / distributed systems

- [#10220](https://github.com/dapr/dapr/pull/10220) · **Merged** — made HTTP binding discovery timeout configurable for slow-starting applications, preserving the default.
- [View my upstream contributions](https://github.com/pulls?q=is%3Apr+author%3AAdvait2912+repo%3Adapr%2Fdapr)

### EDMS · Rust / SQLite / async runtime

- [#13](https://github.com/hashedtokens/edms/pull/13) · **Merged** — refactored SQL access, corrected multi-file SQLite merging, and moved blocking process waits off Tokio worker threads.
- [#26](https://github.com/hashedtokens/edms/pull/26) — canonical entity ID allocation, multi-collection SQLite architecture and bulk merge operations.
- [Browse EDMS contributions](https://github.com/hashedtokens/edms/pulls?q=is%3Apr+author%3AAdvait2912)

## Selected projects

| Project | Architecture & focus |
| :--- | :--- |
| **[Tomato Live](https://github.com/Advait2912/tomato-live)** | Real-time order dispatch backend on AWS. FastAPI, PostGIS, Redis GEO, async workers, signed payment webhooks and SSE. [Architecture](https://github.com/Advait2912/tomato-live/blob/main/ARCHITECTURE.md) · [Benchmarks & setup](https://github.com/Advait2912/tomato-live#readme) |
| **[OscilloScope](https://github.com/Advait2912/OscilloScope)** | Wireless handheld oscilloscope using STM32 + ESP32, custom data-transfer protocol and Flutter waveform display. |
| **[Mayhem Command Center](https://github.com/Advait2912/Mayhem-Command-Center)** | Event-driven traffic forecasting and resource recommendation pipeline. FastAPI, XGBoost/CatBoost, graph routing and React/TypeScript. |
| **[CyberSim AI](https://github.com/Advait2912/Cyber)** | Collaborative simulation platform with graph-based environment state, a LangGraph analyst and human-approved actions. [My upstream PRs](https://github.com/aditya0si/Cyber/pulls?q=is%3Apr+author%3AAdvait2912) |

## More work

<details>
<summary><b>Low-level systems & algorithms</b></summary>

- [Os_Dev](https://github.com/Advait2912/Os_Dev) — bootloader and filesystem experiments with QEMU.
- [Algorithms](https://github.com/Advait2912/Algorithms) — C++ algorithm implementations.

</details>

<details>
<summary><b>Applied AI & full-stack projects</b></summary>

- [Vapor Deck](https://github.com/Advait2912/Vapor_Deck) — web-native slide generation with live streaming and vision-based layout review.
- [Raven](https://github.com/Advait2912/Raven) — controlled security learning lab with evidence-grounded AI explanations.

</details>

## Technical writing

- [Codeforces algorithm write-up](https://codeforces.com/blog/entry/154439) — greedy reasoning and an O(n) solution.
- [Codeforces profile](https://codeforces.com/profile/Advait2912)

---

<sub>Interested in database internals, distributed systems, infrastructure, and performance engineering. Open to 2027 internships.</sub>
