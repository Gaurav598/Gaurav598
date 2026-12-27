<picture>
  <source media="(max-width: 600px)" srcset="assets/hero/hero-mobile.svg" />
  <img src="assets/hero/hero-desktop.svg" width="100%" alt="Gaurav Thakur — Engineering ideas into systems that work. Backend engineering, distributed systems, real-time applications, AI tooling, and open source with an animated distributed topology." />
</picture>

<p align="center">
  <a href="https://gaurav598.github.io/PortFolio/"><strong>Portfolio ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Gaurav598"><strong>GitHub</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/gaurav-thakur-193619321/"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://leetcode.com/u/Gaurav598/"><strong>LeetCode</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Gaurav598?tab=repositories">Repositories</a>
</p>

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `01` · Engineering Philosophy & Experience

I am **Gaurav Kumar Thakur**, a B.Tech Computer Science and Engineering undergraduate at **Maharishi Markandeshwar (Deemed to be) University** (Expected May 2028), focused on **backend engineering**, **distributed systems**, **full-stack development**, **real-time applications**, **AI-powered developer tooling**, and **open-source engineering**.

I build systems to understand what happens beneath the abstraction when real workloads arrive: how concurrent edits converge in a shared workspace, how shifting ride state stays synchronized across two mobile clients, how inventory behaves under contention, and how an AI coding agent interacts safely with repositories, tests, and execution sandboxes.

### Experience — Software Engineer Intern · FamilyShell LLP (`May 2026 – Aug 2026`)

- **Latency & Data Model Redesign:** Cut Family Tree load latency from **`4.7 s` to `~1 s` (`~79%`)** by redesigning the module from a single global shared graph into isolated per-tree workspaces with embedded adjacency lists (**FastAPI**, **MongoDB**, **Flutter**).
- **Concurrency & Graph Integrity:** Prevented inconsistent family graphs using **MongoDB transactions** for bilateral relationship sync, **optimistic concurrency control** (versioned documents), and a validation engine for cycles, age gaps, and marriage rules.
- **Caching & Real-Time Surfaces:** Built **three Redis cache layers**, owner/viewer **RBAC**, invitations, real-time sockets, and **Flutter** views in **BLoC**.

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `02` · Open Source Engineering

<picture>
  <source media="(max-width: 600px)" srcset="assets/diagrams/oss-telemetry-mobile.svg" />
  <img src="assets/diagrams/oss-telemetry-desktop.svg" width="100%" alt="Open Source Engineering telemetry: 7 merged upstream PRs, 9 open proposed PRs, and 2 closed bug reports across 7 organizations as of 7 November 2026." />
</picture>

> **7 merged upstream** &nbsp;·&nbsp; **9 open upstream** &nbsp;·&nbsp; **7 organizations** &nbsp;·&nbsp; **2 highlighted bug reports**<br />
> _GitHub PR states checked **7 November 2026**. “Open” means proposed and under review — not merged._

### Merged Upstream (`7`)

| Pull Request | Ecosystem | Technical Summary |
| :--- | :--- | :--- |
| **[kubernetes/kubernetes #143105](https://github.com/kubernetes/kubernetes/pull/143105)** | Kubernetes (`Go`) | Fixed a nil-pointer panic in `NewDialer` and `NewDialerWithTracker` (`client-go/connrotation`) by falling back to `net.Dialer.DialContext`; added tests run under `-race`. |
| **[apache/beam #40496](https://github.com/apache/beam/pull/40496)** | Apache Beam (`Python`, `Dask`) | Bounded side-input memory to the largest partition via opt-in `--dask_lazy_side_inputs`, streaming bags per partition with `worker_client()` to avoid deadlocks; added 9 unit and distributed tests. |
| **[apache/beam #40625](https://github.com/apache/beam/pull/40625)** | Apache Beam (`Python`) | Fixed string annotations and forward references degrading to `Any` in callable type hints by resolving via `typing.get_type_hints`; added tests. |
| **[apache/beam #40631](https://github.com/apache/beam/pull/40631)** | Apache Beam | Stopped the quota-retry filter from masking `HttpError` with `JSONDecodeError` on non-JSON 403 responses. |
| **[kubernetes-sigs/dra-example-driver #259](https://github.com/kubernetes-sigs/dra-example-driver/pull/259)** | Kubernetes SIGs | Recreated missing CDI specs when prepared DRA claims are restored from a checkpoint. |
| **[kubernetes/perf-tests #4182](https://github.com/kubernetes/perf-tests/pull/4182)** | Kubernetes | Fixed ClusterLoader2 pod startup status messages during rolling updates. |
| **[kubernetes/website #57960](https://github.com/kubernetes/website/pull/57960)** | Kubernetes | Corrected kubelet `reservedSystemCPUs` precedence and incompatible cgroup settings documentation. |

### Open Pull Requests — Proposed, Not Merged (`9`)

| Pull Request | Ecosystem | Proposed Change |
| :--- | :--- | :--- |
| **[kubernetes/kubernetes #141568](https://github.com/kubernetes/kubernetes/pull/141568)** | Kubernetes | Proposes durable, rate-limited retries for failed taint-eviction pod deletions. |
| **[kubernetes/perf-tests #4358](https://github.com/kubernetes/perf-tests/pull/4358)** | Kubernetes | Proposes more precise timestamps for ResourceClaim latency measurements. |
| **[kubernetes/perf-tests #4183](https://github.com/kubernetes/perf-tests/pull/4183)** | Kubernetes | Proposes Go runtime memory, GC, and allocation metrics in benchmark results. |
| **[kubernetes/test-infra #38012](https://github.com/kubernetes/test-infra/pull/38012)** | Kubernetes | Proposes routing triage bug reports to the repository selected by the Repo filter. |
| **[google-research/google-research #3447](https://github.com/google-research/google-research/pull/3447)** | Google Research | Proposes avoiding gradient mutation in Shampoo SGD grafting. |
| **[google-research/google-research #3449](https://github.com/google-research/google-research/pull/3449)** | Google Research | Proposes correct Shampoo optimizer state initialization on CPU. |
| **[google/googletest #5123](https://github.com/google/googletest/pull/5123)** | GoogleTest | Proposes aggregate skipped-test counts in GoogleTest XML output. |
| **[google/googletest #5125](https://github.com/google/googletest/pull/5125)** | GoogleTest | Proposes correct JSON output for quoted `RecordProperty` keys. |
| **[redis/redis #15923](https://github.com/redis/redis/pull/15923)** | Redis | Proposes a bounded `redis-cli` cluster-join wait when cluster bus ports are unreachable. |

### Highlighted Bug Reports (`2` · Closed)

- **[supabase/supabase #51827](https://github.com/supabase/supabase/issues/51827)** — *Table Editor numeric filters round high-precision decimal values*: JavaScript `Number` conversion changes PostgreSQL `numeric`/`decimal` filter inputs (`closed`).
- **[supabase/supabase #51836](https://github.com/supabase/supabase/issues/51836)** — *SQL Editor auto-limit turns `LIMIT ALL` and `LIMIT NULL` queries into invalid SQL*: Auto-limit appends duplicate `LIMIT` clauses to otherwise valid PostgreSQL queries (`closed`).

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `03` · Featured Engineering Systems

Four systems built around distinct engineering problems — real-time collaboration, live mobility state, distributed inventory contention, and sandboxed AI code execution.

---

### 01 · CollabCode — AI-Powered Real-Time Collaborative IDE

<a href="https://github.com/Gaurav598/CollabCode">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/codecollab-mobile.svg" />
    <img src="assets/projects/codecollab-desktop.svg" width="100%" alt="CollabCode architecture: dual Monaco editors syncing via Yjs CRDT Node.js WebSocket service with WebRTC audio/video, STOMP chat, room RBAC, Spring Boot API, OAuth2/JWT, Redis rate limiting, and MongoDB." />
  </picture>
</a>

- **Problem solved:** Keeping concurrent multi-file edits, audio/video, chat, room access control, durable recovery, and sandboxed code execution consistent in a shared developer environment.
- **Architecture:** Multi-file collaborative editor syncing **Monaco** and **Yjs CRDT** documents over a **Node.js WebSocket** service, alongside **WebRTC** audio/video, **STOMP** chat, and **room RBAC** on a **Spring Boot** API and **Next.js** frontend with **MongoDB**. Sync is authenticated with **30-second single-use WebSocket tickets** and persisted as versioned **MongoDB Yjs snapshots**. Adds **Spotlight follow mode**, **Code History diff restore**, **AI inline diff preview**, **GitHub import/push**, and a hardened **7-language Docker execution service** with an interactive PTY terminal — secured with **OAuth2** + **JWT** and packaged with **Docker Compose**.
- **Repository:** [github.com/Gaurav598/CollabCode ↗](https://github.com/Gaurav598/CollabCode)

---

### 02 · Flux — Real-Time Ride Booking Platform

<a href="https://github.com/Gaurav598/Flux">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/flux-mobile.svg" />
    <img src="assets/projects/flux-desktop.svg" width="100%" alt="Flux architecture: live geospatial dispatch radar with passenger requests, rider bidding, WebSocket state machine, PostgreSQL, and Redis." />
  </picture>
</a>

- **Problem solved:** Coordinating live passenger ride requests, competing rider bids, map/location flows, and changing ride state across two separate mobile clients.
- **Architecture:** Separate passenger and rider **React Native** apps plus a **React** admin dashboard on a **Spring Boot** backend (**80+ endpoints**) with **PostgreSQL `PESSIMISTIC_WRITE`** row-locked bid acceptance, a booking state machine, post-commit **STOMP** + **FCM** realtime, **85/15 ride-split wallets**, and System/Light/Dark themes.
- **Scope note:** Flux is a **demo/test project**, and its current payment service uses free subscriptions.
- **Repository:** [github.com/Gaurav598/Flux ↗](https://github.com/Gaurav598/Flux)

---

### 03 · FlashFlow — Distributed Flash Sale & Inventory Reservation Engine

<a href="https://github.com/Gaurav598/FlashFlow-Distributed-Engine">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/flashflow-mobile.svg" />
    <img src="assets/projects/flashflow-desktop.svg" width="100%" alt="FlashFlow architecture: four Node.js microservices behind an API Gateway with JWT verification, atomic Redis DECRBY/INCRBY inventory guard, MongoDB, Kubernetes NGINX ingress and HPAs, load-tested with k6." />
  </picture>
</a>

- **Problem solved:** Rejecting over-subscribed requests cleanly when high-concurrency flash-sale bursts contend for limited stock.
- **Architecture:** Dual-mode engine across **Node.js** microservices: a recoverable **sync reservation saga** and an async **Redis Lua + Streams fast path** with batched **MongoDB `bulkWrite`** — **`15,377 RPS`** (600k requests, `p95 24.4 ms`, `0%` errors, zero overselling) on a single workstation. Includes a FIFO **waiting room**, **circuit breakers**, **Jaeger/Prometheus/Grafana**, **Nginx** load balancing, **Kubernetes** HPAs, and **k6** + chaos drills.
- **Repository:** [github.com/Gaurav598/FlashFlow-Distributed-Engine ↗](https://github.com/Gaurav598/FlashFlow-Distributed-Engine)

---

### 04 · NeuraSWE — Autonomous AI Software-Engineering Agent

<a href="https://github.com/Gaurav598/NeuraSWE">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/neuraswe-mobile.svg" />
    <img src="assets/projects/neuraswe-desktop.svg" width="100%" alt="NeuraSWE architecture: framework-free 10-tool ReAct agent with AST RAG search, multi-LLM failover, FastAPI, arq/Redis, Socket.IO, Docker sandbox testing, and PR creation after tests pass." />
  </picture>
</a>

- **Problem solved:** Translating GitHub issues and Jira tickets into queued, observable, sandbox-verified code changes that only open pull requests after tests pass.
- **Architecture:** Framework-free **ReAct** agent (**10 tools, no LangChain**) built on **FastAPI**, **arq/Redis**, **Socket.IO**, **PostgreSQL**, and a **React** streaming dashboard with **Docker** sandbox execution (plus local fallback). Features **RAG code search** (**Python `ast` chunking**, **ChromaDB**) and **LLM failover** across **Gemini, Groq, OpenRouter, and Ollama** with key rotation and `429` cooldown; **`100+ pytest` tests** run in CI.
- **Repository:** [github.com/Gaurav598/NeuraSWE ↗](https://github.com/Gaurav598/NeuraSWE)

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `04` · Engineering Toolkit

<picture>
  <source media="(max-width: 600px)" srcset="assets/diagrams/toolkit-map-mobile.svg" />
  <img src="assets/diagrams/toolkit-map-desktop.svg" width="100%" alt="Engineering Toolkit organized across Languages, Backend and Real-Time, Databases and Caching, Frontend, Mobile, Infrastructure and DevOps, and AI and Developer Tooling." />
</picture>

<details>
  <summary>Text index of technologies by architectural layer</summary>
  <br />

- **Languages:** Java · Python · TypeScript · JavaScript · Go · C++ · SQL
- **Backend & Real-Time:** Spring Boot · FastAPI · Node.js · Express.js · WebSockets · Socket.IO · WebRTC · Yjs · OAuth2
- **Frontend:** React · Next.js
- **Mobile:** React Native · Flutter (BLoC)
- **Databases & Caching:** PostgreSQL · MongoDB · Redis · arq
- **Infrastructure & DevOps:** Docker · Kubernetes · AWS · Nginx · GitHub Actions (CI/CD) · k6
- **AI & Developer Tooling** *(explored in NeuraSWE)*: AST RAG · ChromaDB · Ollama · Docker sandboxing
- **Core CS:** Data Structures & Algorithms · OOP · Microservices · Distributed Systems · System Design

</details>

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `05` · Activity, Practice & Credentials

<a href="https://leetcode.com/u/Gaurav598/">
  <img src="assets/activity/practice-telemetry.svg" width="100%" alt="Competitive programming and DSA practice: LeetCode Knight badge with 1987 contest rating and 700+ problems solved, alongside 450+ Take U Forward problems practiced (sets may overlap)." />
</a>

### Cloud & AI Certifications

- **Oracle Cloud Infrastructure Certified Architect Associate**
- **Oracle OCI AI Foundations Associate** & **Agentic AI Foundations Associate**
- **AWS Academy — Cloud Foundations**

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake.svg" width="100%" alt="Animated contribution graph generated daily for Gaurav598" />
</picture>

<p align="center">
  <sub>Generated daily via GitHub Actions · <a href="https://github.com/Gaurav598?tab=overview">View contribution history directly ↗</a> if the animation is unavailable.</sub>
</p>

<div align="center">
  <a href="https://github.com/Gaurav598">
    <img src="https://github-readme-stats.vercel.app/api?username=Gaurav598&amp;show_icons=true&amp;rank_icon=github&amp;bg_color=0d141d&amp;title_color=5cecc4&amp;icon_color=5cc8ff&amp;text_color=b7c5d0&amp;border_color=1e2e3e&amp;border_radius=12" height="168" alt="GitHub statistics card for Gaurav598 (optional external widget)" />
  </a>
  &nbsp;
  <a href="https://github.com/Gaurav598?tab=repositories">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gaurav598&amp;layout=compact&amp;bg_color=0d141d&amp;title_color=5cecc4&amp;text_color=b7c5d0&amp;border_color=1e2e3e&amp;border_radius=12" height="168" alt="Repository language breakdown for Gaurav598 (optional external widget)" />
  </a>
</div>

<p align="center">
  <sub>Optional third-party telemetry cards — <a href="https://github.com/Gaurav598?tab=repositories">repositories</a> remain the source of truth if the external service is rate-limited or unavailable.</sub>
</p>

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

<img src="assets/hero/footer-banner.svg" width="100%" alt="Gaurav Thakur — Engineering ideas into systems that work." />

<p align="center">
  <a href="https://gaurav598.github.io/PortFolio/"><strong>Portfolio ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/gaurav-thakur-193619321/"><strong>LinkedIn ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Gaurav598"><strong>GitHub ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://leetcode.com/u/Gaurav598/"><strong>LeetCode ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:gr598895@gmail.com"><strong>Email ↗</strong></a>
</p>

<p align="center">
  <sub>For a project-specific question or bug discussion, open an issue in the relevant repository.</sub>
</p>
