# Oracle GoldenGate on AWS EKS — Architecture, Automation & Implementation

> **Enterprise GoldenGate Modernization | Amazon EKS Proof of Concept | ADCB**
>
> **Document purpose:** Architectural landing page and implementation index for the containerized Oracle GoldenGate POC. This page summarizes *the deployed design*, *how the components work together*, *what was demonstrated*, and *what remains for production readiness*. Detailed build instructions, technical configuration, test cases and runbooks are maintained in the linked child pages.

| Document control | Value |
| --- | --- |
| Document ID | GG-EKS-POC-OVERVIEW-001 |
| Version / baseline | 1.0 — 05 November 2026 |
| Status | Initial architecture documentation — technical review required before Confluence publication |
| Environment | DEV / POC, AWS Europe (Ireland), `eu-west-1` |
| Implementation source | [GoldenGate implementation repository](https://github.com/nvkasun/implementation) |
| Reviewed implementation reference | `main`, commit `ca6e0b5849ec7c6d51eb3391659daa7db84ed1d4` (personal mirror; checked 05 November 2026) |
| Corporate deployment evidence | GitHub Actions MAIN environment-wide Deploy, run **#92**, successful on 05 November 2026 (per supplied screenshot) |
| Document owner / approver | **[TO CONFIRM — team, technical owner, architecture/security reviewers]** |
| Information classification | **[TO CONFIRM — follow ADCB internal classification and Confluence access policies]** |
| Evidence register | **[PLACEHOLDER — link to approved evidence index / Confluence attachments]** |

> **Diagram format:** Six Mermaid diagrams are embedded directly in this Markdown source so architecture changes can be reviewed alongside code. GitHub renders Mermaid; Confluence may require a Mermaid-enabled macro or an exported SVG/PNG/draw.io image. Each figure retains a clearly labeled final-image replacement placeholder. Every diagram is a logical representation rather than a claim of independently verified production network routes.

**Evidence status terminology used throughout**

- **Validated:** Successful result independently observed in supplied corporate UI or database/GoldenGate screenshots.
- **Implemented:** Present in the reviewed source architecture/configuration, without claiming complete live acceptance.
- **Pending verification:** A mechanism or requirement exists, but specific end-to-end evidence has not yet been recorded.
- **Planned / gap:** Not currently implemented or not demonstrated to an acceptable POC standard.

---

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
| Functional data replication | PostgreSQL Extract → encrypted trail → Distribution/Receiver over WSS → SQL Server Replicat | **Validated:** INSERT/UPDATE/DELETE propagated and independently confirmed |
| Runtime observability | Passive monitor + DynamoDB state; Fluent Bit and CloudWatch layers | **Validated:** monitor discovers active processes; **pending:** complete alerting/metric-delivery acceptance |
| Operational assurance | Health/ownership gates, read-only discovery, structured acceptance and incident runbooks | **Partly implemented:** formal backup/rollback/failover/load tests pending |

> **POC safety boundary:** Only authorized synthetic test records are in scope. Customer or production data must not be introduced into the DEV replication test.

---

## 2. Background and scope

### 2.1 Existing estate (reference/current state)

The reference architecture supplied for this initiative depicts **Oracle GoldenGate 19c Classic** in the ADCB INJIZAT production environment and ADCB DOZ disaster-recovery environment. It illustrates Oracle-focused replication, active/passive arrangements and ACFS-backed storage and replication components. That diagram explains the modernization motivation; it is **not** the architecture deployed by this EKS POC and **does not** imply that production workloads have already migrated.

### Diagram A — Existing GoldenGate 19c Classic (reference only)

```mermaid
flowchart LR
    subgraph PR["ADCB INJIZAT — PROD (reference)"]
      PDB["Oracle production database"]
      PGG["GoldenGate 19c Classic"]
      PACFS[("ACFS / trail storage")]
      PDB --> PGG --> PACFS
    end
    subgraph DR["ADCB DOZ — DR (reference)"]
      DGG["GoldenGate 19c Classic"]
      DDB["Oracle DR database"]
      DACFS[("ACFS / trail storage")]
      DACFS --> DGG --> DDB
    end
    PACFS -->|"Reference replication / DR flow"| DACFS
    OPS["DBA / operations"] -. "Operations" .-> PGG
    OPS -. "Operations" .-> DGG
```

*Figure A — Simplified conceptual redraw based on the manager's existing-state Oracle-to-Oracle PROD/DR reference, **not** an as-built reconstruction or evidence of a production cutover. Confirm precise active/passive component direction and storage topology against the original approved diagram before Confluence publication.*

**[IMAGE REPLACEMENT PLACEHOLDER — Approved current-state diagram or draw.io/PNG export]**

### 2.2 Why EKS / intended benefits

The POC seeks to reduce host-specific drift, standardize the runtime lifecycle, improve immutable artifact promotion, separate infrastructure delivery from database replication configuration, and establish auditable control points for security, availability and observability. Kubernetes supplies consistent scheduling and pod management, while persistent volumes preserve stateful GoldenGate directories across application reconciliation.

The POC is designed as a **controlled proving ground**. It does not itself authorize production cutover or guarantee active/active, no-data-loss, autoscaling or tested disaster recovery.

### 2.3 Scope and exclusions

**In scope:** DEV EKS workload infrastructure and runtime delivery, GitHub Actions/Argo CD automation, per-runtime OCI image/Helm deployment, private networking and enterprise certificates, stateful storage, approved secret access, PostgreSQL-to-SQL Server test connectivity/CDC, monitor development, container logging, metrics infrastructure and traceable verification.

**Not demonstrated or outside the completed POC:** replacing the current Oracle production/DR topology, enterprise-wide migration, real customer data replication, fully automated GoldenGate process configuration, universal active/active replication, and SLA-grade failure-recovery guarantees.

---

## 3. As-built architecture and system boundaries

### Diagram B — As-built logical AWS EKS architecture

```mermaid
flowchart TB
    OP["Authorized engineering operator"] -->|"Manual MAIN dispatch / approval"| GH["GitHub Actions — 6-phase orchestrator"]
    ORA["Oracle Container Registry"] -->|"Approved image import"| SYNC["Image sync workflow"]
    subgraph ENG["Engineering / build account"]
      ECR["Private Amazon ECR\nGoldenGate images + OCI Helm charts"]
    end
    SYNC --> ECR
    GH -->|"IaC / deployment orchestration"| AWS["AWS prerequisites — Terraform"]
    GH -->|"Chart publishing + Argo reconciliation"| ARGO

    subgraph WORK["POC workload account · eu-west-1"]
      ALB["Internal ALB + ACM HTTPS"]
      EFS[("EFS · persistent /u02")]
      SM["Secrets Manager"]
      DDB[("DynamoDB · monitor state/config")]
      CW["CloudWatch Logs / metrics / dashboards"]
      AWS
      subgraph EKS["Private EKS · gg-poc-dev"]
        ARGO["Argo CD · argocd namespace"]
        CSI["Secrets Store CSI"]
        subgraph RT["goldengate-dev · GoldenGate StatefulSets"]
          PG1["PostgreSQL source · 001"]
          MS1["SQL Server target · 001"]
          OR2["Oracle source · 002"]
          PG2["PostgreSQL target · 002"]
        end
        subgraph MONNS["goldengate-monitoring"]
          MON["Passive gg-monitor"]
        end
        FLB["Shared Fluent Bit DaemonSet"]
        CWO["CloudWatch Observability"]
      end
    end

    ECR -->|"OCI charts / image pulls"| ARGO
    ECR -->|"Runtime images"| RT
    ARGO -->|"ApplicationSet / Helm reconciliation"| RT
    ALB -->|"Private HTTPS management"| RT
    ALB -->|"Private portal"| MON
    SM -->|"CSI-mounted secrets/certs"| CSI
    CSI --> RT
    CSI --> MON
    RT -->|"PVCs"| EFS
    MON -->|"Read-only GoldenGate REST"| RT
    MON -->|"Lease + state + CONFIG"| DDB
    MON -->|"Gated process metrics"| CW
    RT -. "Container stdout/stderr" .-> FLB
    MON -. "Container stdout/stderr" .-> FLB
    FLB --> CW
    CWO --> CW
    PGDB[("POC PostgreSQL DB")] <-->|"Private DB connectivity"| PG1
    MSDB[("POC SQL Server DB")] <-->|"Private DB connectivity"| MS1
    ODB[("Oracle test source · separately validated later")] -. "Private DB connectivity" .-> OR2
    PGDB2[("PostgreSQL test target · separately validated later")] -. "Private DB connectivity" .-> PG2
    PG1 ==>|"CDC transport · WSS"| MS1
```

*Figure B — Logical as-built component relationships, not a routing, subnet, security-group or IAM implementation diagram. Engineering ECR and workload EKS occupy separate accounts. Database access is direct/private from the appropriate runtime, **not routed through the management ALB**; the ALB serves management/monitor ingress and GoldenGate secure transport endpoints as configured. The Oracle→PostgreSQL pipeline is a deployed topology but not yet a verified CDC result. Validate exact network-account boundaries before producing a detailed network topology.*

**[IMAGE REPLACEMENT PLACEHOLDER — Final approved AWS multi-account draw.io/PNG architecture]**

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

## 4. How the complete solution operates

### 4.1 Artifact supply chain — from vendor image to running pod

1. Authorized image-sync workflow obtains an approved GoldenGate image from the permitted Oracle registry source.
2. Image is imported/tagged into the private Engineering ECR repository; provenance, version/digest and scan evidence are governed separately.
3. GitHub Actions resolves the deployment's configured image reference and validates the required artifacts/cluster prerequisites.
4. Versioned Helm OCI charts are published to the approved private registry path; Argo CD OCI credentials are refreshed by the configured ECR token sync mechanism.
5. Argo CD reconciles the appropriate runtime chart/StatefulSet from the canonical registry; EKS nodes pull the approved image and mount the existing EFS/CSI volumes.
6. GoldenGate management services start; registration/route checks and Phase 5B CA trustpoint verification run before final acceptance.

### Diagram D — Image and Helm OCI artifact delivery lifecycle

```mermaid
flowchart LR
    ORA["Oracle Container Registry\napproved vendor images"] -->|"Controlled import"| SYNC["OPS 91 · ECR image sync"]
    SYNC --> ECR[("Engineering private ECR")]
    DESC["Canonical env + runtime descriptors"] --> MAIN["GitHub Actions MAIN"]
    MAN["Manual dispatch + approval"] --> MAIN
    MAIN -->|"Resolve selected runtimes"| P5["Phase 5 · chart validation / publication"]
    P5 -->|"Versioned Helm OCI chart"| ECR
    ECR -->|"Authorized OCI chart fetch"| ARGO["Argo CD ApplicationSets"]
    ECR -->|"Approved image pull"| POD["EKS GoldenGate StatefulSet"]
    ARGO -->|"Desired-state reconciliation"| POD
    POD -->|"Preserve /u02"| EFS[("EFS persistent state")]
    P5 -->|"Post-reconcile CA trust registration"| CA["Service Manager truststore"]
    POD --> CA
    POD -->|"Readiness + final monitor acceptance"| ACCEPT["Phase 5/6 acceptance"]
```

*Figure D — Reusable image-sync and deployment pathways; the standard MAIN Deploy resolves existing approved images rather than rebuilding Oracle GoldenGate binaries on every run. Distinguish corporate image-scan/provenance evidence from the mere presence of a registry artifact.*

**[IMAGE REPLACEMENT PLACEHOLDER — Approved build/deploy lifecycle diagram]**

### 4.2 GitOps and runtime configuration ownership

**GitHub Actions** owns orchestration, gated execution, dynamic selection, prerequisites and acceptance. **Argo CD** owns permitted Kubernetes application desired-state reconciliation. **Terraform** owns the defined AWS resources and governance. **GoldenGate administrators / DBAs** own replication credentials, source logging/publication, paths, Extract and Replicat settings, and start/stop decisions for the POC.

A green infrastructure workflow is **not sufficient evidence of CDC operation**. Database mutations and GoldenGate process statistics provide that independent proof.

### 4.3 Verified end-to-end data movement

### Diagram C — Verified PostgreSQL → SQL Server CDC flow

```mermaid
flowchart LR
    PGDB[("PostgreSQL · defaultdb\ngg_poc.replication_test")]
    PUB["Logical publication\ngg_poc_cdc_pub"]
    EXT["Extract EPG001\nPostgreSQL runtime"]
    PA[("Local encrypted trail · pa\nPersistent /u02")]
    DIST["Distribution Path\nDP_PG_MSSQL_001"]
    WSS{{"Private secure transport · WSS"}}
    RECV["Receiver Path\nDP_PG_MSSQL_001"]
    RA[("Remote trail · ra\nPersistent /u02")]
    REP["Replicat RMS001\nSQL Server runtime"]
    MSDB[("SQL Server · goldengate_poc\ngg_poc.replication_test")]
    PGDB -->|"INSERT / UPDATE / DELETE"| PUB --> EXT --> PA --> DIST --> WSS --> RECV --> RA --> REP --> MSDB
```

*Figure C — Functionally verified synthetic row ID 1001: 1 captured and applied INSERT, 1 UPDATE and 1 DELETE. Source and target SQL evidence agrees with GoldenGate Extract and Replicat statistics. Replication processes/paths were configured manually for the POC, separate from GitOps infrastructure reconciliation.*

**[IMAGE REPLACEMENT PLACEHOLDER — Final CDC dataflow diagram]**

```text
PostgreSQL defaultdb.gg_poc.replication_test
    │ logical decoding / publication gg_poc_cdc_pub
    ▼
GoldenGate Extract EPG001 (source runtime)
    │ encrypted local trail: pa  [/u02 / EFS]
    ▼
Distribution Path DP_PG_MSSQL_001
    │ authenticated WSS over approved private ingress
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

```mermaid
flowchart TB
    SM["Bank-controlled AWS Secrets Manager"] -->|"Approved secrets + TLS chain"| CSI["Secrets Store CSI"]
    CSI -->|"Mount, no hardcoded credentials"| GG["GoldenGate runtime pods"]
    CSI -->|"Approved monitor credentials"| MON["Passive gg-monitor"]
    CA["Phase 5B CA registrar"] -->|"Read, validate, skip matches / register missing"| API["Service Manager truststore API"]
    GG --> API
    MON -->|"Read-only REST: services and processes"| GG
    MON <-->|"Lease / STATE / CONFIG"| DDB[("DynamoDB")]
    MON -->|"CloudWatch publication subject to gates"| CW["CloudWatch metrics"]
    GG -. "Container stdout/stderr" .-> FB["Fluent Bit · node DaemonSet"]
    MON -. "Container stdout/stderr" .-> FB
    FB -->|"Namespace-scoped delivery"| LOGS["CloudWatch Logs"]
    CWO["CloudWatch Observability\nEKS/container metrics"] --> CW
    EF[("EFS /u02 GG file logs")] -. "Not currently tailed by Fluent Bit" .-> GAP["Separate future file-log mechanism"]
```

*Figure E — Three distinct telemetry functions: Fluent Bit container log shipping, AWS-native container metrics, and a passive GoldenGate REST collector with DynamoDB state. No runtime Fluent Bit or utility sidecars, no monitoring-controlled Extract/Replicat start/stop, and no claim of live notification delivery.*

**[IMAGE REPLACEMENT PLACEHOLDER — Approved observability and trust diagram]**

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

### Diagram F — Six-phase MAIN lifecycle and operational separation

```mermaid
flowchart TD
    MAN["Operator · workflow_dispatch"] --> MODE{"Action?"}
    MODE -->|"Validate"| V["Phase 1 model + local validation\nother deploy-gated mutations skipped"]
    MODE -->|"Deploy · approved"| AUTH["Protected authorization + governance guards"]
    AUTH --> P1["1 · Canonical model, discovery and preflight"]
    P1 --> P2["2 · AWS prerequisites"]
    P2 --> P3["3 · Argo CD ownership / reconciliation"]
    P3 --> P4["4 · Platform, observability and shared secrets"]
    P4 --> P5["5 · Selected GoldenGate runtimes + CA registration"]
    P5 --> P6["6 · Passive monitor + final acceptance"]
    P6 --> OK["Successful deployment acceptance"]
    V --> VV["Validation result · no runtime deployment"]
    P5 -. "Does not create or start CDC processes" .-> DBA["DBA/operator configures\nExtract / Distribution / Receiver / Replicat"]
    AUTH -. "Failure blocks downstream phases" .-> STOP["Fail closed"]
```

*Figure F — Conceptual sequential high-level orchestration; the real GitHub Actions workflow contains conditionally skipped jobs, reusable workflows and dependency gates. It must not be read as a substitute for the exact workflow DAG. Validate performs only the validations specifically permitted by workflow mode and does not register CAs or reconcile runtimes. A governance override is exceptional and requires authorized justification.*

**[IMAGE REPLACEMENT PLACEHOLDER — Exact GitHub Actions DAG export or approved flowchart]**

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
| SQL Server Receiver Path | RUNNING; WSS transport, nonzero bytes/messages and remote-trail file writes | Receiver Network Statistics |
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
| Backup / restore / rollback and disaster recovery | **Pending** | Approved stateful recovery rehearsal with recovery point/time measures |
| Performance/latency/throughput and resource sizing | **Pending** | Execute agreed synthetic workload profiles, record workload/lag/resource metrics |
| Oracle → PostgreSQL replication | **Not yet validated** | Separate approved end-to-end functional test and evidence |
| Formal production migration/cutover | **Out of POC scope** | Separate production architecture, controls, compliance and go/no-go review |

### 10.1 Tracked priorities

1. **Monitoring correctness:** troubleshoot zero-lag alert rendering and implement Receiver Path discovery without altering replication processes.
2. **Operational observability:** validate specific CloudWatch log and metric delivery paths; finish approved alerting routes and runbooks.
3. **Stateful resilience:** design safe, auditable pod restart, reschedule, EFS and checkpoint persistence/backup/restore tests; do not destroy/recreate persistent state to simulate failure.
4. **Scale and recovery benchmarks:** measure CDC latency, lag, resource limits, recovery times and throughput under controlled synthetic load.
5. **Additional replication flows:** complete Oracle→PostgreSQL and future engine-pair acceptance individually.
6. **Production readiness:** architecture/security/DBA/operations reviews, licensing/image provenance, monitoring ownership, RPO/RTO and explicit go/no-go.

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

| Component | Verified repository paths |
| --- | --- |
| Canonical environment and runtime descriptors | `envs/dev/environment.yaml`; `envs/dev/pipelines/**/values.yaml` |
| MAIN orchestration and phase workflows | `.github/workflows/00-main-goldengate-orchestrator.yaml`, `30-*`, `40-*`, `50-*`, `60-*` |
| AWS Terraform resources | `Infra-repo/envs/dev/` and `envs/dev/*.tf` (scope varies by resource) |
| Argo CD Helm and token sync | `helm/argocd/`; `envs/dev/argocd/values.yaml` |
| GoldenGate Helm and identity hook | `helm/goldengate/`; `helm/goldengate/files/goldengate-identity/` |
| Phase 5 runtime/CA registrar | `automation/phases/phase5/phase5_runtime.py`; `automation/phases/phase5/ca_trust.py` |
| Shared platform and Fluent Bit | `helm/goldengate-platform/` |
| Monitor, Helm and state | `monitoring/monitor/`; `helm/goldengate-monitor/`; `envs/dev/dynamodb.tf` |
| CloudWatch assets and operations | `envs/dev/cloudwatch*.tf`; `.github/workflows/80-ops-monitor-metrics-config.yaml` |
| Image import/sync operation | `.github/workflows/91-ops-ecr-image-sync.yaml` |

---

## 12. Architecture diagrams and evidence insertion register

| Placeholder | Artifact required | Primary section | Verification before publication |
| --- | --- | --- | --- |
| A | Current GoldenGate 19c Classic PROD/DR reference | §2 | Reference-only attribution; no implied migration |
| B | Detailed as-built multi-account EKS architecture | §3 | All arrows/resources grounded in code and live scope; no utility or Fluent Bit sidecars |
| C | Verified PostgreSQL→SQL Server CDC pipeline | §4.3 | Real process names, source/target tables, trails and WSS |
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

- **Source of truth:** current corporate-approved implementation and live evidence; the personal implementation repository is a reviewable code mirror, not proof of what corporate `main` currently contains.
- **Revision trigger:** architecture changes, new POC runtime, new CDC engine-pair result, monitoring change, security decision, recovery test or formal production-readiness acceptance.
- **Review workflow:** update page source → verify code and evidence → technical/DBA/security review as applicable → publish updated Confluence page → record version/commit/date.
- **No silent status upgrades:** “Implemented” must not become “Validated” without reproducible live evidence and acceptance ownership.

| Version | Date | Change summary | Review / publication |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Initial comprehensive parent page based on six-phase POC implementation and verified PostgreSQL→SQL Server CDC | Draft for technical review |

---

*Related source: `MASTER_PROMPT.md` in the private documentation repository. Manager POC requirements and architecture diagrams are design-context references. All incomplete placeholders are intentionally visible for the next documentation phase.*
