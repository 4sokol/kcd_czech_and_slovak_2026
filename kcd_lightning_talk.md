---
title: What Kubernetes-Native CI Looks Like in Practice
theme:
  name: dark
---

<!-- column_layout: [1, 2, 1] -->

<!-- column: 0 -->

![Red Hat](images/redhat-logo.png)

<!-- column: 1 -->

# What Kubernetes-Native CI Looks Like in Practice
## Lessons from Konflux

**KCD Czech & Slovak 2026 | Prague**
**21 May - 22 May 2026**


[Speaker] Vladimir Sokolenko - 
Senior SRE, Software Production Resilience Engineering

*linkedin.com/in/sokolenko*

<!-- column: 2 -->

![KCD](images/kcd-logo.png)

<!-- reset_layout -->

<!-- end_slide -->

# What is Konflux?

**Open-source** Kubernetes-native secure software factory

- A **trusted build & release system** — not just CI
- Runs on **any Kubernetes**: OpenShift, ROSA, EKS, AKS, vanilla k8s etc
- Built entirely on **CNCF/open-source projects**:

| Layer | Technology |
|-------|-----------|
| Pipelines | **Tekton** |
| Signing | **Sigstore / cosign** |
| Builds | **Buildah** (daemonless, OCI) |
| Scanning | **Clair** (CVEs) |
| Policy | **Conforma** (Enterprise Contract) |
| Provenance | **In-Toto** (SLSA L3) |
| Deployment | **ArgoCD** (GitOps) |
| Deps | **Mintmaker** (Renovate) |

148 repos, Apache 2.0 licensed, 100% open source.

<!-- end_slide -->

# Build Service: Component In, PipelineRun Out

```
 Internet                    k8s Cluster (Konflux)
 ┌─────────────┐             ┌──────────────────────────────┐
 │ GitHub /    │  webhook    │                              │
 │ GitLab /    │────────────►│  Pipeline Service (PaC)      │
 │ Forgejo     │             │       │                      │
 └─────────────┘             │       ▼                      │
                             │  Build Service               │
 ┌─────────────┐             │       │                      │
 │ Konflux UI  │────────────►│       ▼        User NS       │
 │             │  creates    │  ┌──────────┐ ┌────────────┐ │
 └─────────────┘             │  │ Image    │ │Application │ │
                             │  │Controller│ │Component CR│ │
 ┌─────────────┐             │  └────┬─────┘ │Repository  │ │
 │   Quay      │◄────────────│       │       └────────────┘ │
 │ (Registry)  │  push image │       ▼                      │
 │ Robot Acct  │             │  PipelineRun (Pod)           │
 └─────────────┘             └──────────────────────────────┘
```

<!-- end_slide -->

# The Shift: CI as K8s Workloads

Most CI runs **beside** K8s. What if it ran **on** it?

**Traditional CI:**
- Jenkins/GitLab runner on a VM
- Proprietary pipeline DSL
- Opaque artifacts, "trust me, CI built this"
- Vendor-locked config

**K8s-Native CI (Konflux):**
- Every step is a **Pod**
- **Tekton CRDs** — PipelineRun, TaskRun
- **OCI images** — immutable, signed, SLSA provenance
- **GitOps** — Kustomize + ArgoCD

`kubectl get pipelineruns` — just works.

<!-- end_slide -->

# Pattern 1: Event-Driven Pipelines as Code

Pipeline definitions live **in the repo** — `.tekton/` dir:

```yaml
apiVersion: tekton.dev/v1beta1
kind: PipelineRun
metadata:
  annotations:
    pipelinesascode.tekton.dev/on-cel-expression: |
      event == "push"
        && target_branch == "main"
        && "components/build-service/staging/**"
             .pathChanged()
```

- Git webhook → **PipelineRun created automatically**
- CEL expressions filter which paths trigger builds
- No central CI server — the cluster **is** CI
- Supports **GitHub, GitLab, and Forgejo**

<!-- end_slide -->

# Pattern 2: OCI Artifacts as Data Backbone

Traditional CI: shared PVCs — bottleneck + tamper risk.

K8s-native: **Trusted Artifacts**

```
Task A              Registry          Task B
┌────────┐  push   ┌──────┐  pull   ┌────────┐
│ clone  │────────►│ Quay │───────► │buildah │
│prefetch│ (OCI)   │      │ (OCI)   │ build  │
└────────┘         └──────┘         └────────┘
```

- Data packaged as **OCI images** — immutable
- Tasks are independent Pods — no shared FS
- Tasks stored as OCI bundles in `quay.io/konflux-ci/`
- Build pipeline: init → clone → prefetch → build
  → scan (Clair, SAST, ClamAV) → sign → push

<!-- end_slide -->

# Pattern 3: Hermetic Builds + Provenance

Two-phase build for supply chain security:

**Phase 1** — prefetch (network ON):
download RPMs, Go modules, npm packages

**Phase 2** — build (network OFF):
`buildah build` in **network-isolated** container
→ deterministic output + **SBOM** (SPDX/CycloneDX)

**Tekton Chains** automatically:
- Signs each TaskRun with **cosign** (keyless!)
- Generates **SLSA L3** provenance via **In-Toto**
- Enterprise Contract enforces policy:

```yaml
kind: EnterpriseContractPolicy
spec:
  sources:
    - config:
        include: ['@slsa3']
```

<!-- end_slide -->

# Pattern 4: Snapshots + Integration

```
 Build Service              Integration Service
 ┌──────────┐               ┌───────────────────────────┐
 │PipelineRn│               │                           │
 │Component │──► triggers ──►  Create Snapshot          │
 │ A built  │               │  (all component images)   │
 └──────────┘               │       │                   │
                            │       ▼                   │
 ┌──────────┐               │  IntegrationTestScenario  │
 │PipelineRn│               │  (Tekton Bundle)          │
 │Component │──► updates ──►│       │                   │
 │ B built  │               │       ▼                   │
 └──────────┘               │  Enterprise Contract      │
                            │  ✓ SLSA3 policy pass      │
                            │       │                   │
                            └───────┼───────────────────┘
                                    ▼
                            Release Service
                            ┌───────────────────────────┐
                            │  Release PipelineRun      │
                            │  → sign → push to prod    │
                            └───────────────────────────┘
```

- Build completes → **Snapshot** created (all component images)
- Integration tests + **Enterprise Contract** validate it
- On pass → **Release Service** promotes to production

<!-- end_slide -->

# Key Takeaways

1. **Pipelines as Code** — `.tekton/` in repo, no CI server

2. **OCI everywhere** — artifacts, bundles, provenance

3. **Hermetic builds** — network isolation blocks attacks

4. **SBOM + signing** — Clair, cosign, In-Toto, SLSA L3

5. **Snapshots + EC** — policy gates on the whole app

6. **GitOps promotion** — automated release pipelines

> CI doesn't run alongside Kubernetes.
> **CI is Kubernetes.**

<!-- end_slide -->

# Thank You

<!-- column_layout: [2, 1] -->

<!-- column: 0 -->

**Vladimir Sokolenko**

- Konflux: **konflux-ci.dev**
- Architecture: **github.com/konflux-ci/architecture**
- Tekton: **tekton.dev**
- Pipelines as Code: **pipelinesascode.tekton.dev**
- SLSA: **slsa.dev**
- Sigstore/cosign: **sigstore.dev**
- Enterprise Contract: **enterprise-contract.github.io**

Questions?

<!-- column: 1 -->

**Feedback:**

![QR](images/feedback_qr.png)

**Presentation slides:**

![QR](images/qr-scan-presentation.png)

<!-- reset_layout -->
