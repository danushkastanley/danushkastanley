<div align="center">

# Danushka Stanley

### Associate Lead – DevOps building secure, observable cloud-native systems

**AWS · Kubernetes · Terraform · OpenTofu · Platform Engineering · eBPF · Go · Rust**

<p>
  <a href="https://www.danushkastanley.com">
    <img src="https://img.shields.io/badge/Website-danushkastanley.com-0F172A?style=for-the-badge&logo=safari&logoColor=white" alt="Website" />
  </a>
  <a href="https://github.com/danushkastanley">
    <img src="https://img.shields.io/badge/GitHub-danushkastanley-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://github.com/danushkastanley/KubeMemLens">
    <img src="https://img.shields.io/badge/Open%20Source-KubeMemLens-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="KubeMemLens" />
  </a>
  <a href="https://github.com/danushkastanley/tfviz">
    <img src="https://img.shields.io/badge/Open%20Source-tfviz-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="tfviz" />
  </a>
</p>

📍 Sri Lanka  
**MSc Cybersecurity & Forensics — Distinction**  
University of Westminster

</div>

---

## About me

I design and operate multi-region AWS platforms, build IaC-first delivery systems, and create practical open-source tooling for Kubernetes reliability and infrastructure visibility.

Most of my work begins with an operational problem: reduce uncertainty, automate the repetitive parts, preserve useful evidence, and leave behind something safer and easier to operate.

My current focus is:

- 🔎 **Kubernetes diagnostics** — making workload memory behaviour understandable with KubeMemLens, now out of alpha and on stable releases
- 🗺️ **Infrastructure visibility** — turning Terraform and OpenTofu plans and state into private, offline diagrams with tfviz
- 🧠 **MLOps and MLSecOps** — applying platform reliability, supply-chain security and observability practices to model delivery
- ✍️ **Technical writing** — sharing practical lessons from Kubernetes, DevSecOps, eBPF and production engineering

---

## Featured project: [KubeMemLens](https://github.com/danushkastanley/KubeMemLens)

> **See why a Kubernetes Pod's memory is high before it is OOMKilled.**

<a href="https://github.com/danushkastanley/KubeMemLens">
  <img
    src="https://raw.githubusercontent.com/danushkastanley/KubeMemLens/main/docs/images/kubememlens-demo.gif"
    alt="KubeMemLens terminal dashboard: a Pod at 79% of its 96 MiB limit opens to show that 84% of its memory is file cache and 14% is anonymous memory, with read-only next checks"
    width="100%"
  />
</a>

<p>
  <a href="https://github.com/danushkastanley/KubeMemLens/releases">
    <img src="https://img.shields.io/github/v/release/danushkastanley/KubeMemLens?sort=semver&style=flat-square&label=stable%20release" alt="Latest stable release" />
  </a>
  <a href="https://artifacthub.io/packages/helm/kubememlens/kube-memlens">
    <img src="https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/kubememlens&style=flat-square" alt="Listed on Artifact Hub" />
  </a>
  <a href="https://github.com/danushkastanley/KubeMemLens/stargazers">
    <img src="https://img.shields.io/github/stars/danushkastanley/KubeMemLens?style=flat-square&logo=github" alt="GitHub stars" />
  </a>
  <a href="https://github.com/danushkastanley/KubeMemLens/commits/main">
    <img src="https://img.shields.io/github/last-commit/danushkastanley/KubeMemLens?style=flat-square" alt="Last commit" />
  </a>
  <a href="https://github.com/danushkastanley/KubeMemLens/issues">
    <img src="https://img.shields.io/github/issues/danushkastanley/KubeMemLens?style=flat-square" alt="Open issues" />
  </a>
</p>

KubeMemLens is a terminal-first Kubernetes memory inspector built after a real production investigation where the Pod memory number was high, but the application heap did not explain it.

`kubectl top` shows working set, which counts active page cache as well as application memory. KubeMemLens reads cgroup v2 statistics on each node and separates Pod and container memory into **anonymous memory, file cache, tmpfs/shared memory and other**, so a real leak can be told apart from reclaimable cache. It then adds pressure, OOM and workload context. It is read-only: it never changes a workload.

Its current workflow includes:

- An incident-focused TUI with node, namespace, workload, Pod and container navigation
- Memory composition, limits, headroom, trends, pressure and OOM evidence, with each Pod's limit read from its own cgroup and the container closest to its limit named
- Historical investigation, incident capture that aliases names by default, replay and before/after comparison
- Read-only recommendations with rationale and guard conditions
- Structured JSON, YAML and CSV output for automation
- Authenticated access through the Kubernetes aggregation layer
- Signed releases with SBOMs and build provenance
- Published lifecycle and scale-qualification evidence, including a 5,000-container run on a four-node local cluster

Install the plugin from the channel that suits your machine; the in-cluster chart is on Artifact Hub.

| Channel | Install |
|---|---|
| **Krew** | `kubectl krew install memlens` |
| **Homebrew** (macOS, Linux) | `brew install danushkastanley/tap/kubectl-memlens` |
| **Scoop** (Windows) | `scoop bucket add kubememlens https://github.com/danushkastanley/scoop-bucket`, then `scoop install kubememlens/kubectl-memlens` |
| **Helm chart** | [kube-memlens on Artifact Hub](https://artifacthub.io/packages/helm/kubememlens/kube-memlens) |

> [!NOTE]
> KubeMemLens left alpha with v1.0.0 in October 2026 and now ships stable, signed releases. Its support scope is deliberately narrow and stated plainly: Linux nodes with cgroup v2, with AWS EKS managed nodes as the current provider profile. The [support and compatibility contract](https://github.com/danushkastanley/KubeMemLens/blob/main/docs/compatibility.md) is the source of truth.

[**Website**](https://kubememlens.com) ·
[**Repository**](https://github.com/danushkastanley/KubeMemLens) ·
[**Documentation**](https://github.com/danushkastanley/KubeMemLens/tree/main/docs) ·
[**Releases**](https://github.com/danushkastanley/KubeMemLens/releases) ·
[**Report an issue**](https://github.com/danushkastanley/KubeMemLens/issues)

---

## Also building: [tfviz](https://github.com/danushkastanley/tfviz)

> **Turn Terraform and OpenTofu plans and state into calm, interactive infrastructure diagrams.**

tfviz renders a plan or a state file as a single, self-contained HTML report that opens offline or downloads from CI.

- **Local and private** — no account, no hosted service and no telemetry; local-file workflows run entirely offline
- **Sanitised by construction** — the renderer only receives an approved, projected report model, so raw Terraform attributes, secrets and input variables never reach the HTML
- **Honest semantics** — state is a recorded snapshot and a plan is a proposal; relationships show recorded associations, not observed traffic
- Plan reports, state reports from a local file or S3, and a private local explorer

> [!NOTE]
> tfviz is in alpha. It covers a defined set of AWS resource types and is tested against synthetic Terraform and OpenTofu fixtures.

[**Repository**](https://github.com/danushkastanley/tfviz) ·
[**Website**](https://tfviz.com) ·
[**Releases**](https://github.com/danushkastanley/tfviz/releases)

---

## Runtime security research: KyNox

**KyNox** is the open-source continuation of my MSc dissertation research into eBPF-based Runtime Application Self-Protection for Kubernetes. Active development is paused while KubeMemLens is my main project.

It combines a privileged **Rust and libbpf-rs node agent** with a **Go control plane**, using gRPC and mutual TLS to transport security-relevant workload telemetry.

```mermaid
flowchart LR
    Kernel["Linux kernel"] -->|"eBPF events"| Agent["Rust node agent"]
    Agent -->|"gRPC + mTLS"| Controller["Go controller"]
    Controller --> Detection["Detection and classification"]
    Controller --> Alerts["Slack and webhooks"]
```

The research explores:

- Process execution and parent-child activity
- Filesystem access and permission changes
- Network connections and socket operations
- Privilege, capability and `ptrace` activity
- Kubernetes workload-context enrichment
- Event classification, rate limiting and alert aggregation

<p>
  <a href="https://github.com/danushkastanley/kynox-pod-agent">
    <img src="https://img.shields.io/badge/Node%20Agent-Rust%20%2B%20eBPF-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="KyNox node agent" />
  </a>
  <a href="https://github.com/danushkastanley/kynox-pod-controller">
    <img src="https://img.shields.io/badge/Controller-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="KyNox controller" />
  </a>
</p>

> [!NOTE]
> KyNox is a pre-1.0 research prototype for controlled, non-production evaluation. It provides telemetry and detection signals rather than replacing Kubernetes hardening, admission control or incident response.

---

## Selected engineering impact

| Focus | Outcome |
|---|---|
| **Reliability and observability** | Improved MTTA from hours to approximately **1 minute** and MTTR from approximately **4–5 hours to under 1 hour** through a Datadog observability migration |
| **Delivery automation** | Reduced post-deployment validation from approximately **60 minutes to 10 minutes** using Playwright and evidence-backed notifications |
| **Platform engineering** | Built a reusable library of **30+ Terraform modules** for standardised multi-region AWS environments |
| **Kubernetes adoption** | Migrated production workloads from **Elastic Beanstalk to Amazon EKS** using IaC-first change control |
| **Secure software delivery** | Rolled out SonarQube quality gates across **300+ repositories** and introduced automated OWASP ZAP validation |
| **Incident response** | Built actionable monitoring and operational workflows across Datadog, CloudWatch and PagerDuty |

---

## Toolbox

<p align="center">
  <img
    src="https://skillicons.dev/icons?i=aws,kubernetes,docker,terraform,githubactions,jenkins,go,rust,python,bash,linux,prometheus,grafana&perline=13"
    alt="Core engineering technologies"
  />
</p>

<p align="center">
  <code>Amazon EKS</code>
  <code>Helm</code>
  <code>Argo CD</code>
  <code>Buildkite</code>
  <code>Datadog</code>
  <code>CloudWatch</code>
  <code>PagerDuty</code>
  <code>Playwright</code>
  <code>GitHub Actions</code>
</p>

---

## Engineering principles

> **Fewer features, stronger guarantees.** Automate to reduce cognitive load, make failures explainable, and treat security as part of the platform rather than something bolted on afterwards.

---

## Writing and collaboration

I write about **Kubernetes, eBPF, cloud security, platform reliability, DevSecOps and applied AI** at [danushkastanley.com](https://www.danushkastanley.com).

Contributions, test reports and well-scoped issues are welcome on [KubeMemLens](https://github.com/danushkastanley/KubeMemLens) and [tfviz](https://github.com/danushkastanley/tfviz).

<div align="center">

### Build reliable systems. Make failure explainable. Keep security practical.

[Website](https://www.danushkastanley.com) ·
[GitHub](https://github.com/danushkastanley) ·
[KubeMemLens](https://github.com/danushkastanley/KubeMemLens) ·
[tfviz](https://github.com/danushkastanley/tfviz)

</div>
