# 10 — POC Results & Production Readiness

> **Oracle GoldenGate on Amazon EKS — Final POC Assessment and Production Gap Analysis**  
> A decision-oriented record of actual implementation, verified functional outcomes, manager-defined success criteria, residual risk, and the evidence required before a production transition.

**Document details**

- **Document ID** — GG-EKS-POC-RESULTS-001
- **Version / assessment date** — **1.0 — 06 November 2026**
- **Assessment decision** — **DEV POC achieved a validated functional CDC milestone; NOT READY for production cutover**
- **Review status** — **Engineering assessment draft — project sponsor, GoldenGate DBA, platform, InfoSec and change authority sign-off pending**
- **Environment** — DEV POC; AWS `eu-west-1`; EKS `gg-poc-dev`
- **Implementation source** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; each deployment revision is traceable through its corporate workflow run
- **Original POC requirements** — Manager-provided `GoldenGate_EKS_POC_Extracted_Document.docx`, sections 1–13, including success criteria, testing, rollback and deliverables
- **Architecture references** — Three supplied manager diagrams: legacy 19c PROD/DR, conceptual GoldenGate pod, AWS multi-account target; manager's example-code ZIP is reference-only
- **Deployment evidence** — Corporate MAIN workflow **#92** (05-Nov-2026), six top-level phases reported successful; exact corporate run URL/source SHA and granular job logs require attachment
- **Functional evidence** — PostgreSQL → SQL Server source-only synthetic record `id=1001` INSERT → UPDATE → DELETE; target row parity; GoldenGate process statistics
- **Scope of recommendation** — **Controlled DEV POC continuation / production-readiness work only; no live customer data or approved production migration**
- **Related chapters** — **00 Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) · **02 Phase 1** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) · **03 Phase 2** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) · **04 Phase 3** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) · **05 Phase 4** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) · **06 Phase 5** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) · **07 Phase 6** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) · **08 CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) · **09 Operations** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation)


**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Evidence register and original screenshot checklist** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Use actual approved environment screenshots where they establish live behavior, not generated illustrations.

**Evidence correction (06-Nov-2026):** The actual GoldenGate Receiver statistics image `image(20261105-171713).png` reports **Transfer Protocol: WS**, while source Distribution statistics are separately shown in `image(20261105-171443).png`. Port 443 alone does not prove WSS/TLS end-to-end. Treat the observed transport as **WebSocket (WS in the Receiver UI)** and require network/PKI verification of TLS termination and certificate validation. Original screenshots are held in the current project files, but **not yet committed or approved for GitHub/Confluence publication**.

## Executive decision

**The POC has demonstrated that an AWS EKS-based GoldenGate Microservices environment can be deployed through the reviewed GitHub Actions/Argo CD implementation and that one synthetic PostgreSQL → Microsoft SQL Server data-change sequence was replicated successfully.** The test captured one INSERT, one UPDATE and one DELETE at the source, with corresponding target states and GoldenGate Extract/Replicat table statistics of **1 / 1 / 1**, with zero reported discards/conflicts.

**The POC has not satisfied all of the manager's production-aligned success criteria.** The current evidence does **not** establish successful node drain or rescheduling recovery, a tested EFS/GoldenGate restore, quantified RPO/RTO or acceptable lag under representative load, active end-to-end notification delivery, complete image-scan/PKI/compliance sign-off, or a production cutover/rollback drill. A second Oracle → PostgreSQL runtime pair exists, but its end-to-end CDC correctness is not demonstrated.

**Recommendation: CONTINUE THE CONTROLLED DEV POC AND HARDEN THE PLATFORM; DO NOT AUTHORIZE PRODUCTION CUTOVER YET.** Production GO must be a separate formal, evidence-gated decision by the bank's accountable owners. No claim is made that the existing GoldenGate 19c production/DR estate was replaced or changed by this POC.

---

## 1. Purpose, scope and reading guidance

### 1.1 Purpose

This document answers four practical management and engineering questions:

1. **What did the POC build and what was actually tested?**
2. **Which requirements from the original manager-approved plan are complete, partially met or not yet demonstrated?**
3. **What are the material technical, security, operational and governance blockers to production?**
4. **What evidence and owner approvals must exist before a bank-approved production GO/NO-GO?**

The document is not a production deployment request, approval, change record or disaster-recovery runbook. It is a review baseline that should be updated when independent test evidence becomes available.

### 1.2 Scope boundaries

| In scope | Excluded / unproven |
| --- | --- |
| GoldenGate Microservices POC on EKS with private AWS dependencies | Enterprise-wide DR redesign or the production 19c estate migration |
| Four declared runtimes across two logical pipelines | Automatic DBA creation of Extracts, Replicats, credential aliases or database objects |
| Folder-driven deployment, Terraform prerequisites, Argo CD, EFS, CSI, logging and monitor | Rebuilding the enterprise VPC/EKS foundation through the GoldenGate application repository |
| One recorded synthetic PostgreSQL→SQL Server functional CDC result | Generalized exactly-once/recovery guarantee or broad datatype/DDL certification |
| Security implementation controls and documented gaps | Completed formal bank InfoSec/PKI approval |
| Recovery design, safeguards and proposed verification | A completed pod restart, failover, EFS restore or production rollback exercise |

**Infrastructure source qualification:** The mirrored `Infra-repo/` files include an explicitly reconstructed EKS module with an unverified/missing input. The Cloud Factory infrastructure described there must be independently reviewed against corporate Terraform and current AWS state before infrastructure-level production acceptance.

The manager's plan disallows production/customer data in the POC. The documented transaction uses a synthetic test ID and customer value only.

### 1.3 Evidence classification

| Evidence category | Meaning | Appropriate wording |
| --- | --- | --- |
| **Implemented in reviewed source** | Code, Helm, Terraform or workflow declares the functionality | “Implemented in repository”; do not infer successful live use |
| **Deployment demonstrated** | Approved run log/UI shows resources reconciled and healthy | “Deployed/observed on DEV”; retain the exact run and revision |
| **Functionally validated** | Source and destination observations verify an operation with recorded test data | “Passed the stated test scenario”; do not generalize |
| **Designed / reference-only** | Appears in the manager's conceptual architecture or example ZIP | “Proposed / reference architecture”; not as-built |
| **Pending or unverified** | No accepted test/screenshot/log/sign-off supports success | “Not yet demonstrated”; do not mark PASS |
| **Blocked** | Material control not satisfied for requested production use | “Production NO-GO until the acceptance gate closes” |

**Terminology:** “canonical” means the single authoritative configuration source. “GO” is explicit authorized approval after all mandatory gates; “conditional GO” in this report means **continuing POC work**, not permission for production traffic. RPO is recovery point objective (maximum acceptable loss), RTO is recovery time objective (maximum acceptable outage), and “rollback” is restoring an approved prior operating state with data integrity verified—not merely reverting a Helm image.

---

## 2. Architecture and POC delivery baseline

### 2.1 As-built summary

| Layer | Delivered baseline | Evidence boundary |
| --- | --- | --- |
| Existing enterprise AWS foundation | Private EKS `gg-poc-dev` in `eu-west-1`, corporate identity/network dependencies | Referenced/reused by this application POC; no claim this app repository provisioned underlying EKS/VPC |
| Deployment model | `envs/dev/environment.yaml` plus runtime descriptors under `envs/dev/pipelines/` | Phase 1 validations and source review |
| Terraform prerequisites | Scoped IAM/IRSA, managed EFS, Secrets Manager identities, DynamoDB, CloudWatch log groups/dashboard | Phase 2 code and corporate workflow; final live resource screenshots pending |
| GitOps platform | Argo CD installed from private Helm OCI chart and ECR token-sync CronJob; internal ALB ingress | Phase 3 source/deployment chain |
| Shared platform | `gg-runtime-sa`, Fluent Bit DaemonSet and OTel Container Insights metrics-only deployment | Phase 4 source/deployment; actual log/metric delivery proof separate |
| GoldenGate workloads | Four engine-specific runtime StatefulSets, one vendor main container + one init container each | Phase 5, private images and EFS-backed `/u02` |
| Registered identity / PKI | Persisted Service Manager deployment resolver; enterprise `ADCB_ROOTCA`/`ADCB_SUBCA01` trustpoints | CA presence observed for four runtimes; independent root fingerprint/DB alias verification pending |
| GoldenGate monitoring | Passive `gg-monitor`, REST discovery, lease-fenced DynamoDB records, operator portal | Phase 6; no automatic replication control or alert delivery implied |
| Functional CDC | PostgreSQL source to SQL Server target using Extract/Distribution/Receiver/Replicat | One controlled synthetic record sequence passed |
| Production operating capability | Proposed runbooks and decision gates in Chapters 09–10 | Not yet formally accepted/tested as production procedures |

### 2.2 The four runtime descriptors

| Logical pipeline | Runtime ID | Role | CDC status |
| --- | --- | --- | --- |
| `repltest-pg-to-mssql-001` | `gg-postgresql-repltest-001` | PostgreSQL source | **Observed functional CDC** |
| `repltest-pg-to-mssql-001` | `gg-mssql-repltest-001` | SQL Server target | **Observed functional CDC** |
| `repltest-ora-to-pg-002` | `gg-oracle-repltest-002` | Oracle source | Runtime deployed; **CDC not validated** |
| `repltest-ora-to-pg-002` | `gg-postgresql-repltest-002` | PostgreSQL target | Runtime deployed; **CDC not validated** |

GoldenGate runtime image version in the reviewed descriptors is `23.26.3.0.6`. Each runtime is declared individually and retains its own EFS state; this does not mean all database connections/Extracts/Replicats are configured by the deployment pipeline.

### 2.3 Reference design versus actual delivery

The manager's conceptual GoldenGate pod diagram includes a utility sidecar, Fluent Bit sidecar, separate active alerter and a Kafka/DAA-style downstream path. The implemented DEV POC instead has **one GoldenGate main container and one preparation init container**, **shared node-level Fluent Bit DaemonSet**, **separate passive monitor**, and controlled, gated custom metrics. No `gg-alerter` or Kafka replication path is proven as deployed.

The manager's legacy Oracle 19c PROD/DR diagram remains a **reference for migration and fallback planning**, not evidence that the POC cut over production data.

---

## 3. POC evidence ladder

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-e10-poc-evidence-ladder.png — Evidence level from deployment through functional CDC to production gaps]**

*Figure 1 — Deployment evidence, a functional single-record CDC test, and production resilience/compliance acceptance are distinct levels.*

### 3.1 What was actually achieved

- The six-phase MAIN execution was reported successful on **05-Nov-2026** (run **#92**). The exact corporate workflow URL/commit, phase-level logs and approver records still need to be attached to this documentation.
- All four runtime descriptors were used for a DEV POC topology across the two named logical pipelines, with private images, Argo CD desired state and protected runtime persistence.
- Bank CA trustpoint labels `ADCB_ROOTCA` and `ADCB_SUBCA01` were observed in all four GoldenGate Service Manager UIs in the earlier POC evidence.
- The PostgreSQL→SQL Server path carried a controlled source-only INSERT, UPDATE, DELETE sequence through Extract `EPG001`, local trail `pa`, WebSocket Distribution/Receiver Path `DP_PG_MSSQL_001`, remote trail `ra` and Replicat `RMS001`.
- The SQL Server target row was independently observed after INSERT and UPDATE, and both source and target reported **zero test rows after DELETE**.
- The recorded Extract and Replicat statistics for the test showed **one of each DML type**, with zero reported discards/conflicts. Distribution reported **six total LCRs** and **three table-level DML LCRs**; six total LCRs must not be described as six business transactions.
- Platform and monitor code supports active-runtime acceptance, lease/fenced state, scoped metrics publication and dedicated logging. Presence of these controls alone does not establish successful metric ingestion, alarms, recovery or CDC guarantees.

### 3.2 Do not overstate test scope

A single synthetic record demonstrating all three DML operations is an important functional milestone. It is **not** equivalent to testing bulk workloads, DDL, schema drift, concurrency, data-type conversions, exactly-once replay across failure, GoldenGate software upgrade or sustained replication lag under realistic traffic.

The GoldenGate monitoring Phase 6E contract can pass with an **empty process list** before DBA configuration. Therefore the separate Chapter 08 source/target SQL record is necessary for a valid CDC claim.

---

## 4. Manager success criteria — final assessment

The following matrix preserves the manager's **Section 4 “Success Criteria”** wording and separates *implemented controls* from *actual acceptance tests*.

| Manager's success criterion | Observed evidence | Assessment | Required closure |
| --- | --- | --- | --- |
| **EKS cluster provisioned with node groups, networking and access controls** | Existing corporate EKS, private network and OIDC/role contract were used successfully in DEV | **Partially demonstrated in POC scope** — operational cluster used, but this application repository did not provision/accept the base EKS/VPC itself | Enterprise EKS/network/IAM architecture approval and owner-supplied as-built baseline |
| **GoldenGate container images built, scanned, stored and deployed** | Approved vendor-image synchronization path, private ECR image references, four GG runtime deployments | **Partial** — private image use/deploy evident; formal image scans, SBOM, licensing and provenance approvals not attached | Security/supply-chain evidence per image digest; supported Oracle license and release acceptance |
| **GoldenGate services healthy after restart or pod rescheduling** | StatefulSet, EFS/PVC/identity logic and health probes implemented | **Not yet validated under a controlled restart/rescheduling test** | Node drain/pod recreation with same PVC/EFS, registered state, process health and data parity |
| **Replication tests without data loss or unacceptable latency** | Synthetic PG→MSSQL INSERT/UPDATE/DELETE, target parity, 1/1/1 stats and zero discards | **Functional test PASSED, criterion only PARTIAL** — one test does not establish quantified loss/lag threshold | Broader test dataset, load/lag SLA, failure replay, Oracle→PG CDC proof |
| **Monitoring dashboards, logs and alerts provide adequate visibility** | Monitor portal/REST/DynamoDB, Fluent Bit and OTel charts, CloudWatch dashboards/metric code | **Partial** — actual post-fix log delivery, custom metric datapoints, alarms/SNS/on-call not fully proven | Actual CloudWatch observations, alarm transition and recipient acknowledgment |
| **Rollback and recovery steps tested and documented** | Chapter 09 diagnostic procedures, EFS/PVC guardrails and versioned GitOps artifacts | **Not met as a tested operational criterion** — recovery/failover/restore/rollback not accepted | Approved, rehearsed runbooks with backup/restore, trail/checkpoint consistency, RPO/RTO measurements |

**Decision on the manager's complete success-criteria set: NOT FULLY MET.** The specific functional CDC milestone has passed, but the complete production-aligned POC acceptance cannot be marked fully successful until the open tests and approvals are provided.

---

## 5. Manager test plan — validation coverage

The manager's **Section 10 “Testing & Validation”** defines seven workstreams. This table reports the actual evidence and the smallest defensible conclusion for each.

| Test workstream | Evidence currently available | Status |
| --- | --- | --- |
| **Functional testing** — Extract, trail, Distribution, Receiver, Replicat | PG→MSSQL EPG001/DP_PG_MSSQL_001/RMS001 Running; target DML parity | **PASS for one synthetic pipeline/scenario** |
| **Connectivity** — DB/DNS/ports/firewall/services | Functional PG/MSSQL transport and management routes observed; enterprise private networking implemented | **Partial**; formal approved port/firewall matrix and negative network tests pending |
| **Data validation** — row count/sample/transactions/lag | ID1001 INSERT/UPDATE/DELETE and target compare; some UI lag snapshots | **Partial**; no sustained lag/volume threshold |
| **Resilience** — pod restart/node drain/persistent state | EFS/PVC protection and startup identity resolver in code | **Not tested to manager's criterion** |
| **Performance** — throughput/CPU/memory/I/O/lag | Infrastructure metrics design and isolated GG process counters | **No representative load test accepted** |
| **Security** — RBAC/secrets/scans/restrictions/audit | OIDC/IRSA, CSI, CA trustpoints, internal ALB and private artifacts | **Partial**; formal scan/PKI/CMK/root-UID/network and audit sign-off outstanding |
| **Operations** — dashboard/alerts/backup/restore/rollback | Passive monitor and draft operating runbook; GitOps state guards | **Partial**; actual notification, backup restore and rollback rehearsal outstanding |

### 5.1 Quantitative results — only verified values

| Metric / observation | Recorded value | Interpretation |
| --- | --- | --- |
| Corporate MAIN top-level phases | **6 successful** (run #92, 05-Nov-2026) | Workflow milestone; preserve exact run logs |
| Declared GoldenGate runtimes | **4** | Two logical pipelines; not four CDC-validated DB roles |
| Logical POC pipelines | **2** | Only PG→MSSQL CDC validated |
| Synthetic target parity | **INSERT / UPDATE / DELETE each matched** | Source-only changes observed at SQL Server |
| Source Extract table DML | **1 / 1 / 1** | Insert/update/delete capture |
| Target Replicat table DML | **1 / 1 / 1** | Insert/update/delete apply |
| Process discards/conflicts | **0 reported** | During recorded test evidence |
| Distribution LCR total | **6 read / 6 sent** | Includes other record categories; not six DML |
| Distribution table DML LCR | **3 read / 3 sent** | Corresponds to three DML operations |
| Post-DELETE source/target count | **0 / 0** | Successful final data parity |
| GoldenGate bank CA labels | **2 across 4 runtimes** | Trustpoints present; not complete DB TLS review |
| Representative throughput (transactions/sec) | **Not measured/accepted** | Must not invent |
| Sustained end-to-end lag p95/p99 | **Not measured/accepted** | A 0-second path snapshot is insufficient |
| Recovery time (RTO) / loss (RPO) | **Not measured/accepted** | No controlled restore/failover test |
| SNS/on-call delivery rate and delay | **Not measured/accepted** | Notification path not proven |

---

## 6. Manager deliverables register

The manager's **Section 13 “Deliverables”** lists nine tangible outputs. A deliverable can be **drafted** while still requiring review or live evidence.

| Manager deliverable | Artifact / source | Current completeness |
| --- | --- | --- |
| POC architecture and implementation document | **00 Overview** (Confluence link target: `00-overview.md`; link after page creation), **01 Detailed Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation), Phases 1–6 | **Draft delivered; architecture sign-off pending** |
| EKS infrastructure-as-code or deployment scripts | Terraform prerequisites, validated canonical model, MAIN workflows | **Delivered for application prerequisites; base EKS/VPC externally owned** |
| GoldenGate container image build process | `91-ops-ecr-image-sync.yaml` / private ECR image delivery | **Reference process implemented; source license/scan approval pending** |
| Kubernetes manifests/Helm/GitOps repository structure | `helm/goldengate`, `helm/goldengate-platform`, monitor chart and Argo CD Apps/ApplicationSets | **Delivered in source and DEV deployment model** |
| Configured GoldenGate POC deployment on EKS | Four runtime descriptors; deployed runtime fleet; PG/MSSQL configured processes | **Delivered for DEV; only one CDC pipeline functionally demonstrated** |
| Monitoring dashboards and alert definitions | Monitor portal, CloudWatch dashboard, process metric contract, alert-table seeds | **Partial; live metric/alert delivery and true notification path pending** |
| Testing evidence and validation report | **08 CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation), this assessment | **Draft delivered; original screenshots/raw run/DBA sign-off pending** |
| Rollback and operations runbook | **09 Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) | **Diagnostic draft delivered; restoration/rollback steps untested** |
| Final recommendation and production-readiness gaps | **This Chapter 10** | **Engineering recommendation documented; formal owner approval pending** |

### 6.1 Documentation set completeness

The following chapters are present in the documentation repository:

| Chapter | Document | Scope |
| --- | --- | --- |
| 00 | **Solution Overview** (Confluence link target: `00-overview.md`; link after page creation) | Executive scope and six-phase implementation |
| 01 | **Detailed Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) | AWS accounts/network, runtime design, security and evidence |
| 02 | **Phase 1 Deployment Model** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) | Canonical descriptors, selection, guards |
| 03 | **Phase 2 AWS Infrastructure** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) | Terraform, IAM/IRSA, EFS, secrets, monitoring prerequisites |
| 04 | **Phase 3 Argo CD** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) | GitOps control plane and private OCI |
| 05 | **Phase 4 Platform** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) | Shared IAM, logging, OTel and shared secrets |
| 06 | **Phase 5 Runtime** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) | GoldenGate StatefulSet/EFS/CSI/CA lifecycle |
| 07 | **Phase 6 Monitor** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) | Passive REST monitor, DynamoDB and final automated gate |
| 08 | **CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) | Recorded source-only DML and target parity |
| 09 | **Operations** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) | Incident triage, state protection and proposed recovery tests |
| 10 | **This chapter** | Management assessment and evidence-gated production recommendation |

**Documentation written ≠ operational readiness.** Formal RACI, incident/severity SLAs, CRQ approval and tested recovery results must be supplied by the bank's accountable teams.

---

## 7. Architecture decision and production recommendation

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-f10-readiness-decision.png — Evidence-gated production readiness decision]**

*Figure 2 — Current production recommendation is NO-GO, while controlled DEV POC hardening may proceed. A future production GO requires all exit gates and formal authorization.*

### 7.1 Decisions

| Decision scope | Recommendation | Basis |
| --- | --- | --- |
| **Complete technical POC work and further DEV testing** | **CONTINUE** | Deployed platform and one successful functional replication path justify additional hardening/testing |
| **Claim all original manager success criteria met** | **NOT YET** | Restart, resilience, backup/rollback, alerts and performance acceptance incomplete |
| **Move production traffic or replace legacy 19c GoldenGate** | **NO-GO** | No production cutover/rollback, RPO/RTO, representative load or security/compliance approval |
| **Use solution as a baseline for future architecture review** | **CONDITIONAL YES** | Requires explicit review of as-built deviations, security and enterprise platform dependencies |
| **Retire legacy GoldenGate/DR estate** | **NOT AUTHORIZED** | Legacy services remain the control/fallback until independent migration sign-off |

### 7.2 What a future GO would mean

A production GO must include **all of the following**, with exact evidence links and accountable approvals:

1. Architecture/security/network approval of deployment patterns, identities, dependencies and ownership boundaries.
2. Approved vendor GoldenGate image provenance, scanning, licensing, patch support and private ECR artifact promotion.
3. Non-production restart/node-drain, trail/checkpoint and EFS/PVC preservation tests with explicit result.
4. Proven EFS/GoldenGate backup and restore to a known-good, verified database state.
5. Complete CDC coverage for every production-intended topology, with meaningful source/target comparison and representative workload performance/lag thresholds.
6. Tested alarm/SNS/on-call escalation and real CloudWatch log/metric delivery with agreed retention/CMK policy.
7. Security hardening and PKI review, including actual DB hostname-verified TLS aliases, non-root/vendor exceptions, SSO/RBAC, secrets rotation and IAM least privilege.
8. Formal production change request, rollback decision points, retained legacy GoldenGate coverage, measured RPO/RTO, owner RACI and signed runbooks.
9. Corporate pipeline governance corrected/approved, repeatable artifact provenance and immutable deployment/approval evidence.

A future reviewer should not close a gate based only on an existing Terraform resource, Helm chart, dashboard definition or successful deployment job.

---

## 8. Production blockers and remediation decisions

### 8.1 Security and governance

| ID | Finding / source | Risk and production effect | Owner role / required evidence |
| --- | --- | --- | --- |
| **GOV-01 — High** | MAIN `terraform_governance_override` defaults **`true`** in reviewed workflow, despite normal-use description suggesting false | Weakens normal governance intent; successful POC with override not ordinary approved Terraform gate | DevSecOps / change authority: approved PR/default correction or documented bank exception; dry-run and approval test |
| **SEC-01 — High** | GoldenGate vendor main/init runtime uses UID/GID **0** in POC | Root security hardening/vendor compatibility/Pod Security exceptions require review | EKS + InfoSec + Oracle vendor SME: approved exception or proven non-root runtime |
| **SEC-02 — High** | GoldenGate runtime CA imported via CSI bank CA chain; no independently recorded approved root fingerprint | Trust anchor approval and renewal/replacement safety incomplete | PKI/InfoSec: out-of-band fingerprint, expiry/rotation and signed exception record |
| **SEC-03 — High** | PostgreSQL RDS CA bundle mounted, but live GoldenGate DB alias `sslmode=verify-full` not proven | Potential encrypted-but-unverified server identity | DBA + PKI: evidence of live alias, hostname/CA verification and negative hostname test |
| **SEC-04 — High** | CloudWatch runtime/monitor logs default **30-day retention**, without explicit `kms_key_id` in Terraform | Bank retention/CMK compliance may not be satisfied | Logging/InfoSec: approved retention/encryption/CMK configuration and verification |
| **SEC-05 — High** | Vendor image ECR digest and runtime deployment confirmed; no formal scan/SBOM/license attestation attached | Supply-chain and licensing audit incomplete | GoldenGate/vendor + security: image digest, scan, patch, SBOM and license evidence |
| **SEC-06 — Medium** | Argo CD DEV uses single-replica/Redis non-HA, Dex disabled/admin enabled | Not production authentication/availability design | GitOps/InfoSec: HA and enterprise SSO/MFA/RBAC review |

### 8.2 Reliability, data integrity and recovery

| ID | Finding | Owner / closure requirement |
| --- | --- | --- |
| **RES-01 — Critical** | No controlled pod restart/node reschedule evidence proving GoldenGate continuous recovery | EKS/GoldenGate DBA: approved drill with same PVC UID, Service Manager registration, trails and source/target parity |
| **RES-02 — Critical** | No accepted backup/restore/replay drill or recovery document with DB consistency proof | Storage/DBA: actual EFS backup/restore and trail/checkpoint recovery evidence |
| **RES-03 — Critical** | RPO/RTO and rollback decision windows have not been measured/approved | Project ops/DBA: design targets, timed drills and signed RTO/RPO outcome |
| **CDC-01 — High** | Only one synthetic table/row with three DML types was validated | DBA/app owner: multi-row, concurrency, data types, NULLs, mappings, failure replay |
| **CDC-02 — High** | Oracle→PostgreSQL runtime pair deployed, CDC not proven | Oracle/PostgreSQL DBA: separate Extract/Replicat/SQL parity validation |
| **PERF-01 — High** | No representative throughput, sustained lag, latency or CPU/IO workload benchmark | DBA/performance team: approved SLAs, load profile, time-series and error counts |
| **NET-01 — High** | Enterprise firewall/DNS/TLS reachability proved for tested path but no full failure/restriction test matrix | Network/security: approved diagrams, deny/allow verification, failure isolation |

### 8.3 Monitoring and documentation

| ID | Finding | Owner / closure requirement |
| --- | --- | --- |
| **OBS-01 — High** | No independently accepted end-to-end SNS/email/on-call notification test | Observability/operations: real alarm transition, recipient acknowledgment, missing-data policy |
| **OBS-02 — High** | Monitor publishes `GoldenGate/Pipelines` metrics only when **global AND per-runtime** flags are literal true; Terraform seeds per-runtime false | Monitor/CloudWatch team: current CONFIG, deployed global flag and actual datapoints |
| **OBS-03 — Medium** | Fluent Bit older metadata filter dropped 1,032 records; corrected namespace input code present, but post-fix ingestion evidence absent | Platform/logging: actual CloudWatch runtime/monitor records and loss/queue alert tests |
| **OBS-04 — Medium** | Node-level Fluent Bit tails container stdout/stderr, not GoldenGate persisted `/u02` report/error files | Logging + DBA: approve file-log collection or a documented alternate report-retention method |
| **OBS-05 — Medium** | Passive monitor probes Receiver service but does not inventory named Receiver Paths as process records | Monitor engineering: REST Receiver Path inventory and acceptance tests |
| **DOC-01 — Medium** | `envs/dev/cloudwatch_dashboard.tf` still states **Extract/Replicat are not configured** despite later verified CDC | CloudWatch dashboard owner: update stale dashboard text/widgets after current process/metric verification |
| **DOC-02 — High** | Original CDC screenshots 20–28, corporate run #92 detailed evidence and bank approvals not attached to this docs repo | Project evidence owner: sanitized original attachments, actual timestamps and source/run revision |
| **DOC-03 — Medium** | Manager's conceptual sidecars/alerter/Kafka differ from actual architecture | Architecture owner: review and formally accept as-built deviations |

**Severity labels** in this report indicate engineering prioritization, **not ADCB's approved incident-management severity definitions**. Production-cutover blocking status depends on the agreed bank controls and approved solution scope.

---

## 9. Recovery, fallback and cutover planning

### 9.1 Manager's rollback intention

The manager's **Section 11 “Rollback Strategy”** requires preserving current GoldenGate availability, backing up trails/configuration/parameters/database metadata, using versioned images/manifests, pausing or disabling POC processes on a failed validation, reverting the source of truth only under a controlled cutover decision, and documenting rollback owners and allowable window.

The current POC has **versioned Git/Helm artifacts and storage-deletion safeguards**, but those are **necessary design components, not a tested full data-consistent rollback procedure**.

### 9.2 Critical state-protection principles

- Managed GoldenGate EFS is provisioned by Phase 2 Terraform and its decommission list is deliberately forced empty; `deployment.enabled=false` does not authorize EFS destruction.
- The GoldenGate runtime PVC includes `argocd.argoproj.io/sync-options: Prune=false,Delete=false`, and EFS CSI dynamic directory mapping depends on the original claim identity. Deleting/recreating a same-named PVC can result in a **different access-point directory**.
- Service Manager registration on `/u02` can use a name different from the Kubernetes descriptor; the resolver is designed to **reuse persistent registration**, not reset GoldenGate state.
- GoldenGate process/trail/checkpoint recovery is **DBA controlled**. Helm/Argo CD rollback does not rewind database transactions and is not sufficient for CDC consistency.
- The existing GoldenGate 19c production and DR estate remains a reference and should **not be decommissioned as part of this DEV POC**.

### 9.3 Recovery acceptance plan — proposed, not performed

| Test case | Proposed result requirement | Evidence to record |
| --- | --- | --- |
| **REC-01 — pod restart** | Runtime recovers with original PVC UID/path and existing registered name; CDC parity remains correct | Before/after PVC/PV, trail/Replicat checkpoint, data parity and elapsed outage |
| **REC-02 — node drain/reschedule** | Pod is safely rescheduled, access-point mounts intact and no duplicate/missing apply | Pod/node timeline, EFS mount, role, process and target consistency |
| **REC-03 — monitor replica/leader transition** | Only current DynamoDB lease holder updates fresh state; no conflicting active publishers | Lease/fence transitions and observer logs |
| **REC-04 — backup/restore** | Restore approved GoldenGate/EFS state, replay coherently and prove target correctness | Backup ID, restoration steps, trail/checkpoint and SQL parity |
| **REC-05 — Extract/Replicat fault** | DBA-approved recovery resumes from validated point without unacceptable duplicate/loss | GoldenGate reports, original/recovered positions and SQL result |
| **REC-06 — network/ALB failure** | Approved fail/restore behavior respects private DNS/TLS and prevents incorrect recovery action | Network fault, service route, recovery timeline |
| **REC-07 — production cutover/rollback rehearsal** | Explicit abort threshold, retained legacy ability, consistent data and measured rollback window | Signed CRQ, decision record, owner verification |
| **REC-08 — alarming fault** | Monitoring → CloudWatch → alarm → notification/on-call acknowledged | Timestamps, alarm settings, delivered message and escalation |

**None of these drills is claimed completed in this report.** They are work items requiring a DBA/storage/cloud/InfoSec-approved test plan and non-production synthetic data, with explicit stop conditions.

---

## 10. Monitoring and operational acceptance

### 10.1 Monitoring component responsibilities

**Component details**

- **Fluent Bit DaemonSet** — Runtime and monitor Kubernetes container stdout/stderr; Actual post-fix logs and retention/CMK review
- **CloudWatch Observability OTel** — Node/pod/container platform metrics; Screenshots of actual CloudWatch metric timeseries and alarms
- **Shared GoldenGate passive monitor** — Admin/Dist/Receiver service routes, discovered Extract/Replicat process health, freshness and DynamoDB lease; Operator portal and health logic; Receiver Path inventory, actual publishing and alert delivery incomplete
- **DynamoDB `gg-eks-pipeline`** — Per-runtime CONFIG, LEASE, deployment STATE and process STATE; Current leader/freshness and negative-path/dr failover evidence
- **GoldenGate native UI** — Extract, Distribution, Receiver, Replicat, trails, service health; Manual operator evidence and actual replication process configuration
- **Database SQL** — Source/target record parity, transaction and constraint correctness; Only PG→MSSQL one scenario validated


### 10.2 Why the successful final pipeline is not a CDC production certificate

The actual Phase 6F result gate requires specific success or legitimate skips according to Deploy vs Validate, active runtime count and change/deletion matrix. For real Deploy, the monitor's Phase 6E generic checker requires runtime/lease/critical-service health and checks **any discovered process**. It deliberately accepts a structurally valid **EMPTY** process inventory prior to DBA setup.

That is appropriate for infrastructure acceptance, but **the production gate must separately require configured topology, named processes/paths, target SQL parity and observed lag**. Chapter 08 is the specific evidence for the tested PG→MSSQL route.

---

## 11. Production-readiness workstreams and exit checklist

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-g10-remediation-workstreams.png — Production-readiness workstreams by accountable team]**

*Figure 3 — The three workstreams and their acceptance domains. No item is complete until its specific evidence and reviewer authorization are recorded.*

### 11.1 Workstream plan

| Workstream | Priority | Action / exit evidence | Accountable role |
| --- | --- | --- | --- |
| **A — Architecture and platform security** | Before production | Approved as-built multi-account EKS/IAM/ALB/IRSA/CSI architecture; network and PKI policy | Cloud platform, architecture and InfoSec |
| **B — Artifact and vendor controls** | Before production | Every GoldenGate/Argo/OTel/monitor image digest traced to approved scan, license and SBOM | Supply chain, security and GoldenGate vendor owner |
| **C — State and resilience** | Before production | Original EFS/PVC continuity, controlled pod/node fault and restore/replay tests | Storage, EKS and DBA |
| **D — Replication/data integrity** | Before production | Extended PG→MSSQL and actual Oracle→PG CDC tests; trail/slot/checkpoint consistency | GoldenGate, Oracle, PostgreSQL and SQL Server DBAs |
| **E — Load and service objectives** | Before production | Approved workload, quantitative throughput/lag, CPU/memory/IO and RPO/RTO criteria | Performance owner, DBA and operations |
| **F — Observability and notification** | Before production | Real CloudWatch logs/metrics and alarm/SNS/on-call test with missing-data handling | Observability and NOC/on-call |
| **G — Governance and documentation** | Before production | MAIN override finding closure, stale dashboard text update, correct evidence/corporate source revision | DevSecOps, CI/CD governance and documentation owner |
| **H — Business/change approval** | Final release gate | Signed CRQ, fallback legacy availability, owner-approved cutover/rollback and post-change checks | Project sponsor and change authority |

### 11.2 Evidence-gated exit criteria

A production review should not be scheduled as a final GO until each box is supported by a link to an accepted test/report:

- [ ] Corporate architecture and security acceptance for the target account, EKS/Ingress/EFS/KMS/IRSA boundaries.
- [ ] Image scan, license and artifact-provenance approval for every deployed digest.
- [ ] Root CA/DB TLS verification and access review, including any UID 0 and Argo CD SSO/HA exceptions.
- [ ] End-to-end CDC correctness for every intended source/target topology and mapped dataset.
- [ ] Representative load, error rate, lag percentiles and approved SLA thresholds.
- [ ] Kubernetes restart/node drain plus GoldenGate trail/checkpoint continuity demonstrated.
- [ ] Backup/restore, RPO/RTO, cutover and rollback drills measured, signed and documented.
- [ ] Actual CloudWatch container logs, EKS metrics, GoldenGate metrics and notification delivery demonstrated.
- [ ] Production operations RACI, on-call escalation, maintenance windows and DR runbook accepted.
- [ ] Terraform governance/default and other material source findings remediated or formally risk-accepted.
- [ ] Final documented **GO/NO-GO** signed by DBA, cloud, InfoSec, operations and change authority.

*Checklist status at this assessment: outstanding; completing source code or a document cannot automatically mark an item complete.*

---

## 12. Risk-based recommendation and decision ownership

### 12.1 Present recommendation

**Authorize continued DEV POC evaluation and documented remediation only.** The current result is sufficiently valuable to continue planning a production-aligned architecture, but **does not meet the evidence threshold for a production change request or production traffic migration**.

### 12.2 Formal production approval

A production release requires a bank-approved architecture baseline, GoldenGate image and licensing evidence, verified source-to-target data integrity, measured RPO/RTO and replication-lag targets, documented backup/restore and rollback exercises, operational alert delivery, and signed acceptance from the DBA, cloud platform, information security, operations and change-management authorities.

At the current DEV POC baseline, those mandatory acceptance records are incomplete. The documented recommendation therefore remains **NO-GO for production cutover**. Future approval must reference an actual corporate change record and test evidence; no production authorization is implied by this report.

---

## 13. Source and screenshot evidence register

### 13.1 Sources already reviewed

**Evidence ref details**

- **EV-01** — Manager `GoldenGate_EKS_POC_Extracted_Document.docx` §§4, 10–13; Original goals, explicit tests, rollback and deliverables
- **EV-02** — Manager's three architecture image references; Existing Oracle19c baseline and proposed container/AWS target
- **EV-03** — Manager's reference-code ZIP; Proposed example only; **not** the as-built implementation
- **EV-04** — Implementation repo `AbuDhabiCommercialBank/goldengate-eks-app` `main` corporate SHA pending verification; Live source basis for Terraform/Helm/Actions/monitoring
- **EV-05** — Corporate MAIN workflow #92, 05-Nov-2026; Reported six-phase top-level Deploy success; exact corporate SHA/logs pending
- **EV-06** — Chapter **08 — CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation); Synthetic PostgreSQL→MSSQL test description and observed results
- **EV-07** — Chapter **09 — Operations** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation); Source-backed safeguards, diagnostic and recovery gaps
- **EV-08** — All remaining chapters 00–07; Architecture, source index, phase implementation/acceptance contracts


### 13.2 Original evidence attachments still required

**Evidence ID details**

- **PROD-E01** — Corporate MAIN run #92 summary, internal jobs 1–6, current actual run SHA and approval trace; Independent traceability of claimed Deploy success
- **PROD-E02** — Four runtime pods/StatefulSets, Argo Apps/ApplicationSets, EFS/PVC/CSI metadata; As-deployed identity and durable-state owner proof
- **PROD-E03** — Four GG Service Manager CA pages showing root/subordinate trustpoint fingerprint; CA validation beyond label-only claim
- **PROD-E04** — Original source/target SQL screenshot set **20–23**; Verified INSERT/UPDATE/DELETE row parity and timestamps
- **PROD-E05** — Original GG Extract, Distribution, Receiver, Replicat statistics **24–27**; Table DML and transport/process evidence
- **PROD-E06** — Original monitor screenshot **28** and current DynamoDB/freshness evidence; Portal and discovered-process acceptance
- **PROD-E07** — Actual CloudWatch log and custom metric datapoints; Confirm telemetry truly arrived and is current
- **PROD-E08** — GoldenGate container image scan, digest, Oracle licensing/SBOM and IAM/PKI reviews; Supply chain/security sign-off
- **PROD-E09** — EFS backup/restore, node-drain, checkpoint recovery, RPO/RTO and SQL parity report; Resilience/recovery acceptance
- **PROD-E10** — Alarm/SNS/on-call delivery test and production operations RACI; Operational readiness
- **PROD-E11** — Approved workload performance/lag test, results and accepted thresholds; Production scaling/SLAs
- **PROD-E12** — Formal network/CMK/retention/cutover/rollback approval; Enterprise production controls


**Do not invent screenshot filenames, produce synthetic screenshots as evidence, or infer screenshots' exact values from code.** The original image files 20–28 were referenced in earlier discussions but are **not currently linked as attachments in this documentation repository**. Attach approved redacted originals to restricted Confluence or the controlled evidence directory, with capture time/timezone and reviewer identity.

### 13.3 Manager success criteria status snapshot

| Criterion group | Current conclusion |
| --- | --- |
| Containerized EKS deployment | **Demonstrated** at DEV application layer |
| Heterogeneous GoldenGate CDC | **Demonstrated for one synthetic PG→SQL Server path** |
| Full replication correctness/latency | **Partial; scope/load limits** |
| Operational logs/metrics/alerts | **Partial; notification delivery unproven** |
| Security/compliance | **Partial; formal attestation missing** |
| Restart/reschedule/backup/rollback | **Not yet accepted** |
| Production migration approval | **NO-GO at assessment date** |

---

## 14. What to present at the project review

### 14.1 Suggested presentation narrative

**Architecture result:** A declarative, multi-phase DevSecOps deployment model was implemented for four GoldenGate runtimes on a private EKS foundation, using GitHub Actions, Terraform application prerequisites, private Helm OCI/Argo CD, separate EFS state, managed secrets, shared telemetry and a passive process monitor.

**Functional result:** PostgreSQL→SQL Server successfully replicated one synthetic INSERT, UPDATE and DELETE sequence via EPG001, WebSocket Distribution/Receiver, and RMS001. Both database row states matched at each checkpoint and GG statistics recorded one of each operation.

**Scope qualification:** The second Oracle→PostgreSQL runtime pair has not yet passed its data-plane test. Infrastructure acceptance is not a standalone CDC success certificate, and current log/metric/alert/recovery proofs are incomplete.

**Business decision:** The POC justifies additional engineering work but not production migration. Continue under approved DEV change controls, close the evidence-gated exit criteria, and then request a separate formal GO/NO-GO review.

### 14.2 Questions the reviewers are likely to ask

| Reviewer question | Evidence-based response |
| --- | --- |
| “Did we replace GoldenGate 19c PROD/DR?” | No; this is a separate controlled EKS POC. Legacy estate remains reference/fallback. |
| “Was the entire manager success list met?” | No; one functional CDC route and deployment are demonstrated; recovery, load, alerting and sign-off remain. |
| “Can the platform survive a node failure without lost data?” | Design includes protected EFS/PVC state, but no accepted node-failure/restore test proves that guarantee yet. |
| “Can the monitor restart GoldenGate?” | No. It is passive, observes REST/process state and writes DynamoDB monitoring state. |
| “Does a green six-phase run prove data replication?” | No. DBA-managed process configuration and independent source/target SQL validation are separate. |
| “Were Docker images scanned and formally licensed?” | The repository has private ECR delivery checks; formal scans/licensing attestation are not attached. |
| “What about performance and lag targets?” | No representative benchmark or agreed SLA result exists in current evidence. |
| “Is production GO recommended?” | **No.** Continue controlled POC hardening and obtain required test results/approvals. |

---

## 15. Residual risks and document maintenance

### 15.1 Controlled publication review

Before sharing beyond the approved project audience:
- Confirm exact source branch/SHA used for each corporate deployment, not merely the reviewed implementation code commit.
- Review all included diagrams against the network/platform and DBA-approved as-built environment.
- Confirm screenshots display only synthetic data and redact classified internal domains, AWS identities, actual credentials and sensitive logs.
- Ensure the current static dashboard text reflects post-05-Nov CDC setup; retain the older mismatch as a tracked defect.
- Resolve contradictions between readme reference plans and source implementation without silently changing historical manager requirements.
- Record formal corporate reviewer comments, sign-off and evidence change links.

### 15.2 Documentation change control

Update this chapter whenever any of the following change:
- Active runtime count, database mapping and supported GoldenGate image version/digest.
- Main workflow governance/approval default, phase conditions or ApplicationSet ownership model.
- EFS/CSI access-point, protected PVC, backup or lifecycle contract.
- Monitor discovery, metrics gates, alarm delivery, log scope or CloudWatch retention/CMK.
- RPO/RTO/lag targets or newly accepted recovery/performance test evidence.
- Architecture owner's approved target design, migration scope or release decision.

Do not replace a failed/partial status with PASS based only on a code commit; identify the corresponding **test**, **result**, **date**, **scope** and **approver**.

---

## 16. Diagram/source index and revision history

### 16.1 Embedded diagrams

**Figure details**

- **1** — **`diagram-e10-poc-evidence-ladder.svg`** (Confluence link target: `assets/diagrams/diagram-e10-poc-evidence-ladder.svg`; link after page creation); Differentiate implementation, successful functional CDC and unproven production requirements
- **2** — **`diagram-f10-readiness-decision.svg`** (Confluence link target: `assets/diagrams/diagram-f10-readiness-decision.svg`; link after page creation); Production NO-GO and conditional DEV continuation decision
- **3** — **`diagram-g10-remediation-workstreams.svg`** (Confluence link target: `assets/diagrams/diagram-g10-remediation-workstreams.svg`; link after page creation); Action owners and acceptance streams for readiness closure


These are logical assessment diagrams, not screenshots of GoldenGate UI, AWS monitoring or successful recovery tests. They are embedded directly from `docs/assets/diagrams/`.

### 16.2 Implementation source-to-finding index

| Reviewed source | Used to establish |
| --- | --- |
| `.github/workflows/00-main-goldengate-orchestrator.yaml` | MAIN six-phase flow, current governance override default, action and approval sequencing |
| `automation/goldengate-deployment-model.py` and `envs/dev/pipelines/` | Four runtime identities, two pipelines and declared engine/role |
| `envs/dev/efs.tf`, `automation/phases/phase1/managed_efs_inventory_guard.py` | Managed EFS protected storage ownership and decommission stop |
| `helm/goldengate/templates/runtime-pvc.yaml` and `runtime-statefulset.yaml` | Protected PVC, init/main runtime structure and persisted service state |
| `automation/phases/phase5/ca_trust.py` | Actual bank CA trustpoint reconciliation contract |
| `envs/dev/dynamodb.tf` | Monitor CONFIG initial false booleans, alerts/history scaffolding and lease/state table |
| `envs/dev/cloudwatch_logs.tf` | CloudWatch log group retention and absence of explicit CMK setting |
| `envs/dev/cloudwatch_dashboard.tf` | Implemented metrics/widgets plus stale “Extract/Replicat not configured” text |
| `monitoring/monitor/collector.py` and `README.md` | Passive REST monitoring, publication gates and receiver path limitations |
| `automation/orchestration/end_to_end_acceptance.py` and `automation/phases/phase6/phase6_final.py` | Generic monitoring acceptance and strict mode-aware phase results |
| `.github/workflows/80-ops-monitor-metrics-config.yaml` | Dry-run-first per-runtime metric switch with literal confirmation |
| `.github/workflows/91-ops-ecr-image-sync.yaml` | GoldenGate vendor image import/sync path; not independent scan attestation |
| Original manager POC DOCX, diagrams and reference ZIP | Intended success tests, target pattern, migration/rollback/deliverable requirements |
| Earlier source/target database and GoldenGate UI test record | Synthetic PostgreSQL→MSSQL CDC proof and limits, detailed in Chapter 08 |

### 16.3 Revision history and approval

| Version | Date | Change summary | Approval |
| --- | --- | --- | --- |
| **1.0** | **06-Nov-2026** | Final DEV POC results/gap assessment; original manager success criteria and deliverables mapping; quantitative evidence; NO-GO production recommendation; security, EFS, monitoring, resilience, CDC and governance risks; three diagrams; owners and exit checklist | **Engineering draft, formal bank review pending** |

**Required review roles:** GoldenGate DBA, PostgreSQL/SQL Server/Oracle DBAs, AWS/EKS cloud platform owner, security and PKI owner, CI/CD governance owner, observability/on-call, operations, project sponsor and corporate change authority.

---

*This report preserves the evidence boundary of the 05-Nov-2026 DEV POC. A successful synthetic CDC test and a successful application deployment workflow are meaningful achievements, but they do not constitute bank production change approval, measured disaster recovery or certified enterprise readiness.*


