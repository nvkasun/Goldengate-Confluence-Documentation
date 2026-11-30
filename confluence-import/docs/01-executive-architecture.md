# 01 — Executive Overview & Detailed Solution Architecture

> **Oracle GoldenGate on AWS EKS — Enterprise Modernization Proof of Concept**  
> *Detailed architecture baseline for ADCB engineering, architecture, security, DBA and operations review*

**Document details**

- **Document ID** — GG-EKS-POC-ARCH-001
- **Document version** — 1.0
- **Baseline date** — 05 November 2026
- **Scope / environment** — DEV POC, AWS `eu-west-1`, EKS `gg-poc-dev`
- **Document status** — **Engineering draft — technical, security, DBA and architecture sign-off pending**
- **Implementation reviewed** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; use the approved workflow run to identify the exact deployed revision
- **Documentation home** — **`00-overview.md`** (Confluence link target: `00-overview.md`; link after page creation)
- **Manager reference** — `GoldenGate_EKS_POC_Extracted_Document.docx`; three supplied architecture diagrams; screenshot-reconstructed reference ZIP (context only)
- **Corporate evidence baseline** — Successful six-phase environment-wide MAIN Deploy run **#92**, 05-Nov-2026, as observed in user-supplied screenshot


> **Architectural integrity rule.** This page documents the POC **as implemented in the reviewed code** and the capabilities **demonstrated by supplied evidence**, not an aspirational platform. The manager's proposal, reconstructed example repository and current PROD/DR diagram are reference material. A configured component is **not automatically a tested capability**. The reviewed implementation code does **not** independently prove the commit deployed by the corporate workflow.

**Diagram convention:** All images used below are real repository-managed SVG files under `docs/assets/diagrams/`. GitHub embeds them directly; export to approved PNG/SVG attachments as required for Confluence. Illustrations are **logical** and are not substitutes for authorized AWS VPC, firewall or enterprise architecture drawings.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Evidence and original screenshots** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation) · **Publication standard** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation). Architecture diagrams explain the design; only genuine approved screenshots prove an actual test or deployed state.

**CDC transport evidence clarification (06-Nov-2026):** The genuine receiver screenshot `image(20261105-171713).png` labels **Transfer Protocol: WS** and shows a port-443 endpoint. It supports WebSocket traffic and target trail writes; it does **not by itself establish WSS/TLS end-to-end or certificate validation**. Verify GoldenGate Distribution path security, ALB termination and the receiver endpoint separately before making a TLS compliance claim.

## Contents

1. **Executive architectural position** (Confluence link target: `#1-executive-architectural-position`; link after page creation)
2. **Existing architecture and the modernization case** (Confluence link target: `#2-existing-architecture-and-the-modernization-case`; link after page creation)
3. **Scope, design requirements and non-goals** (Confluence link target: `#3-scope-design-requirements-and-non-goals`; link after page creation)
4. **Architecture at a glance** (Confluence link target: `#4-architecture-at-a-glance`; link after page creation)
5. **AWS accounts, networking and trust boundaries** (Confluence link target: `#5-aws-accounts-networking-and-trust-boundaries`; link after page creation)
6. **Kubernetes runtime topology and GoldenGate internals** (Confluence link target: `#6-kubernetes-runtime-topology-and-goldengate-internals`; link after page creation)
7. **State and storage architecture** (Confluence link target: `#7-state-and-storage-architecture`; link after page creation)
8. **Artifact lifecycle and deployment control planes** (Confluence link target: `#8-artifact-lifecycle-and-deployment-control-planes`; link after page creation)
9. **Security architecture** (Confluence link target: `#9-security-architecture`; link after page creation)
10. **Data replication and validated flow** (Confluence link target: `#10-data-replication-and-validated-flow`; link after page creation)
11. **Monitoring and telemetry** (Confluence link target: `#11-monitoring-and-telemetry`; link after page creation)
12. **Availability, failure domains and recovery posture** (Confluence link target: `#12-availability-failure-domains-and-recovery-posture`; link after page creation)
13. **Architecture decisions and alternatives** (Confluence link target: `#13-architecture-decisions-and-alternatives`; link after page creation)
14. **Requirements and evidence traceability** (Confluence link target: `#14-requirements-and-evidence-traceability`; link after page creation)
15. **Risks, gaps and production-readiness dependencies** (Confluence link target: `#15-risks-gaps-and-production-readiness-dependencies`; link after page creation)
16. **Sources, diagrams, reviews and change log** (Confluence link target: `#16-sources-diagrams-reviews-and-change-log`; link after page creation)

---

## 1. Executive architectural position

### 1.1 Architecture summary

The POC demonstrates a **containerized Oracle GoldenGate Microservices runtime model** on privately networked **Amazon Elastic Kubernetes Service (EKS)**, with repeatable infrastructure and workload delivery through **Terraform**, **GitHub Actions**, **Helm OCI**, and **Argo CD**. State-bearing GoldenGate files reside on **Amazon EFS**, rather than on ephemeral pod filesystems. Administrator credentials and trust material are obtained through approved **AWS Secrets Manager / Secrets Store CSI** integration. A dedicated, **passive** fleet monitor observes real GoldenGate services and replication processes; container telemetry is handled separately through **Fluent Bit**, **CloudWatch**, and the CloudWatch Observability integration.

The solution has two deliberately distinct operational domains:

**Infrastructure/application platform domain:** Canonical runtime inventory, AWS prerequisites, EKS resources, container images, EFS, Kubernetes services, certificates, Argo CD reconciliation, monitoring and health acceptance are governed through the automation repository and corporate deployment workflow.

**Database replication domain:** Database permissions, PostgreSQL publications/slots, GoldenGate credential aliases, Extract, Distribution/Receiver paths, trails, Replicat and checkpoint configuration remain managed by authorized GoldenGate/DBA operators for the POC. The deployment workflow does **not** create or reset these processes.

This is a **production-aligned architecture pattern**, not a production migration or a fully tested high-availability/DR implementation.

### 1.2 Proven baseline

At the 05-Nov-2026 baseline, the corporate environment-wide deployment workflow completed its six phases; four GoldenGate management runtimes were accessible; the two bank CA trustpoints were shown on each runtime; and one PostgreSQL→Microsoft SQL Server pipeline completed source-only **INSERT, UPDATE and DELETE** CDC tests with corresponding target observations and GoldenGate-native process statistics. The custom monitor subsequently discovered the running Extract, Distribution Path and Replicat.

**Validated results do not imply** guaranteed RPO/RTO, full recovery after node failure, a particular CDC latency SLA, ready-to-use email/SNS alert escalation, or that the second Oracle→PostgreSQL topology has been functionally tested.

### 1.3 Business value and operating model

| Business / technical driver from POC proposal | Design response | Current qualification |
| --- | --- | --- |
| Reduce host-specific configuration drift | Versioned image/chart references; canonical environment and per-runtime descriptors; GitOps reconciliation | Implemented; deployment run verified |
| Standardize provisioning and repeatability | MAIN workflow, six gated phases, Terraform, reusable Helm OCI charts, folder-driven discovery | Implemented; environment-wide deployment evidence |
| Improve operational isolation | Kubernetes namespaces, service accounts, runtime-per-StatefulSet resources, discrete EFS volumes | Implemented; detailed multi-failure isolation not tested |
| Separate duties and sensitive material | Role-specific IRSA, Secrets Manager, CSI, approved operator interaction | Implemented; formal permission audit pending |
| Protect GoldenGate state | Runtime-specific EFS `/u02`; fail-closed storage identity/decommission logic | Implemented; restore/recovery rehearsal pending |
| Improve visibility | Passive process/service discovery, CloudWatch components, Fluent Bit stdout/stderr routing | Process discovery verified; metrics/alerting acceptance incomplete |
| Prove real heterogeneous CDC | PostgreSQL source → GoldenGate → SQL Server target | **Validated:** 1 insert, 1 update, 1 delete |
| Establish future production design | Gap register, acceptance criteria, RACI and explicit migration boundaries | Draft recommendation pending stakeholder review |

---

## 2. Existing architecture and the modernization case

### 2.1 GoldenGate 19c Classic reference environment

The manager-supplied current-state drawing describes an on-premises GoldenGate 19c Classic estate spanning **ADCB INJIZAT (PROD)** and **ADCB DOZ (DR)**, with Oracle databases, active/passive arrangement, ACFS-based filesystems and a site-to-site storage/replication relationship. Its purpose is to show existing operating context and dependencies. The drawing does not establish that the EKS POC has superseded or migrated these workloads.

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-a-current-state.png — Reference GoldenGate 19c Classic PROD/DR environment]**

*Figure 1 — Simplified existing-state reference, derived from the manager's PROD/DR diagram. Verify the precise site roles, storage paths and DR topology against the original approved drawing before external publication.*


### 2.2 Problem statement

The manager's POC proposal identifies limitations of host-centric GoldenGate estates: heterogeneous server configurations, manual release coordination, patching drift, scaling complexity, inconsistent monitoring and recovery procedures, and limited standardization of access and infrastructure controls. Containerization can address some platform operations concerns; it **does not itself eliminate CDC statefulness**, database topology constraints or the need for GoldenGate-specific operations and licensing.

### 2.3 Modernization boundary

The existing GoldenGate 19c Classic environment remains the **reference baseline**. The EKS POC demonstrates newer GoldenGate Microservices workloads in a controlled DEV environment and uses **synthetic test data**. No assertion is made about copying customer data, changing on-prem production replication routes, production cutover, or an approved future DR design.

---

## 3. Scope, design requirements and non-goals

### 3.1 In-scope design

The architecture addresses:
- A private EKS runtime environment and standard container deployment model.
- The required infrastructure/network prerequisites **within the ownership of this application project**; existing enterprise landing-zone EKS/network building blocks are reused where applicable.
- Approved Oracle vendor image import into private Engineering ECR, container/Helm artifact selection and security review.
- GitHub Actions deployment orchestration, Helm templating, Argo CD ApplicationSet reconciliation, and explicit action/selection inputs.
- Isolated runtime identities, Kubernetes namespace/RBAC/IRSA roles and approved administrator access.
- EFS-backed GoldenGate trails, checkpoints and configuration, with fail-closed non-destruction safeguards.
- Secret and certificate material mounted via Secrets Store CSI, enterprise CA trustpoint registration, and database trust-bundle support.
- GoldenGate REST monitoring, DynamoDB leases/STATE/CONFIG, container logs and EKS telemetry.
- Real synthetic PostgreSQL→SQL Server CDC validation and a traceable acceptance package.

### 3.2 Explicit exclusions and limits

Not in the completed proof: enterprise-wide migration; production DR replacement; operator-independent creation of GoldenGate Extracts/Replicats; unbounded automatic CDC failover; automatic checkpoint repositioning; fully activated alert notification chains; proven end-to-end recovery with RTO/RPO; approved load-based sizing; proven Oracle→PostgreSQL CDC; or a production security/compliance certification.

**Boundary from the manager's diagram:** Its conceptual Oracle→PostgreSQL example includes utility sidecars, in-pod Fluent Bit sidecars, a separate alerter, and a Kafka/DDA follow-on example. Those are **not evidence** that the current POC deploys the same sidecars, an operational `gg-alerter`, or a running Kafka/DAA replication workflow. Treat them only as candidate design references.

### 3.3 Requirement categories

| Requirement class | Architecture position |
| --- | --- |
| Functional CDC | Proven for PostgreSQL→SQL Server INSERT/UPDATE/DELETE only |
| Operational automation | Six-phase deployment architecture and successful DEV run |
| Cloud security | IAM/IRSA, TLS/CSI, private ingress and trustpoint automation; further security review required |
| Availability | StatefulSet and EFS controls implemented; recovery/HA evidence remains pending |
| Observability | Real process discovery; alerting and complete CloudWatch publication/ingestion evidence pending |
| Compliance and governance | Built-in controls and a known override-default finding; production sign-off not claimed |

---

## 4. Architecture at a glance

### 4.1 Enterprise as-built logical model

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-b-aws-eks-as-built.png — Logical as-built GoldenGate EKS architecture]**

*Figure 2 — As-built logical ecosystem showing private EKS, separate Engineering ECR, GoldenGate runtimes, EFS, managed secrets, Argo CD, passive monitoring and CloudWatch. It is not an authorized subnet or firewall architecture. The second pipeline is deployed but its CDC validation is pending.*

The key architectural separation is between **artifact supply**, **cluster application orchestration**, **GoldenGate replication**, and **observability**. Cross-account permissions let the workload consume approved images/charts without granting each GoldenGate runtime the permissions of a CI/CD runner or monitoring service.

### 4.2 Environment identification

| Property | DEV POC architecture |
| --- | --- |
| AWS Region | `eu-west-1` (Ireland) |
| EKS cluster | `gg-poc-dev` |
| GoldenGate runtime namespace | `goldengate-dev` |
| Passive monitoring namespace | `goldengate-monitoring` |
| Argo CD namespace | `argocd` |
| EKS observability namespace | `amazon-cloudwatch` |
| GoldenGate runtime inventory | Four descriptors within two pipelines |
| Deployment configuration source | `envs/dev/environment.yaml` and `envs/dev/pipelines/<pipeline>/<runtime>/values.yaml` |
| GoldenGate runtime image tag | `23.26.3.0.6` in the reviewed four runtime descriptors; check image digest in corporate artifact evidence |
| Runtime implementation | StatefulSet with one vendor main container and an initialization container where templated; **no utility/Fluent Bit runtime sidecars** |
| Replication process configuration | Operator / DBA controlled, outside GitOps |

**Do not publish full AWS account numbers, OIDC issuer identifiers, internal certificates, keys, IP plans or sensitive endpoints in this overview.** Approved operational appendices can hold such information under more restrictive access.

---

## 5. AWS accounts, networking and trust boundaries

### 5.1 Responsibility and trust-zone diagram

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-g-account-boundaries.png — AWS account, network and operating responsibility boundaries]**

*Figure 3 — Logical responsibilities: Engineering/build artifact supply, enterprise networking and private workload account. Lines illustrate intended control/connectivity relationships and do not prove individual Transit Gateway routes, Direct Connect circuits, security group rules or subnet assignments.*

### 5.2 Account and component ownership

| Boundary | Components / responsibilities | What the POC source confirms |
| --- | --- | --- |
| Engineering/build | Approved GitHub/CodeBuild runner interface; Oracle vendor image sync; Engineering ECR image and OCI Helm artifact repositories | Workflow integration, artifact repository roles, image-sync operations, private registry paths |
| Workload/POC | Private EKS runtime workloads; application-owned AWS IAM/IRSA/EFS/DynamoDB/CloudWatch/Secrets Manager prerequisites | DEV canonical environment and Terraform/Helm deployment definitions |
| Central networking / shared services | DNS, transit/private enterprise access, firewalls, enterprise PKI and approved network controls | Manager's proposed network path and environment references; **exact account routing ownership needs network sign-off** |
| Database systems | POC PostgreSQL, Microsoft SQL Server and planned other engine-pair endpoints | Tested PostgreSQL/MSSQL flow and runtime descriptors; not a claim all on-prem database paths are tested |
| Corporate deployment/governance | Reviewed corporate runner access, approval and conditional infrastructure orchestration | Successful corporate run #92; approvals/override attestation still require recorded evidence |

The architecture does **not** assume the POC Terraform module re-creates the EKS cluster, VPC, Direct Connect, Transit Gateway, shared EFS security group or enterprise DNS each time. Existing enterprise infrastructure and Terraform state ownership must be identified before implementation or recovery actions.

### 5.3 Network traffic classes

| Traffic class | Origin → destination | Protocol / endpoint | Security and evidence |
| --- | --- | --- | --- |
| Operator access | Approved VDR / enterprise network → internal ALB → GoldenGate UI | HTTPS listener 443; runtime HTTPS service 8443 | Internal scheme and ACM certificate; network route/ACL evidence requires network team review |
| Argo CD UI | Authorized internal operator → shared internal ALB → Argo CD | HTTPS 443 | Argo CD standalone/bootstrap ingress owns shared ALB-exclusive settings; credentials/SSO review separate |
| GoldenGate data path | Source Distribution → target Receiver via approved private route/ingress | WebSocket (Receiver UI reports WS); receiver service uses 9014 internally | **Validated:** running path and Receiver UI-reported WS transport; port-specific controls require approval |
| Runtime-to-database | GoldenGate pod → source/target database listener | Engine-dependent DB connection, not ALB-routed | **Validated for CDC test:** source/target connection function; exact firewall rules not reproduced |
| GoldenGate admin/service | Service Manager/NGINX → Admin, Dist, Recv endpoints within runtime | GoldenGate internal management service endpoints, runtime HTTPS reverse-proxy | Registration-aware NGINX hook protects routing to retained registered name |
| Runtime state | Pod/node → EFS mount targets | TLS-enabled EFS NFS mount, standard NFS 2049 at network layer | Shared EFS SG looked up; actual SG rule ownership lives with infrastructure |
| Secret retrieval | CSI provider / IAM-assumed workload identity → Secrets Manager/KMS | AWS API endpoints | Role-specific access; values never committed |
| Log forwarding | Node Fluent Bit → CloudWatch Logs | AWS API using dedicated IRSA | Namespace-selected streams, filesystem-backed buffer; delivery acceptance must be captured |
| Monitor health/state | `gg-monitor` → GoldenGate REST → DynamoDB / optional CloudWatch | Read-only HTTPS REST and AWS APIs | Passive; guarded metrics publication and lease leadership |

**Important network distinction:** The **internal ALB is a management/secure-transport ingress component**. GoldenGate connections to source and target databases use the relevant private DB network path, **not a generic DB connection routed through the management ALB**. Avoid interpreting conceptual manager arrows as packet-level path evidence.

### 5.4 Ingress ownership and routing design

Argo CD is configured for a **DEV non-HA, single-replica** deployment. Its own `argocdServerIngress` bootstraps the internal shared ALB and declares the exclusive `scheme: internal` property. Later GoldenGate and monitoring ingresses join the shared group in `shared` mode, carrying safe per-ingress values such as host, target type, listener and certificate, without repeating ALB-global exclusive annotations.

GoldenGate runtime descriptors use Kubernetes Service type `ClusterIP`, management HTTPS port `8443`, source Distribution port `9013` where configured, target Receiver port `9014` where configured, and Performance Metrics `9015`. These are **chart service contracts**, not evidence that each port is directly exposed externally. The standard administration access path remains the approved internal HTTPS ingress.


---

## 6. Kubernetes runtime topology and GoldenGate internals

### 6.1 Detailed runtime architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-h-runtime-persistence.png — GoldenGate StatefulSet, EFS and deployment identity architecture]**

*Figure 4 — Stateful runtime contract: descriptor → Helm/Argo desired state → StatefulSet → init + one GoldenGate main container → EFS/ephemeral volumes, with CSI secrets and startup registration checks.*

The GoldenGate runtime Helm chart enforces **`deploymentModel: singleRuntime`**. The canonical folder identity determines its Helm release, Kubernetes resource names, Argo CD Application identity, PVC namespace relationship, monitor registry entry and bootstrap GoldenGate identity. Runtime descriptors explicitly set `deployment.enabled`; a retired root-level `replication:` structure and duplicated environment-level settings are not accepted contracts.

### 6.2 GoldenGate runtime inventory

| Pipeline | Runtime descriptor | Engine / role | GoldenGate app status at POC baseline |
| --- | --- | --- | --- |
| `repltest-pg-to-mssql-001` | `gg-postgresql-repltest-001` | PostgreSQL, source | Deployed; Extract `EPG001` and Distribution Path `DP_PG_MSSQL_001` Running and CDC verified |
| `repltest-pg-to-mssql-001` | `gg-mssql-repltest-001` | SQL Server, target | Deployed; Receiver Path and Replicat `RMS001` Running and CDC verified |
| `repltest-ora-to-pg-002` | `gg-oracle-repltest-002` | Oracle, source | Runtime deployed; end-to-end CDC not yet established |
| `repltest-ora-to-pg-002` | `gg-postgresql-repltest-002` | PostgreSQL, target | Runtime deployed; end-to-end CDC not yet established |

An additional engine image present in the Engineering registry (such as DAA or MySQL) does **not** prove a corresponding runtime exists in EKS or a replication flow is active. **Pipeline topology metadata is not process configuration.**

### 6.3 Container mechanics

The `helm/goldengate/templates/runtime-statefulset.yaml` template defines a preparatory `prepare-u02-permissions` init container followed by the vendor GoldenGate main container; it mounts `/u02`, `/u03`, CSI administrator credentials, TLS material, deployment-identity scripts and (for PostgreSQL) an approved database CA trust ConfigMap.

The main runtime exposes internal GoldenGate services and uses readiness/liveness probes. Its chart defaults are intended to be overridden by fully validated per-runtime values; no runtime size, request/limit budget or performance SLA should be inferred from the presence of these probes.

No standalone `utility-sidecar`, `fluent-bit` sidecar, `gg-alerter` sidecar or self-healing runtime process agent is deployed by this chart. Fluent Bit is node-scoped and the monitor is a separate application.

### 6.4 Runtime name versus registered GoldenGate deployment

The **runtime ID** is derived from the descriptor folder and drives EKS/Helm naming. The **registered GoldenGate deployment** is persisted inside Service Manager data on `/u02`. A volume reused after earlier bootstrap may retain an older registered deployment name even if the canonical runtime ID has changed.

Startup hooks supplied under `helm/goldengate/files/goldengate-identity/` query the local Service Manager API, require precisely one valid application deployment, resolve that actual name and use it for NGINX service routing. The hooks fail closed on invalid/multiple registrations, bad credentials or broken routing; they **do not** rename GoldenGate on disk or reset `/u02`.

### 6.5 Service-level resilience versus CDC correctness

Kubernetes **Ready** and GoldenGate service **Running** show management/runtime health. Actual CDC correctness must additionally be established from database effects, trail positions, Extract/Replicat checkpoints, source-to-target DML outcomes and process lag. Neither an ALB healthcheck nor a green Argo CD Application proves that a user transaction reached the target database.

---

## 7. State and storage architecture

### 7.1 `/u02` and `/u03` data classes

| Location / resource | Content and lifecycle | Architecture rule |
| --- | --- | --- |
| `/u02` on EFS | GoldenGate deployment state, trails, parameter/runtime files, checkpoints, recovery-related data | **Persistent and non-disposable**; never reset as part of normal GitOps reconciliation |
| `/u03` `emptyDir` | Ephemeral runtime scratch | May be lost on pod recreation; do not place persistent CDC state there |
| EFS filesystem / mount targets | One dedicated managed EFS module instance per applicable runtime; infrastructure module owns filesystem and mount targets | Identity/creation token is deterministic; decommission independent from runtime enabled flag |
| Kubernetes PVC and StorageClass | Runtime-specific storage identity, CSI mount and retention configuration | `Retain` and Argo CD prune/delete policies are protective but **not a tested backup** |
| EFS CSI access points | Dynamically provisioned by CSI | Not created as Terraform resources by the app EFS module |

### 7.2 Managed versus existing EFS

Runtime values explicitly choose `persistence.efs.mode: managed` or `existing`. In **managed** mode, Terraform uses a deterministic creation token derived from environment/runtime ID and resolves a real EFS ID. A runtime descriptor must not independently specify a managed-mode filesystem ID. In **existing** mode, an explicitly approved filesystem ID can be supplied by the owner.

Per-runtime storage cardinality is deliberate: **one runtime → one managed EFS filesystem**. Source and target deployments do not share a state volume merely because they belong to the same logical replication pipeline. EFS mount options include TLS where configured.

### 7.3 Destruction and reset controls

The application EFS Terraform code currently keeps `goldengate_managed_efs_decommission_ids` **empty** with a precondition rejecting entries until a future separately approved teardown mechanism exists. Managed EFS cannot be deleted simply because `deployment.enabled` changed to false. Phase 1 adds storage identity/inventory guards, and special DEV access-point cleanup is separately invoked and authorized.

**Never use any of these as an unreviewed recovery tactic:** deleting an EFS filesystem, recreating the same runtime on an empty volume, deleting PostgreSQL logical slots, truncating/renumbering trail files, or repositioning Replicat checkpoints.

### 7.4 Remaining stateful resilience acceptance

The architecture is designed to preserve state, but the following evidence is still **pending**: controlled restart with process recovery, Kubernetes node drain/rescheduling, EFS remount and checkpoint continuity, application-level backup/restore, filesystem recovery behavior, and RPO/RTO measurements. Tests must be designed so that simulation does not destroy the successful CDC baseline.

---

## 8. Artifact lifecycle and deployment control planes

### 8.1 Artifact supply

The image provisioning mechanism imports approved GoldenGate vendor image variants from Oracle Container Registry through a controlled operation (`.github/workflows/91-ops-ecr-image-sync.yaml`) into the private Engineering ECR. Helm charts are packaged and published as OCI artifacts to the appropriate registry path. The EKS workload account consumes approved images through cross-account permissions and image-pull controls; it is **not necessary to rebuild GoldenGate software on every MAIN Deploy**.


### 8.2 Deployment orchestration and GitOps

The manual corporate workflow `.github/workflows/00-main-goldengate-orchestrator.yaml` orchestrates six major phases:

| Phase | Principal outcome | Architectural safety boundary |
| --- | --- | --- |
| 1 — Model & preflight | Validate environment/descriptor contract, selected runtime matrix and live prerequisites | No implicit EFS deletion; fail closed on invalid storage identity |
| 2 — AWS prerequisites | Apply/verify Terraform-owned application infrastructure | Existing shared networking/EKS dependencies remain separately owned |
| 3 — Argo CD | Validate/reconcile controlled Argo CD deployment and private OCI auth | Bootstrap owner handles ALB scheme once; ownership guards avoid hijacking foreign releases |
| 4 — Shared platform | Namespace/service account/secrets/Fluent Bit/observability prerequisites | No GoldenGate CDC process creation |
| 5 — GoldenGate runtimes | Reconcile selected Helm applications, verify pod/service readiness, register bank CA trustpoints | Preserve `/u02`; resolve registered Service Manager identity; idempotent CA import |
| 6 — Monitor & acceptance | Reconcile passive monitor and health state; verify accepted deployment inventory | Passive process health, not inferred replicated transaction success |

The action defaults to **`validate`**. `deploy` is explicitly selected and approval-governed; a blank `deployment_id` selects environment-wide runtimes. A separate `efs-access-point-cleanup` action exists for narrowly authorized DEV maintenance and is not a standard deploy or disaster-recovery action.

**Governance review finding:** The reviewed implementation source currently defaults `terraform_governance_override` to **`true`**, despite its description saying normal execution should leave it false. It also supplies a default POC justification string. The corporate run #92 title displays `governance-override=true`. This deviation requires corporate code/approval comparison and change-controlled remediation; it is **not** represented as safe standard policy. Do not retroactively claim a non-override run.

### 8.3 Argo CD ownership and chart credential refresh

DEV Argo CD operates as a **single-replica, non-HA installation**. A dedicated IRSA-enabled in-cluster token refresh CronJob renews private ECR OCI repository credentials for the registered charts (GoldenGate, monitoring, platform and observability chart entries). This **chart repository authentication** is distinct from EKS node image pulls from ECR.

ApplicationSet/Helm-driven reconciliation manages permitted application resources. It must not overwrite opaque GoldenGate process data on persistent EFS; golden configuration changes remain a DBA operational workflow. Reconciliation and “prune” logic require special restrictions around state-bearing resources.

### 8.4 Logical deployment diagram

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-d-artifact-delivery.png — GoldenGate artifact image and chart lifecycle]**

*Figure 5 — Oracle image import, Engineering ECR, GitHub MAIN, Helm OCI publication, Argo CD reconciliation and stateful EKS runtime; functional image/OCI contracts, not individual package-transfer packet capture.*


---

## 9. Security architecture

### 9.1 Trust, identity and telemetry separation

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-i-control-trust-telemetry.png — GoldenGate security controls and operational planes]**

*Figure 6 — Identity/approval, GoldenGate management, persistent state and passive monitoring have separate privileges and operating contracts.*

### 9.2 IAM and IRSA role partitioning

The application Terraform defines separate role modules for:
- **EKS deployment runner:** approved CI/CD operations.
- **Shared GoldenGate runtime service account:** read the approved Secrets Manager objects and KMS decryption needed by the runtime; **no DynamoDB/CloudWatch monitor privileges**.
- **Shared `gg-monitor` service account:** authorized secret lookup, DynamoDB lease/STATE/CONFIG operations, and permitted process metric publication.
- **Argo CD OCI token refresh service account:** limited ECR chart credential acquisition.
- **Fluent Bit platform logging service account:** write only to pre-created GoldenGate runtime/monitor CloudWatch Logs groups.
- **CloudWatch Observability / agent service account:** publish configured EKS/container telemetry into the approved destinations.

Trust policies bind identities to intended Kubernetes service-account subjects. The authoritative grants are IAM role and policy documents, not this overview. Any addition of a runtime engine should inherit the designated shared runtime identity rather than duplicate broad access policies.

### 9.3 Container, namespace and administrative boundaries

GoldenGate runtime workloads live in `goldengate-dev`; passive monitor in `goldengate-monitoring`; Argo CD in `argocd`; observability components use their dedicated namespace and service accounts. Runtime values separate source and target services. Operator access should be limited to approved corporate routes and accounts.

The reviewed POC GoldenGate descriptors configure the main runtime security context with `runAsUser: 0` and `runAsGroup: 0` while disabling privilege escalation. **This is not a fully non-root hardened deployment**. Production readiness should verify vendor image constraints, capabilities, volume permissions, admission standards, seccomp, node isolation and a safe migration to least privilege where supported. Never describe the running chart as “non-root”.

### 9.4 Secrets and certificate chain

The **bank-controlled wildcard TLS secret** and source/target administrator secret references are provisioned or protected by Terraform and mounted into pods through Secrets Store CSI integrations. POC documentation must never show secret payloads, credential stores, key files or screenshots revealing tokens.

Phase 5B registers two named corporate CA trustpoints—`ADCB_ROOTCA` and `ADCB_SUBCA01`—in the GoldenGate Service Manager `truststore` via approved REST APIs. It validates the CSI-mounted chain, resolves the correct runtime registration, compares existing fingerprints, skips verified matches and rejects conflicts. Both CA entries were visible in all four runtime UIs after the environment-wide deploy.

This CA trustpoint lifecycle **does not replace** ALB/ACM TLS configuration or database endpoint certificate checks.

### 9.5 PostgreSQL database TLS and credential alias qualification

The reviewed PostgreSQL Helm chart includes a pinned region-specific RDS CA bundle, read-only ConfigMap mount and fail-closed digest validations. The README documents the strict `sslmode=verify-full` database credential alias pattern, including hostname checking.

However, the original functional CDC proof used a PostgreSQL alias with encryption without strict certificate validation. **Do not claim that mounting the CA bundle automatically upgrades an already configured GoldenGate alias.** A DBA must verify the active `PG_SOURCE_POC` and any other active PostgreSQL credential aliases, demonstrate hostname-validated connection success and record that proof in the security acceptance matrix.

### 9.6 Encryption and compliance facts versus assumptions

| Data / interface | Implemented approach | Remaining review |
| --- | --- | --- |
| GoldenGate HTTPS management | Internal ALB with ACM certificate; runtime HTTPS reverse proxy | Full TLS protocol/cipher and endpoint verification |
| Source→target GoldenGate transport | WebSocket shown in live Distribution/Receiver statistics | Mutual trust, rotation and enforced endpoint identity as applicable |
| Database transport | Engine-specific secure settings; RDS bundle supported for PostgreSQL | Verify active alias configuration and DB encryption/hostname validation |
| Persistent filesystem | EFS mount with TLS and workload-scoped access paths | EFS encryption-at-rest, KMS owner, backup/access-point policy and restoration evidence |
| DynamoDB monitor state | Terraform-managed DynamoDB with configured KMS key references | Actual table policy/backup/PITR, key rotation and access-audit acceptance |
| CloudWatch Logs | Terraform log groups, default 30-day retention | Source code currently sets **no log-group customer-managed KMS key**; confirm compliance / remediation |
| Image trust | Private ECR with approved import path | Actual digest pins, vulnerability scans, Oracle license and release approval documentation |


---

## 10. Data replication and validated flow

### 10.1 Verified architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-c-postgresql-mssql-cdc.png — PostgreSQL to SQL Server GoldenGate CDC flow]**

*Figure 7 — Successfully demonstrated PostgreSQL `defaultdb` → `EPG001` → local encrypted trail `pa` → Distribution `DP_PG_MSSQL_001` → WebSocket → Receiver → remote trail `ra` → `RMS001` → SQL Server `goldengate_poc`.*

### 10.2 Operator-owned CDC components

| Step | Process or setting | Validated observation |
| --- | --- | --- |
| Source database | PostgreSQL `defaultdb.gg_poc.replication_test` | Synthetic test table present |
| Logical decoding prerequisite | PostgreSQL publication `gg_poc_cdc_pub` | Created with INSERT/UPDATE/DELETE publication flags |
| Capture | Extract `EPG001`, source alias `PG_SOURCE_POC`, trail `pa` | RUNNING; captured 1 INSERT, 1 UPDATE, 1 DELETE |
| Distribution | `DP_PG_MSSQL_001` | RUNNING; 3 table-level DML LCRs sent; six total LCRs, not six business changes |
| Transport / Receive | WebSocket Receiver Path `DP_PG_MSSQL_001` | RUNNING; nonzero receive and trail file-write counters |
| Apply | Replicat `RMS001`, alias `MSSQL_DEST_POC`, checkpoint table `gg_poc.gg_checkpoint` | RUNNING; applied 1 INSERT, 1 UPDATE, 1 DELETE |
| Target database | SQL Server `goldengate_poc.gg_poc.replication_test` | Matching insert/update and subsequent absence after delete |
| Passive monitor | `gg-monitor` | Source Extract and Distribution; target Replicat discovered RUNNING |

The first Extract start failed with `OGG-30582` because the PostgreSQL `pgoutput` stream did not have a required publication. An authorized operator created `gg_poc_cdc_pub` and added `TRANLOGOPTIONS STREAMINGOPTIONS (publication_names="gg_poc_cdc_pub";)` to the Extract configuration. The existing slot and persistent trail were preserved, and the resumed Extract ran successfully.

### 10.3 CDC proof at transaction level

| Synthetic operation | Source action | Observed destination |
| --- | --- | --- |
| INSERT | `id=1001`, `amount=1500.00`, `status=NEW` | Exact matching row visible in SQL Server |
| UPDATE | Change `amount=2750.50`, `status=COMPLETED` | Target values updated correctly without target-side DML |
| DELETE | Delete `id=1001` | PostgreSQL and SQL Server each returned zero matching rows |

The Extract and Replicat statistic pages independently reported **1/1/1** for INSERT/UPDATE/DELETE. The source Distribution Path and SQL Server Receiver supplied additional transfer evidence. These are **functional acceptance observations**, not formal transaction-latency, consistency-at-scale or disaster-recovery benchmarks.


### 10.4 Engine-pair expansion

The Oracle→PostgreSQL descriptors are deployed and their CA trustpoints were confirmed, but their Extract/Replicat and end-to-end Oracle→PostgreSQL CDC outcome are not yet proven. Every future engine pair requires separate database prerequisites, process configuration, test cases and evidence; a green EKS runtime deployment is insufficient.

See **08 — PostgreSQL to SQL Server Replication Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) .

---

## 11. Monitoring and telemetry

### 11.1 Monitoring architecture diagram

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-e-security-observability.png — GoldenGate passive monitoring and trust boundaries]**

*Figure 8 — REST process health, DynamoDB state, CloudWatch metrics and Fluent Bit log shipping form independent observability layers.*

### 11.2 Passive GoldenGate monitor

The `monitoring/monitor/` application discovers deployments from the canonical inventory, polls the GoldenGate Service Manager/Admin REST endpoints using approved credentials, and exposes a read-only HTML fleet view. It records DynamoDB lease, process STATE and CONFIG records, applying freshness and leadership safeguards. It cannot legitimately infer a healthy CDC transaction path from a healthy service probe.

For the current monitor values:
- Fleet page refresh: **30 seconds** (`refreshSeconds: 30`).
- Data considered stale after **120 seconds** (`staleAfterSeconds: 120`).
- Discovered process collections: Extracts (`/services/v2/extracts`), Replicats (`/services/v2/replicats`), Distribution Paths (`/services/v2/sources`).
- Receiver Service reachability is probed using the `targets` endpoint, but individual Receiver Paths are **not yet rendered as separate `recvpath` process rows**.

The verified portal showed the PostgreSQL source Extract and Distribution and SQL Server target Replicat RUNNING, with both runtime cards UP/Fresh and no observed process Abends/errors. A **0 seconds / 30-second threshold** row was styled as an alert, so lag classification requires examination and must not be represented as a validated SLO.

### 11.3 Fluent Bit and CloudWatch separation

| Telemetry component | Actual role | Important constraint |
| --- | --- | --- |
| `gg-fluent-bit` DaemonSet | Node-level tail of selected container stdout/stderr logs | No dedicated runtime sidecars; `/u02` GoldenGate file logs **not tailed** by current DaemonSet |
| CloudWatch Logs | Dedicated runtime and monitor log-group destinations | 30-day default retention; no customer-managed KMS key on current log-group resources |
| CloudWatch Observability | EKS/container metrics integration via dedicated service account | Do not claim CPU/memory PromQL charts validated when source queries are not established |
| GoldenGate process metric publisher | Emits custom `GoldenGate/Pipelines` metrics when allowed | Requires **global switch + per-deployment `CONFIG.metricsEnabled=true`** |
| CloudWatch dashboard Terraform | Declares overview widgets for deployment/critical service/heartbeat/lag categories | Widget definition ≠ metric datapoint delivery |
| Alarm/notification pipeline | Candidate future alert routing / operator escalation | Not demonstrated end to end; configuration currently disabled/gated |

The reviewed `envs/dev/cloudwatch_dashboard.tf` contains notes that no process rows had yet been configured; this comment/widget text is now **stale relative to the live 05-Nov CDC evidence** and should be refreshed through a separately reviewed code change. Documentation records the live demonstrated process state without silently updating application code.

### 11.4 Resilience of observability

DynamoDB lease leadership protects shared monitor writes; the monitor remains passive and should fail safe if AWS API access, GoldenGate endpoints or credentials are unavailable. Monitoring availability and GoldenGate runtime availability are distinct failure domains. A failed monitor is an operational visibility incident, not automatic proof that GoldenGate has stopped replicating; conversely, a healthy monitor pod does not prove all sources are up.


---

## 12. Availability, failure domains and recovery posture

### 12.1 POC failure domains

| Domain | Current design | Proof required |
| --- | --- | --- |
| Single GoldenGate runtime pod | StatefulSet reconciliation and readiness/liveness probes | Pod restart with trail/checkpoint continuity and source/target consistency |
| EKS node failure | Workloads schedule on managed infrastructure subject to policies | Controlled node drain/replacement; storage remount and no data loss |
| Runtime persistent storage | Dedicated EFS/PVC, retain and decommission guards | EFS backup, restore and access-control test; directory integrity |
| Argo CD | Single-replica DEV installation | Argo unavailable/recovery scenario, OCI token refresh continuity |
| Passive monitoring | Standalone monitoring deployment with DynamoDB lease state | Restart/lease takeover/staleness and missing-endpoint tests |
| Database / GoldenGate connectivity | TLS/DB role settings and WebSocket path | Network interruption, replay from checkpoints, lag catch-up |
| CloudWatch and alerts | Separate log/metrics components, partial publication gates | Recovery from ingestion failure and proven notification behavior |
| Cross-region / DR | Not established in the DEV POC | Separate DR topology design, licensing and RPO/RTO acceptance |

### 12.2 Recovery principles

Recovery must **first preserve the state that GoldenGate needs to resume**: volume contents, trail positions, checkpoint records, PostgreSQL logical slot/publication state, and database transaction history. Kubernetes rescheduling is not a substitute for GoldenGate-level data correctness checks.

Recommended safe investigation order: assess affected runtime/process and last healthy checkpoint; inspect infrastructure and storage without mutation; verify DB connectivity and slot/trail continuity; establish evidence from GoldenGate reports; only then execute approved restart or rollback steps. A destructive re-provision must never be used to mask a failed restart.

### 12.3 Production readiness limitations

No measured, approved RPO/RTO, throughput, replication latency percentile, failover duration, volume restore objective, operational SLO, multi-AZ anti-affinity guarantee or alert escalation performance is established by the functional CDC screenshots. The manager's success criteria require formal resilience, performance, security and rollback tests; these remain **open acceptance activities**.

---

## 13. Architecture decisions and alternatives

| ADR / decision | Selection and reason | Rejected/retained alternatives and trade-off | Evidence / status |
| --- | --- | --- | --- |
| ADR-01: EKS for POC workloads | Standardize lifecycle and platform controls | VM/host-centric runtime remains production reference | DEV deployment validated |
| ADR-02: Microservices + `singleRuntime` | One runtime identity per StatefulSet; independent onboarding and access | Manager's generic shared-pod/utility-sidecar proposal not adopted | Helm chart verified |
| ADR-03: EFS `/u02` | Persist opaque trails, runtime settings and checkpoint state | `emptyDir` is unsuitable for CDC state | Implemented, recoverability pending |
| ADR-04: Strict no-implicit-decommission | GitOps presence must not delete database replication state | Automatic Terraform/EFS teardown prohibited | Guard code verified |
| ADR-05: GitHub Actions + Argo CD | Separate guarded orchestration from continuous Kubernetes reconciliation | Direct ungoverned `kubectl` rollout avoided for standard runtime lifecycle | Corporate MAIN deployment evidence |
| ADR-06: Private Engineering ECR | Approved vendor image supply and OCI promotion | Routine public image pulls not used | Code/artifact flow implemented |
| ADR-07: AWS Secrets Manager + CSI | Externalize secrets and corporate PKI material | In-Git credentials and unmanaged key files prohibited | Trustpoint UI evidence |
| ADR-08: CA registrar after runtime deployment | Idempotent and fingerprint-checked Service Manager trust setup | Manual one-off CA import alone inadequate for future onboardings | Four-runtime CA acceptance |
| ADR-09: Shared monitor, no runtime sidecars | Passive discovery and shared DynamoDB control; smaller runtime template | Manager's utility/Fluent Bit sidecar sample not adopted | Monitor process UI validated |
| ADR-10: Platform Fluent Bit DaemonSet | Separate container-log transport from vendor runtime | `/u02` file-log ingestion deferred | Implemented; log delivery evidence pending |
| ADR-11: Operator-owned CDC processes | GoldenGate state not safely reconstructible solely from Git | Automatic creation or position reset disallowed | CDC manually configured and verified |
| ADR-12: Explicit acceptance states | Distinguish deployed services, real CDC, metrics and recovery evidence | “All green” inferred from one screenshot rejected | This documentation matrix |


---

## 14. Requirements and evidence traceability

The manager's `GoldenGate_EKS_POC_Extracted_Document.docx` provides goals, scope, success criteria, detailed approach, testing, migration, rollback and final deliverables. The table below preserves that framing while recording the as-built POC position.

| Manager POC success criterion / deliverable | As-built evidence or reference | Result |
| --- | --- | --- |
| EKS and required access/networking | Environment, approved runner, EKS namespace/runtime deployment and private ingress | **Deployed; detailed network sign-off pending** |
| GoldenGate images built/imported, scanned, stored, deployed | Oracle image import workflow and private ECR; successful runtime images | **Deployed; scan/provenance evidence pending** |
| CI/CD via GitHub Actions and GitOps | MAIN six-phase run #92, OCI chart delivery and Argo CD | **Validated deployment** |
| GoldenGate runtime ready and healthy after restart/reschedule | StatefulSet, probes and EFS state | **Design implemented; recovery test pending** |
| Functional source→target replication without unacceptable data loss | PostgreSQL→SQL Server DBeaver SQL and GoldenGate 1/1/1 DML statistics | **Validated basic DML; sustained loss/latency tests pending** |
| Secure namespaces/RBAC/IRSA and approved secrets | Role modules, Secrets Manager/CSI, CA trustpoint screenshots | **Implemented/partly validated; security review pending** |
| Centralized logs, dashboards and alerts | Fluent Bit, CloudWatch Observability and custom monitor | **Monitor validated; log/metrics delivery and alert activation incomplete** |
| Backup, restoration, rollback and recovery | EFS retention/state controls, non-destructive strategy | **Pending** |
| Representative performance, lag and sizing evidence | No approved load benchmark at baseline | **Pending** |
| Operational runbooks, risks, architecture and handover | This page, master overview and operations and readiness chapters | **Documentation in progress** |
| Production recommendation and acceptance | Consolidated gap matrix, approvals and go/no-go criteria | **Pending formal sign-off** |
| Only synthetic data in POC | Synthetic CDC record `id=1001` used for DML tests | **Observed in functional test** |


---

## 15. Risks, gaps and production-readiness dependencies

### 15.1 High-priority open issues

| ID | Issue / architectural impact | Required next action | Status |
| --- | --- | --- | --- |
| GOV-01 | MAIN `terraform_governance_override` is `true` by default in the reviewed source baseline although normal path should not override | Reconcile corporate code and make false-by-default through approved engineering PR; retain authenticated exception evidence | **Review priority** |
| SEC-01 | Runtime containers currently run as UID/GID 0 | Vendor-compatible non-root/capability and admission review; capture decision | **Review priority** |
| SEC-02 | PostgreSQL CA bundle exists, but active credential alias `verify-full` not independently verified | DBA test active alias hostname and certificate validation | **Open** |
| SEC-03 | Runtime/monitor log groups currently default to 30 days and no customer-managed KMS key | Validate against bank log retention/encryption controls | **Open** |
| LOG-01 | `/u02` GoldenGate application file logs are not collected by shared Fluent Bit | Decide approved file-log ingest design; do not claim implemented | **Open** |
| MON-01 | Receiver Path inventory not shown as process rows | Extend passive `/services/v2/targets` discovery and test | **Open** |
| MON-02 | 0 s process lag rendered with alert styling | Verify lag classification/threshold and freshness contract | **Open** |
| OBS-01 | CloudWatch telemetry/alarms lack full current end-to-end proof | Capture real log groups, metrics and route delivery or document disabled design | **Open** |
| RES-01 | EFS recovery / pod rescheduling / backup/restore tests incomplete | Author controlled state-preserving test plan and measure recovery | **Open** |
| PER-01 | No accepted load/throughput/latency benchmark | Define synthetic workload and measure lag/resources under sustained load | **Open** |
| CDC-02 | Oracle→PostgreSQL runtimes exist without end-to-end CDC evidence | Configure and independently test with synthetic transactions | **Open** |
| OPS-01 | Named on-call, RACI, change approvals, rollback owners not confirmed | Assign accountabilities and review runbooks/SLAs | **Open** |
| ART-01 | License, image scan, container digest and artifact promotion audit evidence not attached | Add approved vendor/CI/ECR provenance package | **Open** |

### 15.2 Production acceptance decision

A production recommendation requires more than a successful POC workflow. At minimum: threat model and role audit, image/software licensing review, network and PKI sign-off, backup/restore and failover exercises, CDC consistency and lag benchmarks, monitoring/alert delivery demonstrations, access/secret rotation, operating runbooks and a formal go/no-go decision. This document does **not** make that decision on behalf of ADCB.

---

## 16. Sources, diagrams, reviews and change log

### 16.1 Source-of-truth hierarchy

1. **Deployed-state evidence:** corporate workflow logs and approvals, actual AWS/Kubernetes/Argo pages, GoldenGate UI and database outcomes; time-stamped and sanitized.
2. **Current implementation:** reviewed corporate-approved code; the linked reviewed implementation code is a convenient code-review source, not guaranteed corporate SHA parity.
3. **Project requirements:** manager's extracted POC document for goals, risks, testing and deliverables.
4. **Reference diagrams:** manager's current state, illustrative Oracle→PostgreSQL proposal and AWS target drawing; may contain components not implemented.
5. **Reference code ZIP:** screenshot reconstruction of a proposed design, **not** authoritative as-built code or evidence of deployed sidecars/alerter/Kafka.

### 16.2 Diagram register

| Figure | Repository image | Basis / required review |
| --- | --- | --- |
| 1 — Existing 19c state | **`diagram-a-current-state.svg`** (Confluence link target: `assets/diagrams/diagram-a-current-state.svg`; link after page creation) | Manager's reference PROD/DR; confirm approved original |
| 2 — EKS ecosystem | **`diagram-b-aws-eks-as-built.svg`** (Confluence link target: `assets/diagrams/diagram-b-aws-eks-as-built.svg`; link after page creation) | As-built repo and POC topology; network-detail sign-off |
| 3 — AWS trust zones | **`diagram-g-account-boundaries.svg`** (Confluence link target: `assets/diagrams/diagram-g-account-boundaries.svg`; link after page creation) | Engineering/workload/central network ownership; enterprise network sign-off |
| 4 — Runtime + EFS | **`diagram-h-runtime-persistence.svg`** (Confluence link target: `assets/diagrams/diagram-h-runtime-persistence.svg`; link after page creation) | Helm/runtime/EFS source; state lifecycle approval |
| 5 — Delivery lifecycle | **`diagram-d-artifact-delivery.svg`** (Confluence link target: `assets/diagrams/diagram-d-artifact-delivery.svg`; link after page creation) | MAIN and image/artifact delivery; CI/CD approval |
| 6 — Security/control planes | **`diagram-i-control-trust-telemetry.svg`** (Confluence link target: `assets/diagrams/diagram-i-control-trust-telemetry.svg`; link after page creation) | IAM/IRSA/CSI/monitoring source; security review |
| 7 — Verified CDC | **`diagram-c-postgresql-mssql-cdc.svg`** (Confluence link target: `assets/diagrams/diagram-c-postgresql-mssql-cdc.svg`; link after page creation) | Real source/target process and DML screenshots |
| 8 — Passive observability | **`diagram-e-security-observability.svg`** (Confluence link target: `assets/diagrams/diagram-e-security-observability.svg`; link after page creation) | Collector/Fluent Bit/CloudWatch code, with limitation notes |

The diagrams describe the application architecture without embedding live credentials or a full corporate network inventory.

### 16.3 Key implementation references

| Domain | Repo source |
| --- | --- |
| Environment and canonical registry | `envs/dev/environment.yaml`, `envs/dev/pipelines/`, `automation/goldengate-deployment-model.py` |
| MAIN orchestration | `.github/workflows/00-main-goldengate-orchestrator.yaml` |
| AWS Terraform/roles | `envs/dev/iam.tf`, `envs/dev/efs.tf`, `envs/dev/dynamodb.tf`, `envs/dev/secret.tf`, `envs/dev/cloudwatch*.tf` |
| Runtime template | `helm/goldengate/templates/runtime-statefulset.yaml`, `runtime-ingress.yaml`, `runtime-secretproviderclass.yaml` |
| Identity and CA trust | `helm/goldengate/files/goldengate-identity/`, `automation/phases/phase5/ca_trust.py` |
| Argo CD | `envs/dev/argocd/values.yaml`, `helm/argocd/`, `automation/phases/phase3/` |
| Shared platform | `helm/goldengate-platform/templates/fluent-bit-*.yaml`, `automation/phases/phase4/` |
| Monitor | `monitoring/monitor/collector.py`, `envs/dev/goldengate-monitor/values.yaml`, `helm/goldengate-monitor/` |
| Acceptance | `automation/phases/phase6/`, `envs/dev/cloudwatch_dashboard.tf` |
| Approved image sync | `.github/workflows/91-ops-ecr-image-sync.yaml` |

### 16.4 Validation evidence

The deployment record and architecture screenshots are maintained as a separate evidence set. The functional PostgreSQL-to-SQL Server validation includes genuine Extract, Distribution, Receiver, Replicat and monitoring captures; see **Chapter 08** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) and the **evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). The diagrams in this chapter are technical illustrations and do not substitute for approved operational screenshots.

Corporate approvals, complete CloudWatch notification delivery and controlled recovery results remain outside the currently demonstrated POC scope.

### 16.5 Related documentation

- **00 — Architecture and Implementation Overview** (Confluence link target: `00-overview.md`; link after page creation)
- **02 — Phase 1 Deployment Model & Validation** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) 
- **03 — Phase 2 AWS Infrastructure & Prerequisites** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) 
- **04 — Phase 3 Argo CD & GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) 
- **05 — Phase 4 Platform, Security & Observability** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) 
- **06 — Phase 5 GoldenGate Runtime Deployment** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) 
- **07 — Phase 6 Monitoring & Final Acceptance** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) 
- **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) 
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 

### 16.6 Review and change record

| Version | Date | Change | Review status |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Initial detailed as-built architecture, technical boundaries, eight embedded diagrams, risk/requirement mapping | Technical review pending |

**Required reviewers before Confluence publication:** Cloud/EKS engineering, DevSecOps, GoldenGate DBA, network/shared services, information security/PKI, observability operations and POC owner. Record each actual approval rather than inserting invented sign-offs.

---

*This page supplements the concise parent overview and is intended to remain a living architecture record. Update the reviewed code commit, diagrams, acceptance state and risk ledger whenever the underlying implementation changes.*


