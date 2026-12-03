<div align="center">

<!-- A README is sandboxed by GitHub (Content-Security-Policy: default-src
     'none'; sandbox) and images are embedded through its camo proxy, so the
     banner carries no JavaScript: the particle motion is precomputed and baked
     into SMIL by scripts/gen-banner.js. -->
<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/banner.svg" width="100%" alt="Esme Abha — devops · sre · eeg research" />

<br/><br/>

[![Gmail](https://img.shields.io/badge/GMAIL-0A0A0F?style=for-the-badge&logo=gmail&logoColor=D4537E&labelColor=0A0A0F)](mailto:esmechowdhuryabha@gmail.com)
&nbsp;
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-0A0A0F?style=for-the-badge&logo=framer&logoColor=CECBF6&labelColor=0A0A0F)](https://esme.framer.ai)
&nbsp;
[![GitHub](https://img.shields.io/badge/GITHUB-0A0A0F?style=for-the-badge&logo=github&logoColor=ffffff&labelColor=0A0A0F)](https://github.com/EsmeAbha)

</div>

<br/>

## Hey there! I'm Abha 👋

**DevOps / SRE engineer and EEG researcher** · Dhaka, Bangladesh · she/her

I'm a DevOps Engineer at **Odin Outsourcing**, previously at **Byteverse Ltd**, and an MSc student in
Computer Science (Intelligent Systems) at **AIUB**. I care about the unglamorous half of software: the
clusters, pipelines and failovers that quietly hold a product up while nobody looks at them, and I
like proving they work by breaking them on purpose.

On the research side I work on EEG decoding for brain–computer interfaces. My first-author paper on
cross-session EEG drift is **provisionally accepted at the *Journal of Neural Engineering***.

Open to **remote SRE / platform roles** and **PhD positions** in BCI and machine learning.

<br/>

```console
$ whoami
abha — devops engineer @ odin outsourcing · msc cs @ aiub

$ cat ~/.philosophy
if a human is doing it twice, it should be a script.
if a system is supposed to survive a failure, a test should cause one.

$ echo $NOW
postgres failover · kubernetes operators · eeg test-time adaptation
```

<br/>

## Featured projects

| Project | What it shows |
|---|---|
| [`kubectl-why`](https://github.com/EsmeAbha/kubectl-why) | `kubectl why pod/x`: plain-English diagnoses for broken pods, deployments, services, PVCs and nodes, each with evidence, the fix and a verify command. 44 rules tested against a real kube-apiserver; CLI, read-only MCP server and Claude Code plugin |
| [`postgres-ha-auto-failover`](https://github.com/EsmeAbha/postgres-ha-auto-failover) | A small Patroni in Go: leader lock in a 3-member etcd cluster, fencing before promotion, failover to the most caught-up replica, and a chaos harness that measures RTO, lost writes and split-brain on real processes |
| [`k8s-preview-environments-operator`](https://github.com/EsmeAbha/k8s-preview-environments-operator) | Kubernetes operator (controller-runtime) that gives every pull request a locked-down, self-deleting environment; integration-tested with envtest under least-privilege RBAC |
| [`container-supply-chain-security`](https://github.com/EsmeAbha/container-supply-chain-security) | Only images built from a reviewed commit can run: SBOM, Trivy gate, keyless cosign signing, SLSA provenance, and Kyverno admission policies with tests that prove they can fail |
| [`azure-aks-terraform-platform`](https://github.com/EsmeAbha/azure-aks-terraform-platform) | AKS platform in Terraform where no static credential exists: every caller is an Entra ID identity with one scoped role; `terraform test` suites and 13 deliberate security breaks that each get caught |
| [`oncall-agent`](https://github.com/EsmeAbha/oncall-agent) | Alert triage with cited evidence from Prometheus and Kubernetes, guarded auto-remediation (kill switch, cooldown, budget, leader election) and a read-only MCP server |
| [`recursive-dns-resolver-rust`](https://github.com/EsmeAbha/recursive-dns-resolver-rust) | Recursive DNS resolver from scratch in Rust: root-to-answer referrals, glue, UDP→TCP fallback, and defences against forged replies |
| [`gke-gitops-dr`](https://github.com/EsmeAbha/gke-gitops-dr) | Two-region Postgres on GKE via Argo CD and Terraform; failover is a reviewed PR, and DR drills measure RPO/RTO on every CI run |
| [`k8s-slo-service`](https://github.com/EsmeAbha/k8s-slo-service) | A service run SRE-style: Helm, burn-rate SLO alerts tested with promtool, OpenTelemetry traces with exemplars, and an Envoy edge drill where 0 of 750 requests failed |

<sub>Also: <a href="https://github.com/EsmeAbha/netprobe">netprobe</a> (DNS → TCP → TLS → TTFB, in Go) · <a href="https://github.com/EsmeAbha/aws-auto-remediation">aws-auto-remediation</a> (self-healing ECS service in Terraform)</sub>

<br/>

## Research

| | |
|---|---|
| [`eegdrift`](https://github.com/EsmeAbha/eegdrift) | Label-free Riemannian test-time adaptation for cross-session EEG, with a rule that predicts when adaptation hurts. Code for the paper below |
| **J. Neural Eng.** (provisionally accepted) | *Adaptive Tangent-Space Features for Cross-Session EEG Movement-Intent Decoding Under Temporally Structured Test Streams* (first author) |
| **Under review** | Inner-speech decoding from EEG across three corpora ([arXiv:2611.02180](https://arxiv.org/abs/2611.02180)); MM-Net, multimodal sleep staging after stroke ([arXiv:2610.36583](https://arxiv.org/abs/2610.36583)) |
| **Published** | Federated learning in healthcare (Springer, *Studies in Computational Intelligence*, 2025, first author) · Equivariant quantum clustering (*Physica Scripta*, 2026) · Visualization for statistical analysis (*Metaversalize*, 2024) |

<sub>ORCID <a href="https://orcid.org/0009-0008-3776-2283">0009-0008-3776-2283</a></sub>

<br/>

<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/divider.svg" width="100%"/>

## How I build things

```mermaid
%%{init: {'theme':'base','themeVariables':{
  'primaryColor':'#12111d','primaryTextColor':'#CECBF6','primaryBorderColor':'#3a3552',
  'lineColor':'#544e78','secondaryColor':'#1a1926','tertiaryColor':'#0f0e18',
  'edgeLabelBackground':'#0b0a12',
  'fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'13px'}}}%%
flowchart LR
    A["a process still<br/>run by hand"]
    B["map the steps,<br/>pin down the contract"]
    C["codify it<br/>terraform · helm · go"]
    D["ship it through ci<br/>sbom · cosign · argo cd"]
    E["guard it<br/>rbac · kyverno · netpol"]
    F[("state<br/>postgres · etcd")]
    G["observe it<br/>prometheus · slos · traces"]
    H["break it on purpose<br/>chaos · game days · dr drills"]
    I["runs unattended"]

    A --> B
    B --> C
    C --> D
    C --> F
    D --> E
    E --> G
    F --> G
    G --> H
    H --> I
    H -. "what production teaches" .-> B

    classDef ends fill:#191320,stroke:#D4537E,stroke-width:1.5px,color:#F2D6E2
    classDef step fill:#12111d,stroke:#7F77DD,stroke-width:1.2px
    classDef store fill:#12111d,stroke:#4d9c8b,stroke-width:1.2px,color:#BFE6DA
    class A,I ends
    class B,C,D,E,G,H step
    class F store
```

<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/divider.svg" width="100%"/>

## Stack

<div align="center">

<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/stack.svg" width="760" alt="languages: Go, Python, Rust, TypeScript, SQL; cloud and Kubernetes: Kubernetes, Helm, Argo CD, Terraform, AWS, GCP, Azure; reliability: Prometheus, Grafana, OpenTelemetry, Envoy, Kyverno, cosign; data and research: PostgreSQL, etcd, scikit-learn, pyRiemann, GitHub Actions"/>

</div>

<sub>
One self-hosted asset from <a href="scripts/gen-stack.js">scripts/gen-stack.js</a> rather than fourteen
badge requests — same reasoning as the chart below, and it keeps the type and palette matched to it.
</sub>

<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/divider.svg" width="100%"/>

## By the numbers

<div align="center">

<img src="https://raw.githubusercontent.com/EsmeAbha/EsmeAbha/main/assets/langs.svg" width="760" alt="public repositories by primary language"/>

</div>

<sub>
Generated straight from the GitHub API by
<a href="scripts/gen-langs.sh">scripts/gen-langs.sh</a> and refreshed weekly by
<a href=".github/workflows/refresh-stats.yml">a workflow</a> — no third-party card service, so it
cannot rate-limit or go down. It counts <em>repositories</em> rather than bytes on purpose:
<code>.ipynb</code> files embed their own outputs, so byte-counting reports ~90% "Jupyter Notebook"
for this account, which describes the file format rather than the work.
</sub>

<br/><br/>

<div align="center">

<sub><code>$ exit</code> &nbsp;·&nbsp; thanks for stopping by</sub>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=EsmeAbha&style=flat-square&color=7F77DD&label=visitors" />

</div>
