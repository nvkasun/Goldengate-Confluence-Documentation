# Oracle GoldenGate on AWS EKS — Architecture, Automation & Implementation

> **Enterprise GoldenGate Modernization | Amazon EKS Proof of Concept | ADCB**
>
> **Document purpose:** Architectural landing page and implementation index for the containerized Oracle GoldenGate POC. This page summarizes *the deployed design*, *how the components work together*, *what was demonstrated*, and *what remains for production readiness*. Detailed build instructions, technical configuration, test cases and runbooks are maintained in the linked child pages.

**Document details**

- **Document ID** — GG-EKS-POC-OVERVIEW-001
- **Version / baseline** — 1.2 — 05 November 2026
- **Status** — Technical content reviewed against the reviewed implementation code; bank architecture/operations/security approval and final Confluence publishing outstanding
- **Environment** — DEV / POC, AWS Europe (Ireland), `eu-west-1`
- **Implementation source** — [GoldenGate implementation repository](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app)
- **Reviewed implementation reference** — corporate `main`; deployed revision to confirm (reviewed source baseline; checked 05 November 2026)
- **Corporate deployment evidence** — GitHub Actions MAIN environment-wide Deploy, run **#92**, successful on 05 November 2026 (per supplied screenshot)
- **Document owner / approver** — **[TO CONFIRM — team, technical owner, architecture/security reviewers]**
- **Information classification** — **[TO CONFIRM — follow ADCB internal classification and Confluence access policies]**
- **Evidence register** — [Evidence attachment register](EVIDENCE_REGISTER.md) — originals and approvals pending
- **POC functional baseline** — PostgreSQL → SQL Server CDC demonstration and four-runtime CA registration, 05 November 2026
- **Deployment governance status** — POC break-glass override default requires review; see §5.1 and §10.1


> **Architecture images:** Six repository-managed SVG diagrams are embedded directly in this Markdown page under `docs/assets/diagrams/`. They are logical diagrams for engineering review, **not signed-off infrastructure/network drawings**. For Confluence, use the appropriate image export or approved PNG attachment; the illustrated PNG concept images prepared separately are not identical to the repository-managed SVG assets. Diagram and topology accuracy must be reviewed before publication.

### Quick navigation

[Executive summary](#1-executive-summary) · [Current state](#2-background-and-scope) · [As-built architecture](#3-as-built-architecture-and-system-boundaries) · [Solution flows](#4-how-the-complete-solution-operates) · [Six phases](#5-automated-six-phase-deployment-lifecycle) · [Runtime inventory](#6-deployed-runtime-inventory) · [CDC proof](#7-demonstrated-replication-functionality-and-results) · [Security](#8-security-and-operational-governance) · [Monitoring](#9-observability-monitoring-and-alerting-design) · [Readiness](#10-poc-acceptance-snapshot-and-production-readiness) · [Child pages](#11-navigation-and-implementation-ownership) · [Evidence register](#12-architecture-diagrams-and-evidence-insertion-register)

**Evidence status terminology used throughout**

- **Validated:** Successful result independently observed in supplied corporate UI or database/GoldenGate screenshots.
- **Implemented:** Present in the reviewed source architecture/configuration, without claiming complete live acceptance.
- **Pending verification:** A mechanism or requirement exists, but specific end-to-end evidence has not yet been recorded.
- **Planned / gap:** Not currently implemented or not demonstrated to an acceptable POC standard.

---

**Reading guide:** [Start here](../README.md) · [Evidence and original screenshots](EVIDENCE_REGISTER.md) · [Publication standard](PUBLICATION_GUIDE.md). Architecture diagrams explain the design; only genuine approved screenshots prove an actual test or deployed state.

**CDC transport evidence clarification (06-Nov-2026):** The genuine receiver screenshot `image(20261105-171713).png` labels **Transfer Protocol: WS** and shows a port-443 endpoint. It supports WebSocket traffic and target trail writes; it does **not by itself establish WSS/TLS end-to-end or certificate validation**. Verify GoldenGate Distribution path security, ALB termination and the receiver endpoint separately before making a TLS compliance claim.

## 1. Executive summary

The Oracle GoldenGate on Amazon Elastic Kubernetes Service (EKS) POC evaluates a modern, cloud-native operating model for GoldenGate without changing the existing production GoldenGate 19c Classic estate. It establishes a repeatable pattern for onboarding GoldenGate runtime deployments through a privately networked EKS platform, approved private container registries, persistent storage, declarative configuration, automated reconciliation, managed secrets, observability and rigorous deployment gates.

The implemented solution combines **Terraform-managed AWS prerequisites**, **GitHub Actions six-phase orchestration**, **Argo CD and private OCI Helm charts**, **Oracle GoldenGate Microservices runtimes**, **EFS-backed application state**, **Secrets Manager / CSI certificate delivery**, and a **custom passive GoldenGate monitor** that discovers real service and replication-process health. A separate platform-level **Fluent Bit DaemonSet** and AWS-native observability components address container logs and platform telemetry.

On **05 November 2026**, the corporate environment-wide MAIN Deploy workflow completed its six phases successfully. Certificate Management screens subsequently showed both ADCB CA trustpoints registered across **four GoldenGate runtime deployments**. The POC also demonstrated **working, end-to-end PostgreSQL → Microsoft SQL Server change data capture (CDC)**: a synthetic record was inserted, updated and deleted at the source; each resulting state was verified at the target, with matching GoldenGate Extract and Replicat statistics.

These findings establish a **successful functional deployment and CDC demonstration**, **not** a blanket production-readiness, performance, failover or disaster-recovery certification. Alert delivery, rollback/recovery rehearsals, performance thresholds and additional pipeline validation remain tracked activities.

### 1.1 Business and engineering outcomes

| Objective | Implemented approach | Evidence / current assessment |
| --- | --- | --- |
| Standardized GoldenGate runtime model | Containerized Microservices deployments, one main GoldenGate container per runtime, runtime-specific Helm/StatefulSet objects | **Validated:** four runtimes accessible; **Implemented:** canonical runtime model |
| Repeatable platform deployments | GitHub Actions MAIN six-phase workflow with explicit approval/Validate-versus-Deploy controls | **Validated:** corporate environment-wide Deploy run #92 succeeded |
| Controlled runtime onboarding | Folder-driven descriptors, environment contract and generated runtime matrix | **Implemented:** dynamic inventory; onboarding beyond present four requires separate acceptance |
| Persistent GoldenGate state | EFS-mounted `/u02` with explicit protective policies; `/u03` ephemeral where configured | **Implemented:** persistence safeguards; **pending:** formal restart/reschedule/restore test |
| Private artifact delivery | Oracle image import/sync and approved Engineering private ECR; charts published as OCI artifacts | **Implemented:** workflow/chart architecture; image provenance and scan evidence to attach |
| Secrets and CA trust | IAM/IRSA, AWS Secrets Manager → Secrets Store CSI, TLS, Phase 5B CA trustpoint registration | **Validated:** both ADCB CA certificates shown on all four runtime UIs |
| Functional data replication | PostgreSQL Extract → local trail → Distribution/Receiver over WebSocket (WS shown in receiver UI) → SQL Server Replicat | **Validated:** INSERT/UPDATE/DELETE propagated and independently confirmed |
| Runtime observability | Passive monitor + DynamoDB state; Fluent Bit and CloudWatch layers | **Validated:** monitor discovers active processes; **pending:** complete alerting/metric-delivery acceptance |
| Operational assurance | Health/ownership gates, read-only discovery, structured acceptance and incident runbooks | **Partly implemented:** formal backup/rollback/failover/load tests pending |

> **POC safety boundary:** Only authorized synthetic test records are in scope. Customer or production data must not be introduced into the DEV replication test.

---

## 2. Background and scope

### 2.1 Existing estate (reference/current state)

The reference architecture supplied for this initiative depicts **Oracle GoldenGate 19c Classic** in the ADCB INJIZAT production environment and ADCB DOZ disaster-recovery environment. It illustrates Oracle-focused replication, active/passive arrangements and ACFS-backed storage and replication components. That diagram explains the modernization motivation; it is **not** the architecture deployed by this EKS POC and **does not** imply that production workloads have already migrated.

### Diagram A — Existing GoldenGate 19c Classic (reference only)

![Current-state GoldenGate 19c Classic architecture](https://drive.google.com/thumbnail?id=1EhHDr2d6HIhGl3buc4aq0xYoOPf-TULH&sz=w1700)



*Figure A — Simplified conceptual redraw based on the manager's existing-state Oracle-to-Oracle PROD/DR reference, **not** an as-built reconstruction or evidence of a production cutover. Confirm precise active/passive component direction and storage topology against the original approved diagram before Confluence publication.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

### 2.2 Why EKS / intended benefits

The POC seeks to reduce host-specific drift, standardize the runtime lifecycle, improve immutable artifact promotion, separate infrastructure delivery from database replication configuration, and establish auditable control points for security, availability and observability. Kubernetes supplies consistent scheduling and pod management, while persistent volumes preserve stateful GoldenGate directories across application reconciliation.

The POC is designed as a **controlled proving ground**. It does not itself authorize production cutover or guarantee active/active, no-data-loss, autoscaling or tested disaster recovery.

### 2.3 Scope and exclusions

**In scope:** DEV EKS workload infrastructure and runtime delivery, GitHub Actions/Argo CD automation, per-runtime OCI image/Helm deployment, private networking and enterprise certificates, stateful storage, approved secret access, PostgreSQL-to-SQL Server test connectivity/CDC, monitor development, container logging, metrics infrastructure and traceable verification.

**Not demonstrated or outside the completed POC:** replacing the current Oracle production/DR topology, enterprise-wide migration, real customer data replication, fully automated GoldenGate process configuration, universal active/active replication, and SLA-grade failure-recovery guarantees.

---

## 3. As-built architecture and system boundaries

### Diagram B — As-built logical AWS EKS architecture

![As-built AWS EKS GoldenGate architecture](https://drive.google.com/thumbnail?id=1purlLACyNhYH6FtWrtlsfST2yIzIpiqe&sz=w1700)



*Figure B — Logical as-built component relationships, not a routing, subnet, security-group or IAM implementation diagram. Engineering ECR and workload EKS occupy separate accounts. Database access is direct/private from the appropriate runtime, **not routed through the management ALB**; the ALB serves management/monitor ingress and GoldenGate secure transport endpoints as configured. The Oracle→PostgreSQL pipeline is a deployed topology but not yet a verified CDC result. Validate exact network-account boundaries before producing a detailed network topology.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

### 3.1 Logical component inventory

| Layer | Key components | Responsibility |
| --- | --- | --- |
| Source / target databases | Amazon RDS PostgreSQL and SQL Server POC endpoints; additional Oracle/PostgreSQL pipeline descriptors | Supply and receive test changes; database permissions/replication prerequisites remain DBA-governed |
| Build and artifact supply | GitHub Actions approved runner, Oracle Container Registry import workflow, Engineering-account ECR | Import, validate, tag and make approved runtime images and Helm OCI charts available |
| AWS foundation | Private EKS, networking, IAM/IRSA roles, EFS, DynamoDB, CloudWatch resources | Hosting, access boundaries, persistence, state and telemetry services |
| Deployment control plane | MAIN GitHub workflow, six phases, Argo CD, ApplicationSets, Helm | Validate desired configuration, apply prerequisites, reconcile permitted runtime resources and verify acceptance |
| GoldenGate runtime plane | StatefulSets per runtime, single GoldenGate main container, TLS ingress/services, CSI mounts | Expose Service Manager, Admin/Distribution/Receiver services and execute operator-configured replication |
| Persistence | EFS-backed `/u02`, Kubernetes PVC/StorageClass, protective retention/ownership rules | Preserve trail files, process metadata, checkpoints and runtime configuration across reconciliation |
| Secret / certificate plane | Secrets Manager, CSI SecretProviderClass, approved enterprise CA chain | Deliver administrator credentials and certificate material without committing secret payloads |
| Log / metrics plane | Fluent Bit DaemonSet, CloudWatch Logs, CloudWatch Observability chart, monitor metrics | Collect selected container output and EKS telemetry; GoldenGate-specific metrics follow separate gates |
| Passive monitor | `gg-monitor` deployment, dynamic inventory, GoldenGate REST polling, DynamoDB state/lease | Present fresh runtime and real process status without changing replication processes |

### 3.2 Private networking and trust boundaries

The DEV environment's canonical configuration resides in `envs/dev/environment.yaml`, including the workload region, EKS identity, namespaces, domain, ALB group and role names. It intentionally stores **references to secrets**, not their contents. Controlled operator access uses the approved private network/VDR route and an **internal HTTPS ALB** to the per-runtime GoldenGate management endpoints. Service Manager's HTTPS routing ultimately reaches the correctly registered GoldenGate application deployment inside the pod.

TLS certificates are delivered from the bank-managed secret and mounted through CSI. The PostgreSQL database client uses a separate, region-appropriate Amazon RDS CA bundle with validated trust material; **do not confuse database trust with GoldenGate management ingress/Service Manager trust**.

### 3.3 GoldenGate runtime layout and state preservation

Each active runtime descriptor creates one GoldenGate Kubernetes StatefulSet with a predictable identity. Standard POC runtime descriptors currently specify one main application replica and runtime-specific Services (Distribution for source, Receiver for target), ingress routing, CSI mounts and an EFS-backed `/u02` persistent claim. The chart controls infrastructure resources; it deliberately does **not** configure Extract/Replicat/processes automatically.

**Critical state rule:** Never remove or replace EFS `/u02`, reset trails, delete PostgreSQL logical slots, or reposition Extract/Replicat checkpoints merely to rerun deployment. Managed-EFS inventory and storage-transition guards exist to prevent unsafe implicit decommissioning.

With retained volumes, GoldenGate's **registered Service Manager deployment name** can differ from the canonical descriptor/runtime ID. In-pod identity hooks resolve the real registration and validate NGINX routing rather than rename the persisted application. This avoids creating a fresh deployment over existing state.

---

### 3.4 EFS managed-mode ownership and decommission boundaries

The current `envs/dev/efs.tf` implements **one managed EFS module instance per applicable runtime**, selected from the canonical managed-EFS inventory. The filesystem and mount targets are Terraform-managed; access points are **CSI-provisioned**, rather than independently declared by that Terraform EFS module. The shared EFS security group is looked up as an existing infrastructure-owned resource.

The filesystem's deterministic creation token and runtime tags support inventory checks across repeated workflow runs. Kubernetes renders the runtime-specific PVC/StorageClass resources and mounts the TLS-protected EFS directory for `/u02`. Standard runtime descriptors use a Retain reclaim policy for PV/PVC storage continuity. **Retain is a safety mechanism, not a substitute for backups, nor proof that a restart/recovery test has passed.**

The managed-EFS decommission list in `envs/dev/efs.tf` is currently empty and has a **precondition requiring it to remain empty**: Git desired state cannot determine whether DBA-configured trails, checkpoints and process metadata can safely be deleted. Disabling a descriptor, pruning an Argo CD application or changing Helm values must not be interpreted as authorization to decommission state. A future decommission would require a separately approved, explicitly validated teardown mechanism.

---

## 4. How the complete solution operates

### 4.1 Artifact supply chain — from vendor image to running pod

1. Authorized image-sync workflow obtains an approved GoldenGate image from the permitted Oracle registry source.
2. Image is imported/tagged into the private Engineering ECR repository; provenance, version/digest and scan evidence are governed separately.
3. GitHub Actions resolves the deployment's configured image reference and validates the required artifacts/cluster prerequisites.
4. Versioned Helm OCI charts are published to the approved private registry path; Argo CD OCI credentials are refreshed by the configured ECR token sync mechanism.
5. Argo CD reconciles the appropriate runtime chart/StatefulSet from the canonical registry; EKS nodes pull the approved image and mount the existing EFS/CSI volumes.
6. GoldenGate management services start; registration/route checks and Phase 5B CA trustpoint verification run before final acceptance.

### Diagram D — Image and Helm OCI artifact delivery lifecycle

![Image and Helm OCI delivery lifecycle](https://drive.google.com/thumbnail?id=1A2A8wZnDtlgQik95HMyZfGwb6ddUW4ZV&sz=w1700)



*Figure D — Reusable image-sync and deployment pathways; the standard MAIN Deploy resolves existing approved images rather than rebuilding Oracle GoldenGate binaries on every run. Distinguish corporate image-scan/provenance evidence from the mere presence of a registry artifact.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

### 4.2 GitOps and runtime configuration ownership

**GitHub Actions** owns orchestration, gated execution, dynamic selection, prerequisites and acceptance. **Argo CD** owns permitted Kubernetes application desired-state reconciliation. **Terraform** owns the defined AWS resources and governance. **GoldenGate administrators / DBAs** own replication credentials, source logging/publication, paths, Extract and Replicat settings, and start/stop decisions for the POC.

A green infrastructure workflow is **not sufficient evidence of CDC operation**. Database mutations and GoldenGate process statistics provide that independent proof.

### 4.3 Verified end-to-end data movement

### Diagram C — Verified PostgreSQL → SQL Server CDC flow

![Verified PostgreSQL to SQL Server CDC](https://drive.google.com/thumbnail?id=1du_nfRSCAtyamWPMxzs-epNShJ5x8bF2&sz=w1700)



*Figure C — Functionally verified synthetic row ID 1001: 1 captured and applied INSERT, 1 UPDATE and 1 DELETE. Source and target SQL evidence agrees with GoldenGate Extract and Replicat statistics. Replication processes/paths were configured manually for the POC, separate from GitOps infrastructure reconciliation.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

```text
PostgreSQL defaultdb.gg_poc.replication_test
    │ logical decoding / publication gg_poc_cdc_pub
    ▼
GoldenGate Extract EPG001 (source runtime)
    │ encrypted local trail: pa  [/u02 / EFS]
    ▼
Distribution Path DP_PG_MSSQL_001
    │ WebSocket through the approved private ingress (receiver reports WS; TLS not independently attested by this screenshot)
    ▼
SQL Server GoldenGate Receiver Path DP_PG_MSSQL_001
    │ remote trail: ra  [/u02 / EFS]
    ▼
GoldenGate Replicat RMS001
    ▼
SQL Server goldengate_poc.gg_poc.replication_test
```

The PostgreSQL logical publication explicitly includes INSERT, UPDATE and DELETE for the test table. The publication `gg_poc_cdc_pub` and the Extract `TRANLOGOPTIONS STREAMINGOPTIONS` setting resolved the observed `OGG-30582` missing-publication error. Neither the existing slot nor the Extract was recreated to fix it.

### 4.4 Security, observability and operations flows

- **Secrets:** Secrets Manager → CSI → mounted runtime credentials/certificates; role-based access, protected workflow execution and no committed passwords or keys.
- **CA trust:** Phase 5B discovers the selected applicable runtime, validates the mounted bank-controlled CA chain, compares existing Service Manager trustpoints and registers only missing matching entries using the `truststore` REST contract. It does not require a GitHub-managed ADCB Root SHA variable.
- **Container logs:** node-level Fluent Bit DaemonSet tails the approved runtime and monitor namespace **stdout/stderr** streams and routes them to dedicated CloudWatch Logs groups; it does **not** currently ship arbitrary GoldenGate `/u02` report/error files.
- **Platform metrics:** CloudWatch Observability deployment enables the EKS/containers metrics capability independently of GoldenGate process metrics.
- **GoldenGate process state:** `gg-monitor` polls approved REST endpoints, uses DynamoDB for leases/state/config, and exposes health plus a read-only fleet web view. GoldenGate-specific CloudWatch metric publishing is subject to global/per-runtime configuration gates; configured definitions should not be described as fully verified publishing without evidence.
- **Alerts:** Terraform/metric groundwork and configuration hooks do not constitute an end-to-end alerting proof. Notification routing and activation remain a tracked acceptance gap.

### Diagram E — Security, logging and passive monitoring boundaries

![Security and passive observability architecture](https://drive.google.com/thumbnail?id=1khNNr8BVVIWNH18msdBYzQxFt5ZmxokC&sz=w1700)



*Figure E — Three distinct telemetry functions: Fluent Bit container log shipping, AWS-native container metrics, and a passive GoldenGate REST collector with DynamoDB state. No runtime Fluent Bit or utility sidecars, no monitoring-controlled Extract/Replicat start/stop, and no claim of live notification delivery.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

---

### 4.5 Architecture decisions and rationale

| Decision | Rationale / design constraint | Consequence |
| --- | --- | --- |
| Single main GoldenGate runtime container per pod | Keep the vendor runtime isolated and lifecycle-compatible with StatefulSet and startup hooks | No utility/Fluent Bit sidecars; shared Fluent Bit runs as DaemonSet |
| Runtime names derived from canonical descriptor folders | Avoid duplicated handwritten identities across workflows, Terraform, charts, Argo CD and monitoring | One naming contract; EFS/Service Manager registered identity must still be resolved safely |
| GitOps manages Kubernetes, not replication configuration | DBA-owned GoldenGate processes/trails are opaque state and should survive application reconciliation | Extract, Replicat, credentials and paths are configured by authorized operators |
| Managed EFS per runtime, fail-closed decommission | Prevent accidental state loss during GitOps changes or pipeline reruns | Explicit inventory and storage safety gates; formal backup/recovery remains separate |
| Private Engineering ECR artifact store | Control image/chart distribution and cross-account workload access | Version, digest, scan, license and provenance evidence must accompany promotion |
| CSI-secret delivery and managed CA registration | Avoid shipping credentials/keys in Git; support consistent trustpoint provisioning | Bank-managed chain source; automated idempotent verification, subject to security review |
| Passive monitoring with DynamoDB leases | Observe health without creating unsafe feedback loops or acting on replication processes | Monitor reports but never repairs, repositions or starts Extract/Replicat |
| Separate Fluent Bit, EKS telemetry and GoldenGate metrics | Respect the different log/metrics sources and their activation contracts | Do not conflate Kubernetes/container health with a healthy CDC pipeline |

**[PLACEHOLDER — Link to the full architecture decision record in `decisions/ARCHITECTURE_DECISIONS.md` once published.]**

---

## 5. Automated six-phase deployment lifecycle

**MAIN:** `.github/workflows/00-main-goldengate-orchestrator.yaml`

The corporate MAIN run supports **Validate** and explicitly authorized **Deploy**, with an optional selected runtime; blank selection means an environment-wide convergence over all enabled descriptors. Deploy is approval-governed, and exceptional Terraform governance overrides must be distinguished from normal policy-compliant runs. The reviewed repository includes separate operational workflows for monitored metrics configuration and ECR image sync.

| Phase | What it does | Important safeguards and outputs | Detailed page |
| --- | --- | --- | --- |
| **1 — Folder-Driven Deployment Model & Validation** | Resolve canonical environment, discover enabled descriptors, compute selection/action, validate IAM model and prerequisites | Fail-closed model/ownership/storage checks; EFS guards; Validate does not mutate GoldenGate | [Phase 1](02-phase1-deployment-model.md) |
| **2 — AWS Application Prerequisites** | Apply/verify environment-owned Terraform prerequisites and cross-service access | Governed AWS role/resource creation; account/environment scopes; distinguish infra repo ownership | [Phase 2](03-phase2-aws-prerequisites.md) |
| **3 — Argo CD** | Validate ownership and install/reconcile Argo CD with approved private chart/images | Ownership-safe bootstrap; ECR OCI chart authentication and token refresh | [Phase 3](04-phase3-argocd-gitops.md) |
| **4 — Platform, Observability & Shared Secrets** | Reconcile service accounts, supporting charts, namespace policies, secrets and telemetry layers | CSI/IRSA, Fluent Bit, CloudWatch Observability, shared prerequisites; no runtime sidecars | [Phase 4](05-phase4-platform-observability.md) |
| **5 — GoldenGate Runtimes** | Render/publish runtime charts, reconcile enabled StatefulSets and verify readiness; automated CA registration | Dynamic runtime matrix; EFS state retention; registered-name resolution; trustpoint idempotence | [Phase 5](06-phase5-runtime-deployment.md) |
| **6 — GoldenGate Monitor & Final Acceptance** | Reconcile passive monitor, validate inventory/freshness/critical services and final deployment contract | No exact desired replication-process enforcement; no automated CDC configuration; bounded health acceptance | [Phase 6](07-phase6-monitor-acceptance.md) |

**[SCREENSHOT PLACEHOLDER — Successful corporate MAIN workflow #92]**  
*Show overall green phases, 05-Nov-2026 timestamp and sanitized run context. Clearly note that the run title included governance-override=true, subject to its audited authorization, and that one annotation warning was present.*

### 5.1 Deployment actions, explicit selection and governance controls

The reviewed `00-main-goldengate-orchestrator.yaml` is triggered through **manual `workflow_dispatch`**. The action options are `validate`, `deploy`, and the exceptional `efs-access-point-cleanup` operation. The default lifecycle action is **`validate`**, and a blank `deployment_id` selects enabled runtimes environment-wide; a populated ID selects one runtime for the applicable execution path. Concurrency is serialized per branch with `cancel-in-progress: false`. The environment identity is resolved from the canonical non-secret environment contract, not hardcoded independently in every job.

**Important reviewed-code finding — governance override default:** In the checked personal-mirror revision, the `terraform_governance_override` input description says **“Leave false for normal execution,” yet its YAML `default` is `true`**. The justification field also has a pre-filled POC rationale. Therefore the documentation must **not** characterize an omitted input as a normal non-override deployment. The successful corporate run #92 visibly included `governance-override=true`; the run screenshot does not establish who approved that exception or whether every corporate workflow control was satisfied. **Security/governance review action:** confirm the corporate workflow and approvals, change the default to `false` through the normal engineering change process when authorized, and require explicit written reasons for exceptional overrides. This document does not itself change the implementation.

The separate `efs-access-point-cleanup` action is an explicit DEV storage maintenance route; it is **not** a general teardown or GoldenGate failover mechanism. It requires named, authorized target identities and does not authorize implicit deletion of an EFS filesystem. Likewise, the normal Deploy process must not modify the manually configured GoldenGate replication process state.

### Diagram F — Six-phase MAIN lifecycle and operational separation

![Six-phase MAIN deployment lifecycle](https://drive.google.com/thumbnail?id=1aHfkwUeiUtbVQPfT6AqsaVAkW3e6uNMY&sz=w1700)



*Figure F — Conceptual sequential high-level orchestration; the real GitHub Actions workflow contains conditionally skipped jobs, reusable workflows and dependency gates. It must not be read as a substitute for the exact workflow DAG. Validate performs only the validations specifically permitted by workflow mode and does not register CAs or reconcile runtimes. A governance override is exceptional and requires authorized justification.*

*[Optional — replace with approved, finalized Confluence architecture image after technical review.]*

---

## 6. Deployed runtime inventory

| Pipeline | Runtime | Engine | Role | POC state |
| --- | --- | --- | --- | --- |
| `repltest-pg-to-mssql-001` | `gg-postgresql-repltest-001` | PostgreSQL | Source | **Deployed; CDC Extract validated** |
| `repltest-pg-to-mssql-001` | `gg-mssql-repltest-001` | Microsoft SQL Server | Target | **Deployed; CDC Replicat validated** |
| `repltest-ora-to-pg-002` | `gg-oracle-repltest-002` | Oracle | Source | **Deployed; replication test not yet established** |
| `repltest-ora-to-pg-002` | `gg-postgresql-repltest-002` | PostgreSQL | Target | **Deployed; replication test not yet established** |

The runtime inventory is **generated from the canonical `envs/dev/pipelines/` descriptors**, not a hardcoded runtime list inside the workflow. This table records the four known DEV POC deployments at the 05-Nov-2026 baseline; later deployments must be discovered and documented from the current registry.

**[SCREENSHOT PLACEHOLDER — Four GoldenGate runtime deployment health / Argo CD view]**  
*Capture sanitized application inventory and Ready/Healthy status, with code/evidence revision noted.*

---

## 7. Demonstrated replication functionality and results

### 7.1 Controlled PostgreSQL → SQL Server validation

The POC tested one **synthetic** record (`id=1001`) on `gg_poc.replication_test`. The source and target originally showed no row for that ID. Operators initiated source-only DML and verified the resulting target state through independent SQL queries in DBeaver.

| Test | PostgreSQL source action | SQL Server observation | Outcome |
| --- | --- | --- | --- |
| **CDC-INSERT** | Insert `id=1001`, `amount=1500.00`, `status=NEW` | Matching source values appeared without target INSERT | **Validated** |
| **CDC-UPDATE** | Update `amount=2750.50`, `status=COMPLETED` | Matching updated values appeared without target UPDATE | **Validated** |
| **CDC-DELETE** | Delete row `id=1001` | Both source and target returned zero rows for the ID | **Validated** |

The data-plane results were corroborated by **GoldenGate-native process statistics**, not solely by database screenshots:

| Component | Observed behavior | Supporting evidence |
| --- | --- | --- |
| PostgreSQL Extract `EPG001` | RUNNING; 1 INSERT, 1 UPDATE, 1 DELETE; 0 discards | GoldenGate Extract statistics screen |
| Distribution Path `DP_PG_MSSQL_001` | RUNNING; 3 table-level DML LCRs sent; 6 total LCRs sent; no filtered LCRs | Distribution statistics; **6 LCRs ≠ six user transactions** |
| SQL Server Receiver Path | RUNNING; WebSocket transport, nonzero bytes/messages and remote-trail file writes | Receiver Network Statistics |
| SQL Server Replicat `RMS001` | RUNNING; 1 INSERT, 1 UPDATE, 1 DELETE; zero discards/conflicts/ignores | Replicat statistics |
| Custom monitor | Source Extract + Distribution and target Replicat shown RUNNING; deployments UP/Fresh | Monitor fleet screenshot |

**[EVIDENCE PLACEHOLDER — CDC screenshot gallery]**  
*Link to approved images 20–28 (names below), presented with an expected/actual caption; retain original screenshots and sanitize only approved copies.*

- `20-goldengate-replication-running.png` — entire process/path status baseline.
- `21-cdc-insert-proof.png`, `22-cdc-update-proof.png`, `23-cdc-delete-proof.png` — source and target data evidence.
- `24-goldengate-extract-cdc-statistics.png`, `25-goldengate-distribution-statistics.png`, `26-goldengate-receiver-statistics.png`, `27-goldengate-replicat-cdc-statistics.png` — GoldenGate process and transport statistics.
- `28-goldengate-monitor-cdc.png` — passive monitor status and freshness.

A complete sequence, SQL scripts, publication/slot prerequisites, parameter files, checkpoints, timestamps and troubleshooting are maintained in [PostgreSQL → SQL Server replication test](08-pg-to-mssql-replication.md).

### 7.2 Other pipeline

The `repltest-ora-to-pg-002` runtimes are present in the deployment model and were included in the four-runtime CA registration evidence. **No completed Oracle → PostgreSQL end-to-end CDC test is asserted in this document.**

---

## 8. Security and operational governance

| Control area | As-built principle / current verification |
| --- | --- |
| Access to workloads | EKS in private network; internal ALB HTTPS; approved VDR/operator reachability; no unauthenticated public GoldenGate exposure intended |
| Cloud identity | Environment-scoped IAM role definitions, workload service accounts/IRSA, cross-account ECR pull controls |
| Privileged delivery | MAIN workflow approval separation, environment selection, action-aware gates and audited exception inputs |
| Secrets | AWS Secrets Manager values exposed only through approved CSI/Kubernetes credential paths; no secret values in Git |
| Certificates | ADCB managed chain mounted from CSI; automated `truststore` registration to Service Manager; strict TLS and mismatch checks |
| Stateful data | EFS `/u02`, PVC retention, explicit inventory and decommission guards; no delete/reinitialize on normal deploy |
| Image and chart trust | Private ECR, versioned image/OCI references; attach image scan, licensing and artifact provenance evidence separately |
| Monitoring privacy | Read-only/passive collector; no auto-start/stop or auto-creation of Extract and Replicat by monitor |
| Change management | Per-runtime or environment-wide Deploy only with required authorization; document exact corporate commit/run/approval references |

**Security review note:** Because this is a bank environment, validate documentation screenshots, internal topology and resource references against approved Confluence classification before publication. The repo is private, but private GitHub is not necessarily the authorized final repository for every operational secret/topology detail.

---

### 8.1 Certificate and TLS assurance boundaries

There are three distinct trust relationships, each with its own acceptance evidence:

| Boundary | Current implementation / observation | Remaining verification |
| --- | --- | --- |
| Operator HTTPS / ingress | Internal ALB, ACM-backed private HTTPS ingress, bank-provided certificate material for runtime access | Confirm approved DNS, ingress hostnames, live certificate chain, policy and TLS settings |
| GoldenGate-to-GoldenGate administration / transport | Phase 5B registered `ADCB_ROOTCA` and `ADCB_SUBCA01` in four Service Manager truststores; the validated CDC path used WebSocket | Record effective endpoint validation and certificate rotation rehearsal |
| GoldenGate-to-RDS PostgreSQL | Pinned region-specific RDS CA bundle mounted read-only by the chart; `sslmode=verify-full` is documented as the supported strict operator alias setting in the implementation README | Verify **each actual POC production-like credential alias** is configured for hostname and certificate validation; a mounted bundle alone does not prove the existing source alias uses strict verification |

The initial functional POC PostgreSQL credential configuration was known to allow encrypted connectivity without strict server-certificate validation. Avoid upgrading that original test into a claim of fully enforced DB-level `verify-full` unless the alias settings and successful strict connection test are independently captured. Database-TLS hardening is separate from GoldenGate CA trustpoint registration.

### 8.2 Access, configuration and audit responsibilities

| Responsibility | Accountable function (named owner pending) | Evidence / deliverable |
| --- | --- | --- |
| AWS network, EKS, IAM, KMS, EFS and Terraform | Cloud platform / infrastructure | Approved infrastructure change, plan/apply logs, tagging, network checks and storage identity |
| CI/CD, image supply and GitOps reconciliation | DevSecOps / engineering | Approved workflow inputs, image digest and scan provenance, chart revision, Argo CD application health |
| Database privileges, publications/slots and GoldenGate processes | DBA / database engineering | Database grants/config, Extract/Replicat parameters, checkpoint/trail observations, source/target SQL proof |
| PKI, security controls and exception approval | Information security / enterprise PKI | Root/subordinate CA chain validation, TLS compliance, override authorization, review decisions |
| Monitor, alerts, incident response and ongoing runbooks | Platform observability / operations | Log/metric dashboards, enabled alarm routes, on-call ownership, tested escalation and runbooks |
| POC evaluation and production acceptance | Project technical owner / architecture board | Requirements-to-evidence matrix, risk register, production go/no-go approvals |

**[TO CONFIRM — actual accountable people, change-management identifiers, classification, retention policy and review dates. This table is a role map, not an approved RACI assignment.]**

---

## 9. Observability, monitoring and alerting design

The implemented architecture intentionally separates three telemetry roles:

**A. Fluent Bit → CloudWatch Logs.** A shared DaemonSet tails standard Kubernetes container stdout/stderr logs for selected namespaces. It routes runtime and monitor streams to separate Terraform-defined CloudWatch log groups using namespace-specific inputs and filesystem-backed buffering. It does **not** automatically harvest GoldenGate files located within the persistent `/u02` filesystem.

**B. CloudWatch Observability.** Upstream CloudWatch Observability Helm integration targets EKS cluster/node/pod/container telemetry. It is distinct from the custom GoldenGate process health collector and may require source-specific query validation before a metric is represented as a working dashboard KPI.

**C. `gg-monitor` + DynamoDB + GoldenGate REST.** The dedicated monitoring application reads the canonical runtime inventory, polls management and process endpoints, manages DynamoDB lease/state/config records and exposes a read-only fleet dashboard. Per-deployment CloudWatch metric publication uses explicit configuration gating. Configured metric charts and alarms are not proof of activated, routed notifications.

**[SCREENSHOT PLACEHOLDER — Monitoring portal with running CDC processes]**  
*Use screenshot 28 showing the source Extract/Distribution, target Replicat, UP/Fresh and critical-services state.*

**Known monitor limitations at current baseline:**

- Receiver Path is probed for critical service reachability but is **not independently discovered/displayed** as a process row from `/services/v2/targets`.
- The monitoring UI displayed **0 seconds / 30-second threshold (alert)** for running processes; interpretation/classification requires testing before presenting lag as a proven green SLO.
- Formal CloudWatch metric-delivery, log-ingestion and full notification routing evidence must be attached where available, not inferred from code.
- End-to-end alerting remains unvalidated and partly disabled/gated in the configuration.

---

### 9.1 Monitor data freshness, metric gates and log retention

The current DEV monitor values specify `refreshSeconds: 30` and `staleAfterSeconds: 120`; these affect the interpretation of a “Fresh” runtime rather than serving as measured end-to-end replication latency. The collector discovers Extracts from `/services/v2/extracts`, Replicats from `/services/v2/replicats`, and Distribution Paths from `/services/v2/sources`; `/services/v2/targets` is used for Receiver **service reachability** but Receiver Paths are not yet shown as independent process inventory. DynamoDB lease leadership prevents multiple monitors from blindly writing conflicting state.

The custom GoldenGate CloudWatch metric publisher requires **both** a global publication enable switch and per-deployment DynamoDB `CONFIG.metricsEnabled=true`. Seeded values are disabled. Terraform dashboard widgets exist for deployment down, lag breached, Abend/failure, heartbeat age and critical services, but **missing datapoints must not be interpreted as healthy (zero)**, and dashboard configuration is not proof that all metrics were published.

Current `envs/dev/cloudwatch_logs.tf` creates separate runtime/monitor log groups with **30-day default retention** and **no customer-managed KMS key configured on those log groups**. The log routing remains limited to the selected container stdout/stderr streams. CloudWatch Observability EKS/container metrics should be validated using actual queries; the Terraform dashboard intentionally defers CPU/memory/restart PromQL widgets pending query-contract validation. These deployment facts and unverified controls must be reviewed against applicable bank logging/KMS/retention requirements.

---

## 10. POC acceptance snapshot and production readiness

| Acceptance domain | Status | What would close the gap |
| --- | --- | --- |
| Six-phase DEV deployment convergence | **Validated** | Retain approved corporate run #92 and input/approval evidence |
| Multi-runtime GoldenGate management and TLS CA registration | **Validated** | Attach all four trustpoint screenshots and relevant Phase 5B log evidence |
| PostgreSQL → SQL Server INSERT/UPDATE/DELETE | **Validated** | Attach database before/after and GoldenGate 1/1/1 count evidence |
| Dynamic runtime onboarding architecture | **Implemented** | Validate future fifth-runtime lifecycle and governance |
| EFS persistence rules | **Implemented** | Controlled restart/reschedule test with data/checkpoint continuity |
| Container log collection | **Implemented** | Evidence of expected runtime/monitor entries in CloudWatch Logs |
| GoldenGate monitoring and process discovery | **Validated (partial)** | Add receiver discovery and resolve zero-lag/alert semantics |
| CloudWatch metrics/dashboards | **Implemented / pending full evidence** | Confirm publishing gates, metrics/query fidelity and actual delivery |
| Alert notifications, email/SNS and escalation | **Not demonstrated** | Implement/activate and capture delivery/failure tests under approvals |
| Terraform break-glass governance default | **Review priority** | reviewed source baseline defaults override to `true`; reconcile corporate workflow and require non-override normal default |
| Strict PostgreSQL DB certificate validation | **Pending alias evidence** | Verify actual GoldenGate credential aliases use hostname-verifying `sslmode=verify-full` with the approved RDS CA bundle |
| CloudWatch log encryption/retention compliance | **Review priority** | Confirm 30-day retention and absence of CMK on log groups satisfy bank requirements |
| Backup / restore / rollback and disaster recovery | **Pending** | Approved stateful recovery rehearsal with recovery point/time measures |
| Performance/latency/throughput and resource sizing | **Pending** | Execute agreed synthetic workload profiles, record workload/lag/resource metrics |
| Oracle → PostgreSQL replication | **Not yet validated** | Separate approved end-to-end functional test and evidence |
| Formal production migration/cutover | **Out of POC scope** | Separate production architecture, controls, compliance and go/no-go review |

### 10.1 Tracked priorities

1. **Governance default (review priority):** the personal-mirror MAIN workflow describes a break-glass override but currently defaults it to `true`; confirm corporate parity and approval, and correct default/justification under change control.
2. **Monitoring correctness:** troubleshoot zero-lag alert rendering and implement Receiver Path discovery without altering replication processes.
3. **Operational observability:** validate specific CloudWatch log and metric delivery paths; finish approved alerting routes and runbooks.
4. **Stateful resilience:** design safe, auditable pod restart, reschedule, EFS and checkpoint persistence/backup/restore tests; do not destroy/recreate persistent state to simulate failure.
5. **Scale and recovery benchmarks:** measure CDC latency, lag, resource limits, recovery times and throughput under controlled synthetic load.
6. **Additional replication flows:** complete Oracle→PostgreSQL and future engine-pair acceptance individually.
7. **Production readiness:** architecture/security/DBA/operations reviews, licensing/image provenance, monitoring ownership, RPO/RTO and explicit go/no-go.

**[PLACEHOLDER — open-items / risk ledger]**  
*Link to `tracking/OPEN_ITEMS.md` and `tracking/REQUIREMENTS_TRACEABILITY.md` when created. Every item should record status, accountable team, dependency, expected evidence and last review date.*

---

## 11. Navigation and implementation ownership

This is the **parent page**. Technical page owners should maintain the following child content as the solution evolves:

| Page | Contents | Source document |
| --- | --- | --- |
| **01 — Executive Overview & Architecture** | Existing 19c state, POC boundaries, detailed as-built diagrams and architecture decisions | [01-executive-architecture.md](01-executive-architecture.md) |
| **02 — Phase 1: Deployment Model & Validation** | Canonical environment, dynamic folders, workflow inputs and storage/approval guards | [02-phase1-deployment-model.md](02-phase1-deployment-model.md) |
| **03 — Phase 2: AWS Infrastructure & Prerequisites** | EKS, Terraform, IAM/IRSA, networking, ECR, EFS, DynamoDB and secrets | [03-phase2-aws-prerequisites.md](03-phase2-aws-prerequisites.md) |
| **04 — Phase 3: Argo CD & GitOps** | Installation, OCI charts, token refresh, ApplicationSet ownership and reconciliation | [04-phase3-argocd-gitops.md](04-phase3-argocd-gitops.md) |
| **05 — Phase 4: Platform, Security & Observability** | CSI, TLS, service accounts, Fluent Bit, CloudWatch observability layers | [05-phase4-platform-observability.md](05-phase4-platform-observability.md) |
| **06 — Phase 5: GoldenGate Runtime Deployment** | Images, StatefulSets, EFS, identity routing, cert registration, acceptance | [06-phase5-runtime-deployment.md](06-phase5-runtime-deployment.md) |
| **07 — Phase 6: Monitoring & Final Acceptance** | Monitor architecture, DynamoDB, REST discovery, health and metric gates | [07-phase6-monitor-acceptance.md](07-phase6-monitor-acceptance.md) |
| **08 — PostgreSQL → SQL Server CDC Validation** | Exact configuration, publication fix, DML procedure, evidence and metrics | [08-pg-to-mssql-replication.md](08-pg-to-mssql-replication.md) |
| **09 — Operations, Troubleshooting & Recovery** | Support runbooks, fault handling, EFS/slot/checkpoint safety, recovery and rollback | [09-operations-troubleshooting-recovery.md](09-operations-troubleshooting-recovery.md) |
| **10 — POC Results & Production Readiness** | Manager requirement traceability, tests, risk register, remediation and go/no-go | [10-poc-results-production-readiness.md](10-poc-results-production-readiness.md) |

**[PLACEHOLDER — Confluence child-page links]**  
*Replace relative Markdown links with final internal Confluence page links after pages are published. Do not insert invented Confluence page IDs.*

### Code reference index (technical starting points)

**Components explained**

- **Canonical environment and runtime descriptors** — `envs/dev/environment.yaml`; `envs/dev/pipelines/**/values.yaml`
- **MAIN orchestration and phase workflows** — `.github/workflows/00-main-goldengate-orchestrator.yaml`, `30-*`, `40-*`, `50-*`, `60-*`
- **AWS Terraform resources** — `envs/dev/*.tf` (app Terraform); `Infra-repo/envs/dev/` contains reconstructed Cloud Factory reference material only
- **Argo CD Helm and token sync** — `helm/argocd/`; `envs/dev/argocd/values.yaml`
- **GoldenGate Helm and identity hook** — `helm/goldengate/`; `helm/goldengate/files/goldengate-identity/`
- **Phase 5 runtime/CA registrar** — `automation/phases/phase5/phase5_runtime.py`; `automation/phases/phase5/ca_trust.py`
- **Shared platform and Fluent Bit** — `helm/goldengate-platform/`
- **Monitor, Helm and state** — `monitoring/monitor/`; `helm/goldengate-monitor/`; `envs/dev/dynamodb.tf`
- **CloudWatch assets and operations** — `envs/dev/cloudwatch*.tf`; `.github/workflows/80-ops-monitor-metrics-config.yaml`
- **Image import/sync operation** — `.github/workflows/91-ops-ecr-image-sync.yaml`


---

## 12. Architecture diagrams and evidence insertion register

| Placeholder | Artifact required | Primary section | Verification before publication |
| --- | --- | --- | --- |
| A | Current GoldenGate 19c Classic PROD/DR reference | §2 | Reference-only attribution; no implied migration |
| B | Detailed as-built multi-account EKS architecture | §3 | All arrows/resources grounded in code and live scope; no utility or Fluent Bit sidecars |
| C | Verified PostgreSQL→SQL Server CDC pipeline | §4.3 | Real process names, source/target tables, trails and WebSocket |
| D | Oracle image → Engineering ECR → Helm OCI → Argo CD → EKS | §4.1 | Exact registry/build responsibilities and digest controls |
| E | Security/observability trust and telemetry paths | §4.4 | Distinguish Fluent Bit, CloudWatch Observability and monitor |
| F | MAIN six-phase DAG / approval and validation | §5 | Match actual conditional workflow and control gates |
| S1 | Corporate run #92 | §5 | Screenshot sanitized, governance override noted |
| S2 | GoldenGate four-runtime Service Manager certificates | §3/§8 | Both approved ADCB CAs, no key material |
| S3 | Running source and target processes | §7 | UI status captured after successful startup |
| S4 | CDC dataset proof and process stats | §7 | Screenshots 21–27 indexed with timestamp and DB names |
| S5 | Passive monitor UI | §9 | Include receiver-gap and alert-style caveats |

All diagrams should be authored as separate controlled artifacts, clearly versioned and captioned. Add them only after their architecture matches current implementation and bank publishing rules.

---

## 13. Document lifecycle and change history

- **Source of truth:** current corporate-approved implementation and live evidence; the corporate implementation repository must be matched to the actual approved deployment SHA.
- **Revision trigger:** architecture changes, new POC runtime, new CDC engine-pair result, monitoring change, security decision, recovery test or formal production-readiness acceptance.
- **Review workflow:** update page source → verify code and evidence → technical/DBA/security review as applicable → publish updated Confluence page → record version/commit/date.
- **No silent status upgrades:** “Implemented” must not become “Validated” without reproducible live evidence and acceptance ownership.

| Version | Date | Change summary | Review / publication |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Initial comprehensive parent page based on six-phase POC implementation and verified PostgreSQL→SQL Server CDC | Draft for technical review |
| 1.1 | 05-Nov-2026 | Embed six repository-managed SVG images into the Confluence landing-page source | Pending architecture review |
| 1.2 | 05-Nov-2026 | Technical cross-check: clarify MAIN action/override defaults, EFS ownership, TLS trust boundaries, monitor metrics and log retention; add RACI, decisions and navigation | Pending bank technical/security/operational sign-off |

---

*Related source: `MASTER_PROMPT.md` in the private documentation repository. Manager POC requirements and architecture diagrams are design-context references. All incomplete placeholders are intentionally visible for the next documentation phase.*


*Publication QA (06-Nov-2026): Improved reader navigation and replaced selected reference tables with concise explanatory lists. Technical runtime acceptance and bank approvals remain governed by the cited source and evidence records.*
