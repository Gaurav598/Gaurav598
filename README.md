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

## `01` · Engineering Philosophy

I am **Gaurav Thakur**, a software engineering student focused on **backend engineering**, **distributed systems**, **full-stack development**, **real-time applications**, **AI-powered developer tooling**, and **open-source engineering**.

I build systems to understand what happens beneath the abstraction when real workloads arrive: how concurrent edits converge in a shared workspace, how shifting ride state stays synchronized across two mobile clients, how inventory behaves under contention, and how an AI coding agent interacts safely with repositories, tests, and execution sandboxes.

I completed a **three-month Software Engineering Trainee internship at FamilyShell**. Outside personal builds, contributing to established open-source repositories has shaped how I read unfamiliar codebases, write targeted regression tests, and iterate through upstream maintainer review.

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

| Pull Request | Ecosystem | Summary |
| :--- | :--- | :--- |
| **[apache/beam #40625](https://github.com/apache/beam/pull/40625)** | Apache Beam | Resolving string annotations in callable type hints. |
| **[apache/beam #40496](https://github.com/apache/beam/pull/40496)** | Apache Beam | Added opt-in lazy Dask side inputs with worker-safe partition computation. |
| **[apache/beam #40631](https://github.com/apache/beam/pull/40631)** | Apache Beam | Preserving HTTP errors when quota responses have non-JSON bodies. |
| **[kubernetes/kubernetes #143105](https://github.com/kubernetes/kubernetes/pull/143105)** | Kubernetes | Using the default dialer when connection-rotation receives a nil dial callback. |
| **[kubernetes/perf-tests #4182](https://github.com/kubernetes/perf-tests/pull/4182)** | Kubernetes | Clarified pod startup status messages during rolling updates. |
| **[kubernetes/website #57960](https://github.com/kubernetes/website/pull/57960)** | Kubernetes | Clearer `reservedSystemCPUs` precedence and incompatible kubelet cgroup settings. |
| **[kubernetes-sigs/dra-example-driver #259](https://github.com/kubernetes-sigs/dra-example-driver/pull/259)** | Kubernetes SIGs | Restored CDI specs when prepared DRA claims are recovered from a checkpoint. |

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

Four systems built around distinct engineering problems — concurrency, shared state, real-time coordination, and sandboxed AI execution.

---

### 01 · CodeCollab — Developer Collaboration Platform

<a href="https://github.com/Gaurav598/CodeCollab">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/codecollab-mobile.svg" />
    <img src="assets/projects/codecollab-desktop.svg" width="100%" alt="CodeCollab architecture: dual Monaco editors syncing via Yjs CRDT Node.js engine into Spring Boot API, Redis, and MongoDB." />
  </picture>
</a>

- **Problem solved:** Keeping concurrent multi-file code edits, user presence, chat, and code execution consistent in a shared developer workspace.
- **Architecture:** **Next.js** frontend with **Monaco** and **Yjs** CRDT synchronization, paired with a **Node.js** sync service, **Spring Boot** API, **Redis**, and **MongoDB**.
- **Repository:** [github.com/Gaurav598/CodeCollab ↗](https://github.com/Gaurav598/CodeCollab)

---

### 02 · Flux — Real-Time Ride Booking Platform

<a href="https://github.com/Gaurav598/Flux">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/flux-mobile.svg" />
    <img src="assets/projects/flux-desktop.svg" width="100%" alt="Flux architecture: live geospatial dispatch radar with passenger requests, rider bidding, WebSocket state machine, PostgreSQL, and Redis." />
  </picture>
</a>

- **Problem solved:** Coordinating live passenger ride requests, competing rider bids, map/location flows, and changing ride state across two separate mobile clients.
- **Architecture:** Two **React Native** applications communicating with a **Spring Boot** backend over **WebSockets**, backed by **PostgreSQL** and **Redis**.
- **Scope note:** Flux is a **demo/test project**, and its current payment service uses free subscriptions.
- **Repository:** [github.com/Gaurav598/Flux ↗](https://github.com/Gaurav598/Flux)

---

### 03 · FlashFlow — Flash-Sale & Distributed Inventory Engine

<a href="https://github.com/Gaurav598/FlashFlow-Distributed-Engine">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/flashflow-mobile.svg" />
    <img src="assets/projects/flashflow-desktop.svg" width="100%" alt="FlashFlow architecture: concurrent k6 burst traffic entering an API Gateway, funneling through an atomic Redis stock guard to Orders and MongoDB." />
  </picture>
</a>

- **Problem solved:** Exploring inventory reservation and oversell prevention when many concurrent requests contend for limited stock during flash-sale bursts.
- **Architecture:** An **API gateway** separating authentication, stock, and order services; **Redis** coordinates stock operations, **MongoDB** stores service data, and **Kubernetes** manifests plus a **k6** script support repeatable load experiments.
- **Repository:** [github.com/Gaurav598/FlashFlow-Distributed-Engine ↗](https://github.com/Gaurav598/FlashFlow-Distributed-Engine)

---

### 04 · NeuraSWE — AI Software Engineering Agent

<a href="https://github.com/Gaurav598/NeuraSWE">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/projects/neuraswe-mobile.svg" />
    <img src="assets/projects/neuraswe-desktop.svg" width="100%" alt="NeuraSWE architecture: GitHub and Jira webhooks queued via FastAPI and arq/Redis into a ReAct loop with Docker sandbox testing, PostgreSQL, and React streaming dashboard." />
  </picture>
</a>

- **Problem solved:** Orchestrating an end-to-end prototype workflow that translates GitHub issues or Jira webhooks into queued, observable, sandbox-tested code changes.
- **Architecture:** **FastAPI** service, **arq/Redis** worker queue, and ReAct-style runtime combining repository search, file edits, **Docker** sandbox command execution (with a local fallback), test runs, and optional pull-request creation; a **React** dashboard streams run activity while **PostgreSQL** persists run state (exploring **ChromaDB** and **Ollama**).
- **Repository:** [github.com/Gaurav598/NeuraSWE ↗](https://github.com/Gaurav598/NeuraSWE)

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `04` · Engineering Toolkit

<picture>
  <source media="(max-width: 600px)" srcset="assets/diagrams/toolkit-map-mobile.svg" />
  <img src="assets/diagrams/toolkit-map-desktop.svg" width="100%" alt="Engineering Toolkit organized across Languages, Backend, Databases and Caching, Frontend, Mobile, Infrastructure and DevOps, and AI and Developer Tooling." />
</picture>

<details>
  <summary>Text index of technologies by architectural layer</summary>
  <br />

- **Languages:** Java · TypeScript · JavaScript · Python · SQL
- **Backend:** Spring Boot · Node.js · Express · FastAPI · WebSockets · Yjs
- **Frontend:** React · Next.js
- **Mobile:** React Native
- **Databases & Caching:** PostgreSQL · MongoDB · Redis · arq
- **Infrastructure & DevOps:** Docker · Kubernetes · GitHub Actions · k6
- **AI & Developer Tooling** *(explored in NeuraSWE)*: ChromaDB · Ollama · Docker sandboxing

</details>

<br />

<img src="assets/decorations/section-rule.svg" width="100%" alt="" />

## `05` · Engineering Activity & Practice

<a href="https://leetcode.com/u/Gaurav598/">
  <img src="assets/activity/practice-telemetry.svg" width="100%" alt="Problem-solving practice: September 2026 self-reported progress of 343 LeetCode problems and 404 Take U Forward problems; sets may overlap and are not a unique combined total." />
</a>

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
</p>

<p align="center">
  <sub>For a project-specific question or bug discussion, open an issue in the relevant repository.</sub>
</p>
