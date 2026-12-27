<img src="assets/hero/hero.svg" width="100%" alt="Gaurav Thakur — Software Engineer" />

<p align="center">
  <a href="https://gaurav598.github.io/PortFolio/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/gaurav-thakur-193619321/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/Gaurav598/">LeetCode</a> &nbsp;·&nbsp;
  <a href="mailto:gr598895@gmail.com">Email</a>
</p>

<br />

<h3 align="center">Selected work</h3>

<table align="center">
  <tr>
    <td><a href="https://github.com/Gaurav598/NeuraSWE"><img src="assets/projects/card-neuraswe.svg" width="100%" alt="NeuraSWE" /></a></td>
    <td><a href="https://github.com/Gaurav598/CollabCode"><img src="assets/projects/card-collabcode.svg" width="100%" alt="CollabCode" /></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/Gaurav598/FlashFlow-Distributed-Engine"><img src="assets/projects/card-flashflow.svg" width="100%" alt="FlashFlow" /></a></td>
    <td><a href="https://github.com/Gaurav598/Flux"><img src="assets/projects/card-flux.svg" width="100%" alt="Flux" /></a></td>
  </tr>
</table>

<br />

<img src="assets/projects/stack.svg" width="100%" alt="Tech stack" />

<br />

<h3 align="center">Open source</h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/diagrams/oss-telemetry-mobile.svg" />
  <img src="assets/diagrams/oss-telemetry-desktop.svg" width="100%" alt="Open Source Engineering telemetry: 7 merged upstream PRs, 9 open proposed PRs, and 2 closed bug reports across 7 organizations as of 7 November 2026." />
</picture>

> **7 merged upstream** &nbsp;·&nbsp; **9 open upstream** &nbsp;·&nbsp; **7 organizations** &nbsp;·&nbsp; **2 highlighted bug reports**<br />
> _GitHub PR states checked **7 November 2026**. “Open” means proposed and under review — not merged._

### Merged upstream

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

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/Gaurav598/Gaurav598/output/github-contribution-grid-snake.svg" width="100%" alt="Contribution graph" />
</picture>