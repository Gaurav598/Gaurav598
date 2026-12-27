# Hi, I'm Gaurav 👋

Software engineer into **backend systems**, **distributed systems** and **AI tooling**. B.Tech CSE student, open source contributor to Kubernetes and Apache Beam.

[Portfolio](https://gaurav598.github.io/PortFolio/) · [LinkedIn](https://www.linkedin.com/in/gaurav-thakur-193619321/) · [LeetCode](https://leetcode.com/u/Gaurav598/) · [Email](mailto:gr598895@gmail.com)

## Projects

- **[NeuraSWE](https://github.com/Gaurav598/NeuraSWE)** — AI agent that turns GitHub issues into tested pull requests.
- **[CollabCode](https://github.com/Gaurav598/CollabCode)** — real-time collaborative IDE with Yjs, WebRTC and AI diffs.
- **[FlashFlow](https://github.com/Gaurav598/FlashFlow-Distributed-Engine)** — flash-sale engine doing 15k+ RPS with zero overselling.
- **[Flux](https://github.com/Gaurav598/Flux)** — ride-hailing app with row-locked bidding and live tracking.

## Tech

Java · Python · TypeScript · Go · Spring Boot · FastAPI · Node.js · React · Next.js · PostgreSQL · MongoDB · Redis · Docker · Kubernetes · AWS

## Open source

**7 merged · 9 open** across 7 organizations (checked 7 Nov 2026).

### Merged

| Pull Request | Ecosystem | Technical Summary |
| :--- | :--- | :--- |
| **[kubernetes/kubernetes #143105](https://github.com/kubernetes/kubernetes/pull/143105)** | Kubernetes (`Go`) | Fixed a nil-pointer panic in `NewDialer` and `NewDialerWithTracker` (`client-go/connrotation`) by falling back to `net.Dialer.DialContext`; added tests run under `-race`. |
| **[apache/beam #40496](https://github.com/apache/beam/pull/40496)** | Apache Beam (`Python`, `Dask`) | Bounded side-input memory to the largest partition via opt-in `--dask_lazy_side_inputs`, streaming bags per partition with `worker_client()` to avoid deadlocks; added 9 unit and distributed tests. |
| **[apache/beam #40625](https://github.com/apache/beam/pull/40625)** | Apache Beam (`Python`) | Fixed string annotations and forward references degrading to `Any` in callable type hints by resolving via `typing.get_type_hints`; added tests. |
| **[apache/beam #40631](https://github.com/apache/beam/pull/40631)** | Apache Beam | Stopped the quota-retry filter from masking `HttpError` with `JSONDecodeError` on non-JSON 403 responses. |
| **[kubernetes-sigs/dra-example-driver #259](https://github.com/kubernetes-sigs/dra-example-driver/pull/259)** | Kubernetes SIGs | Recreated missing CDI specs when prepared DRA claims are restored from a checkpoint. |
| **[kubernetes/perf-tests #4182](https://github.com/kubernetes/perf-tests/pull/4182)** | Kubernetes | Fixed ClusterLoader2 pod startup status messages during rolling updates. |
| **[kubernetes/website #57960](https://github.com/kubernetes/website/pull/57960)** | Kubernetes | Corrected kubelet `reservedSystemCPUs` precedence and incompatible cgroup settings documentation. |

<details>
<summary><strong>Open pull requests (9) · proposed, not merged</strong></summary>
<br />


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

</details>

<details>
<summary><strong>Highlighted bug reports (2 · closed)</strong></summary>
<br />


- **[supabase/supabase #51827](https://github.com/supabase/supabase/issues/51827)** — *Table Editor numeric filters round high-precision decimal values*: JavaScript `Number` conversion changes PostgreSQL `numeric`/`decimal` filter inputs (`closed`).
- **[supabase/supabase #51836](https://github.com/supabase/supabase/issues/51836)** — *SQL Editor auto-limit turns `LIMIT ALL` and `LIMIT NULL` queries into invalid SQL*: Auto-limit appends duplicate `LIMIT` clauses to otherwise valid PostgreSQL queries (`closed`).

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake-dark.svg" />
  <img alt="contributions" src="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake.svg" />
</picture>
