# Oracle GoldenGate on Amazon EKS — POC documentation

**Start here.** This repository contains the engineering handover for the GoldenGate on AWS EKS development proof of concept (POC). It explains what was built, how the deployment pipeline works, how GoldenGate state is protected, what the PostgreSQL → SQL Server CDC test demonstrated, and what remains before a production decision.

**Assessment baseline:** 6 November 2026 · **Implementation reference:** [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; deployed revision to confirm · **Status:** engineering draft awaiting formal bank review.

> **Decision at a glance:** The DEV POC demonstrated the six-phase deployment workflow and one synthetic PostgreSQL → SQL Server INSERT/UPDATE/DELETE CDC scenario. It has **not** demonstrated production-grade recovery, representative performance, end-to-end on-call alert delivery or production cutover readiness. See [Chapter 10 — POC Results and Production Readiness](docs/10-poc-results-production-readiness.md).

## Understand the solution

Start with [00 — Solution Overview](docs/00-overview.md) if you are new to Oracle GoldenGate, GitOps or EKS. It introduces the business objective, the existing production reference and the DEV target. Read [01 — Detailed Architecture](docs/01-executive-architecture.md) next to understand the actual account, network, identity, runtime and observability boundaries.

The manager's reference architecture includes a conceptual Oracle→PostgreSQL pod design. The **actual DEV implementation differs intentionally**: four GoldenGate runtimes in two pipelines, a shared platform Fluent Bit DaemonSet, a separate passive monitor and DBA-controlled replication process configuration. The original GoldenGate 19c PROD/DR estate was **not migrated** by this POC.

![Six-phase GoldenGate EKS deployment workflow](docs/assets/diagrams/diagram-f-six-phase-main.svg)

*Figure — The complete application deployment lifecycle. Each phase has an independent validation or ownership boundary.*

## Follow a deployment from Git to a healthy runtime

<details>
<summary>How the six deployment phases fit together</summary>

1. [02 — Phase 1: Deployment Model and Validation](docs/02-phase1-deployment-model.md) — Discover and validate runtime descriptors, determine selected/active/deleted deployments and block unsafe EFS changes.
2. [03 — Phase 2: AWS Infrastructure and Prerequisites](docs/03-phase2-aws-prerequisites.md) — Validate app-specific Terraform contracts, IAM, EFS, protected secrets, DynamoDB and CloudWatch prerequisites.
3. [04 — Phase 3: Argo CD and GitOps](docs/04-phase3-argocd-gitops.md) — Establish the GitOps control plane, approved private Helm OCI access and shared internal ALB ingress.
4. [05 — Phase 4: Platform, Security and Observability](docs/05-phase4-platform-observability.md) — Install shared runtime identity, Fluent Bit container logging, metrics-only OTel and read-only secret checks.
5. [06 — Phase 5: GoldenGate Runtime Deployment](docs/06-phase5-runtime-deployment.md) — Reconcile four per-runtime ApplicationSets/StatefulSets, EFS-backed `/u02`, CSI secrets, persistent identities and enterprise CA trustpoints.
6. [07 — Phase 6: Monitoring and Final Acceptance](docs/07-phase6-monitor-acceptance.md) — Deploy the passive monitor, verify runtime and process safety, and enforce mode-aware final job acceptance.

</details>

**Important:** A successful six-phase deployment establishes infrastructure and operational health gates. **Extract, Replicat, paths, trails and DB aliases are configured by the DBA**; a separate source-to-target database test is required to prove CDC.

![PostgreSQL to SQL Server GoldenGate CDC](docs/assets/diagrams/diagram-c-postgresql-mssql-cdc.svg)

*Figure — The tested CDC data path. Receiver statistics display WebSocket protocol `WS`; TLS termination needs independent verification.*

## Validate the actual data path

[08 — PostgreSQL → SQL Server CDC Validation](docs/08-pg-to-mssql-replication.md) records the tested path from Extract `EPG001` to Replicat `RMS001` through GoldenGate Distribution and Receiver (WebSocket protocol `WS` reported by the Receiver UI; TLS must be verified separately). A synthetic row was inserted, updated and deleted **at the PostgreSQL source only**, with corresponding observations at SQL Server. The source and target matched at each stage. This is **functional evidence for one POC scenario**, not a production RPO/RTO or throughput certification.

## Operate, troubleshoot and assess readiness

[09 — Operations, Troubleshooting and Recovery](docs/09-operations-troubleshooting-recovery.md) is the first-response guide for incidents affecting GitHub Actions, Argo CD, EKS, CSI/EFS, GoldenGate and the monitor. Read the storage-preservation and DBA-approval warnings **before** attempting any remediation.

[10 — POC Results and Production Readiness](docs/10-poc-results-production-readiness.md) compares the manager's original requirements with actual evidence and sets the current **production NO-GO** conclusion and remediation workstreams.

## Architecture diagrams and real evidence

Each chapter embeds its relevant **native SVG architecture diagrams**, stored in [`docs/assets/diagrams/`](docs/assets/diagrams/). These explain how components relate; they are **not** screenshots of production AWS accounts, live GoldenGate UIs or completed recovery drills.

Genuine timestamped POC screenshots have been located and mapped in the [evidence register](docs/EVIDENCE_REGISTER.md). They must be **reviewed, redacted and attached by an authorized project owner** before final Confluence publication; architecture diagrams are not substitutes for this evidence. Do not substitute an architecture illustration or generate a simulated UI image to claim test evidence.

Read [Publication standards and checklist](docs/PUBLICATION_GUIDE.md), [Evidence attachment register](docs/EVIDENCE_REGISTER.md), and the [Final documentation QA report](docs/FINAL_PUBLICATION_QA_2026-11-06.md) before publishing.

## Google Drive image rendering test (temporary)

**Test only — do not use this as the production diagram hosting design.** This section checks whether GitHub Markdown can render a public Google Drive image in your local browser and the VDR environment. It does not change any existing architecture diagrams.

![Google Drive public image embed test](https://drive.google.com/thumbnail?id=19ckOiP_n0-OdENC2VRnNMxsZPPlbRkrn&sz=w1600)

**Fallback:** [Open the original test image in Google Drive](https://drive.google.com/file/d/19ckOiP_n0-OdENC2VRnNMxsZPPlbRkrn/view?usp=sharing).

**How to interpret the test:** If the fallback link opens but the image above is blank, the Drive viewer is accessible but its thumbnail/image response may not be supported by GitHub's image proxy or the VDR network. If both fail only on VDR, have the bank network/security team investigate the blocked hostnames. Do not bypass VDR restrictions.

**Bank data handling:** Do not make GoldenGate infrastructure diagrams, screenshots or confidential documentation publicly accessible through a personal Drive. Use bank-approved Confluence attachments, repository-hosted assets or approved corporate storage for final publication.

---

## Document conventions

- **Canonical** = the single authoritative configuration source for a value. For example, `envs/dev/environment.yaml` defines shared environment identity; each runtime descriptor controls its own deployment-specific settings.
- **Implemented** = code or infrastructure definition exists; not necessarily live-tested.
- **Observed / demonstrated** = backed by a real workflow, runtime or test result.
- **Pending** = evidence, security approval or functional test has not been accepted.
- **Production GO** = requires formal bank approval, not just a green GitHub Actions run.

**Source integrity:** The `Infra-repo/` directory in the implementation source repository contains **reconstructed infrastructure reference files**, including explicit missing-input notes. Treat it as a design clue, **not** as an authenticated full corporate infrastructure source. The GoldenGate application Terraform under `envs/dev/` and the actual corporate infrastructure repository have different owners.

**Security:** Use synthetic data in the POC. Never paste customer data, passwords, private certificate keys, Secret values, unrestricted AWS identifiers, or confidential network maps into unrestricted documentation.

---

**Document owner:** [Bank-approved owner to assign] · **Classification:** [To confirm] · **Final architecture, DBA, InfoSec and operations approval:** Pending.
