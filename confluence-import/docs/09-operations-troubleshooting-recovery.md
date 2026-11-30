# 09 — Operations, Troubleshooting & Recovery

> **Oracle GoldenGate on Amazon EKS | DEV POC operational runbook**  
> Diagnose safely, preserve GoldenGate state, identify the accountable team, and escalate recovery decisions using evidence from the implemented six-phase platform.

**Document details**

- **Document ID** — GG-EKS-POC-OPS-001
- **Version / baseline** — **1.0 — 06-Nov-2026**
- **Document status** — **Engineering draft / operational review required. Tested DR, restore and cutover runbooks are not yet established.**
- **Reference environment** — DEV POC, AWS `eu-west-1`, EKS `gg-poc-dev`
- **Runtime namespace / monitor** — `goldengate-dev` / `goldengate-monitoring`
- **Reviewed source** — [AbuDhabiCommercialBank/goldengate-eks-app](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; each deployment revision is traceable through its corporate workflow run
- **Manager's source** — Supplied GoldenGate EKS POC document, existing Oracle19c architecture and proposed EKS/multi-account diagrams
- **Related documentation** — **00 Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) · **02 Phase 1** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) · **03 Phase 2** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) · **04 Phase 3** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) · **05 Phase 4** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) · **06 Phase 5** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) · **07 Phase 6** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) · **08 CDC Evidence** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation)


**Read before running commands:** This page is an operational *diagnostic and escalation guide*, not permission to run destructive recovery commands. The manager's POC requires successful restart/rescheduling, backup/restore, rollback, monitoring, alerts and production recommendations. The reviewed code implements useful safeguards, but **the successful six-phase POC run and single-row CDC demonstration do not prove that node failure, GoldenGate process replay, database cutover, EFS restoration or alert delivery have been tested**.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Evidence register and original screenshot checklist** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Use actual approved environment screenshots where they establish live behavior, not generated illustrations.

**Evidence correction (06-Nov-2026):** The actual GoldenGate Receiver statistics image `image(20261105-171713).png` reports **Transfer Protocol: WS**, while source Distribution statistics are separately shown in `image(20261105-171443).png`. Port 443 alone does not prove WSS/TLS end-to-end. Treat the observed transport as **WebSocket (WS in the Receiver UI)** and require network/PKI verification of TLS termination and certificate validation. Original screenshots are held in the current project files, but **not yet committed or approved for GitHub/Confluence publication**.

## Contents

1. **Purpose and incident priorities** (Confluence link target: `#1-purpose-and-incident-priorities`; link after page creation)
2. **Glossary and component ownership** (Confluence link target: `#2-glossary-and-component-ownership`; link after page creation)
3. **First-response triage checklist** (Confluence link target: `#3-first-response-triage-checklist`; link after page creation)
4. **Identity, access and environment checks** (Confluence link target: `#4-identity-access-and-environment-checks`; link after page creation)
5. **GitHub Actions and Argo CD incidents** (Confluence link target: `#5-github-actions-and-argo-cd-incidents`; link after page creation)
6. **EKS workload, ingress and runtime startup incidents** (Confluence link target: `#6-eks-workload-ingress-and-runtime-startup-incidents`; link after page creation)
7. **EFS/PVC protection and storage incidents** (Confluence link target: `#7-efspvc-protection-and-storage-incidents`; link after page creation)
8. **Secrets, certificates and database TLS** (Confluence link target: `#8-secrets-certificates-and-database-tls`; link after page creation)
9. **GoldenGate process, trails and CDC incidents** (Confluence link target: `#9-goldengate-process-trails-and-cdc-incidents`; link after page creation)
10. **Monitoring, DynamoDB, logs and metrics** (Confluence link target: `#10-monitoring-dynamodb-logs-and-metrics`; link after page creation)
11. **Approved lifecycle operations and change controls** (Confluence link target: `#11-approved-lifecycle-operations-and-change-controls`; link after page creation)
12. **Recovery decision tree and untested scenarios** (Confluence link target: `#12-recovery-decision-tree-and-untested-scenarios`; link after page creation)
13. **Operational validation and shift handover** (Confluence link target: `#13-operational-validation-and-shift-handover`; link after page creation)
14. **Incident record and evidence templates** (Confluence link target: `#14-incident-record-and-evidence-templates`; link after page creation)
15. **Manager POC requirements and production gaps** (Confluence link target: `#15-manager-poc-requirements-and-production-gaps`; link after page creation)
16. **Source references, diagram register and history** (Confluence link target: `#16-source-references-diagram-register-and-history`; link after page creation)

---

## 1. Purpose and incident priorities

### 1.1 Operational objective

GoldenGate on EKS has **multiple independent health boundaries**. An available cluster or green Argo CD Application does not guarantee that the GoldenGate Service Manager is correctly registered, that an Extract or Replicat is running, or that SQL Server has received every committed PostgreSQL change. Incident response therefore proceeds from the failure signal, through evidence, to the correct owning team—**without automatically resetting durable state**.

The operational model is built around:
- A canonical environment and one per-runtime descriptor folder.
- GitHub Actions phases 1–6 with explicit authorization, ownership classification and independent acceptance.
- Argo CD GitOps reconciliation and private ECR Helm OCI artifacts.
- Managed EFS-backed GoldenGate `/u02` and a deletion-protected PVC.
- Secrets Store CSI, IRSA and registered-deployment-aware GoldenGate startup.
- A passive `gg-monitor` with DynamoDB LEASE/STATE fencing.
- Separate Fluent Bit container logs, CloudWatch Container Insights metrics, and gated GoldenGate custom metrics.

### 1.2 Suggested incident prioritization — not a bank SLA

| Priority / illustration | Typical signal | Immediate handling |
| --- | --- | --- |
| **Critical — data integrity at risk** | Source/target diverged, confirmed lost trail/checkpoint, unexpected replay, EFS identity lost | **Stop risky changes**, preserve evidence, escalate GoldenGate DBA + database/storage owners, activate approved incident/CRQ procedure |
| **High — replication unavailable** | Extract/Replicat ABENDED, Receiver/Distribution down, prolonged target nonconvergence | Alert DBA/operations; inspect trails, process reports, slots/DB access and checkpoint **read-only first** |
| **High — security/identity failure** | Wrong secret, unexpected CA fingerprint, foreign Argo ownership, IAM breach | Block deployment changes; escalate InfoSec/PKI/cloud owner |
| **Medium — platform degraded** | Pod not Ready, Argo OutOfSync, EFS mount pending, collector not ready | Distinguish compute drift from storage/identity; follow component ownership |
| **Medium — visibility degraded** | No CloudWatch logs, missing monitor state, collector stale, metrics absent | Check collector/log pipeline and switches, but **do not equate lack of metrics to health** |

These are engineering triage examples rather than approved corporate incident severities or response-time targets. Escalation follows the organization's designated incident-management and DBA/on-call processes. 

### 1.3 Golden rule

**Evidence before mutation; preserve `/u02`, the original PVC object, its EFS identity, and database replication checkpoints.** Never delete a pod, EFS access point, replication slot, trail, checkpoint or Argo CD resource just to make a dashboard green.

---

## 2. Glossary and component ownership

**Term reference**

- **Canonical** — One authoritative definition used to derive other settings; `envs/dev/environment.yaml`; per-runtime descriptor folder
- **Desired state / reconciliation** — Config in Git and Helm vs. currently deployed cluster; controller tries to align them; Argo CD reconciles approved Applications/Helm charts
- **Ownership preflight** — Read-only check that a resource is ours before changing it; `ABSENT`, `OWNED`, `BROKEN`; runtime-only migration case described below
- **Strict acceptance** — Independent post-change read-only check of actual resources; Phase 3D, 4C/4F, 5D and 6D/6E
- **StatefulSet** — Kubernetes controller providing stable workload identity; Each vendor GoldenGate runtime
- **PersistentVolumeClaim (PVC)** — The Kubernetes claim binding a runtime to its durable filesystem data; `<runtime>-u02`
- **EFS access point** — AWS EFS mount identity and directory used by CSI provisioning; Dynamic access point linked to the original PVC
- **EFS Retain** — Reclaim policy aiming to protect backing storage when a claim is released; **Not itself an EFS backup or PVC identity guarantee**
- **ApplicationSet** — Argo CD resource that generates a child Application; One ApplicationSet per runtime in current source
- **Registered deployment** — GoldenGate's actual application name persisted in Service Manager; May differ from Kubernetes runtime folder name
- **Trail / checkpoint** — GoldenGate change data and persisted replay progress; Source `pa`, target `ra`, SQL Server `gg_poc.gg_checkpoint`
- **DynamoDB LEASE/fencing** — Exclusive current monitor writer, preventing stale writers from updating current state; `gg-eks-pipeline` per-runtime LEASE
- **Stale state** — Monitor observation too old for reliable present-tense decisions; DEV stale threshold 120 seconds
- **Recovery point / recovery time** — RPO: allowable data loss; RTO: allowable outage time; **Not measured/approved for this POC**
- **Runbook** — Approved, rehearsed ordered procedure with owner/verification/rollback; This page is a diagnostic draft; destructive restore steps remain pending


### 2.1 Ownership and permissions

| Boundary | Primary owner | Routine responsibility |
| --- | --- | --- |
| AWS account, EKS/OIDC, node groups and enterprise private network | Cloud Factory/platform/network | Cluster availability, IAM, routing, endpoints and ALB controller |
| Phase 2 Terraform (IAM, EFS, Secrets Manager, DynamoDB, log groups) | Approved Terraform/cloud owner | Resource changes through corporate reusable workflow/state |
| GitHub Actions/Argo CD | DevSecOps/GitOps | Versioned desired state, protected approvals, ownership, evidence |
| GoldenGate runtime and process configuration | GoldenGate DBA + app platform | Container health vs. DBA Extract/Replicat/paths/trails |
| PostgreSQL / SQL Server / Oracle databases | Assigned database SMEs | Logical slots, grants, schema, endpoints, DB availability and parity |
| Shared log and EKS metrics | Observability / cloud platform | Fluent Bit, CloudWatch Observability, actual ingestion |
| Passive GoldenGate monitor | DevSecOps/GoldenGate monitoring owner | REST observation, DynamoDB state, portal, custom metrics gates |
| PKI/TLS | Bank InfoSec/PKI and DBA | Trusted CAs, server/hostname validation, expiry/rotation |
| Data recovery/change approval | DBA + storage owner + corporate change authority | Backup/restore, checkpoint repositioning, cutover and rollback |

**Contact names, actual RACI and corporate incident ticket queue require approval; they are not inferred from Git history or documentation authorship.**

---

## 3. First-response triage checklist

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-a9-operations-triage.png — GoldenGate on EKS operational incident triage]**

*Figure 1 — Incident diagnosis traverses pipeline, cluster, GoldenGate and database boundaries. At each stage, collect read-only evidence before involving the owner of any mutation.*

### 3.1 First five actions

1. **Record incident context:** timestamp (including timezone), environment, selected runtime/pipeline, last successful MAIN workflow run/commit, operator and symptom. Avoid exposing internal secrets, hostnames, IAM principals and customer data in unrestricted tickets.
2. **Protect state:** stop unapproved deployments, resource deletion, DB process repositioning and credential/certificate “quick fixes.” If data divergence is suspected, alert the DBA immediately.
3. **Classify the boundary:** GitHub Actions/Argo ownership; Kubernetes/EFS/CSI; GoldenGate REST/services/processes; source/target SQL; or observability-only.
4. **Collect read-only facts:** job results, Kubernetes state/events, PVC UID/volume binding, monitoring freshness/lease, GoldenGate status and relevant source/target query results.
5. **Escalate to owner:** use the responsibility matrix, preserve exact error codes/UTC timestamps and agree an authorized change or diagnosis path.

### 3.2 Read-only first-response commands

Only run with approved EKS credentials against the **verified correct cluster**:

```bash
# Cluster and relevant namespaces
kubectl config current-context
kubectl get namespaces goldengate-dev goldengate-monitoring argocd
kubectl get nodes -o wide

# GoldenGate runtime health
kubectl get statefulsets,pods,services,ingress -n goldengate-dev
kubectl get pvc -n goldengate-dev -o wide

# Monitor and Argo CD
kubectl get deployment gg-monitor -n goldengate-monitoring
kubectl get pods -n goldengate-monitoring -o wide
kubectl get applicationsets.argoproj.io -n argocd
kubectl get applications.argoproj.io -n argocd
```

**Expected:** Kubernetes API reachable, current context is approved EKS, owned resources are discoverable, and the two logical POC pipelines have the appropriate enabled runtime identities. These commands **do not by themselves establish CDC correctness**.

### 3.3 Evidence rule

If Kubernetes, AWS or GoldenGate API inspection fails, report the inspection failure; do **not** reinterpret “API unreachable” or “permission denied” as “resources absent” and attempt a fresh installation. Our ownership classifiers fail closed for precisely this reason.

---

## 4. Identity, access and environment checks

### 4.1 Before touching AWS or EKS

Validate the canonical source and confirm expected environment/region/EKS identifiers:

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check
python3 automation/goldengate-deployment-model.py --environment dev validate
```

These commands inspect repository contracts only; they **do not** independently authenticate to AWS or prove live resource health. Real Deploy preflight compares actual EKS/OIDC and managed EFS inventory through the approved short-lived AWS role path.

### 4.2 Security preconditions

- Use the correct AWS workload account and approved CodeBuild/VDR EKS access.
- Credentials use short-lived AWS OIDC/STS and scoped IRSA, not copied AWS keys.
- Shared `gg-runtime-sa`, `gg-fluent-bit`, `cloudwatch-agent`, `gg-monitor` and Argo CD ECR-token-sync have **separate permissions**.
- Secrets Manager source/target admin identities must not be swapped across runtimes.
- The bank wildcard TLS secret/CA and PostgreSQL database server RDS CA are **separate trust boundaries**.
- Mask sensitive role/account details and never post `kubectl get secret -o yaml` or password content to Confluence.

### 4.3 What to record for identity failures

| Symptom | Inspect | Avoid |
| --- | --- | --- |
| STS AssumeRole denied | Corporate role trust, OIDC claims and target account | Static access keys / wildcard IAM |
| Wrong EKS OIDC issuer | Live EKS data-source result vs canonical environment | Editing generated IAM JSON in isolation |
| Pod AWS AccessDenied | Correct service account annotation, resource-specific policy, current issuer | Granting the runtime every Secret/table |
| CSI secret mount fails | SecretProviderClass object mapping, IRSA/KMS/provider events | Plaintext Kubernetes Secret creation |
| CA mismatch or expired cert | PKI source chain, GoldenGate trustpoint fingerprint, approved renewal | HTTPS verification disabled or trustpoint overwritten |

---

## 5. GitHub Actions and Argo CD incidents

### 5.1 The six-phase troubleshooting sequence

| Phase | What to inspect | Safe diagnostic conclusion |
| --- | --- | --- |
| **1 — Model & guards** | Descriptor schema, selected/active/deletion matrices, OIDC, live EFS inventory | Incorrect contract or unsafe state blocks all downstream mutation |
| **2 — AWS prerequisites** | Two Phase 2A gates and corporate Terraform plan/apply | Role/EFS/secret/DynamoDB/log-group ownership may be blocked; never guess backend |
| **3 — Argo CD** | Ownership `ABSENT/OWNED/BROKEN`, protected approval, OCI image/chart and strict 3D | Safe owned drift can be reconciled; foreign footprint must block |
| **4 — Platform/observability** | Platform and OTel branches, shared-secret AWSCURRENT 4G | Absence of log data does not prove pod/metrics health |
| **5 — Runtime** | 5A ownership, 5B reconcile, 5C authorized removal, 5D all-active fleet | Verify EFS/PVC and runtime ApplicationSet/child Application ownerReferences |
| **6 — Monitor/final** | Monitor ownership/health/lease/REST, 6E generic process safety, 6F job result classification | Generic acceptance permits EMPTY DBA process inventory; SQL CDC requires separate proof |

MAIN entrypoint is `.github/workflows/00-main-goldengate-orchestrator.yaml`. It is a manual workflow with Validate (no mutation), Deploy, and a **narrow DEV EFS access-point cleanup action**. Do not treat a final green wrapper, a skipped required job or a Validate-only run as proof of an actual cloud deployment.

**Existing governance finding (GOV-01):** MAIN Terraform governance override currently defaults `true` with a written POC reason while standalone Phase 2 defaults false. This must be reviewed/remediated through approved change control; the runbook does not authorize using that default for production.

### 5.2 Argo CD state: safety and health are different

| Status | Meaning | Operator action |
| --- | --- | --- |
| `ABSENT` | No owned footprint identified | Approved Deploy may install |
| `OWNED` | Existing resources belong to the expected application, may have drift | Approved Deploy should reconcile and then strictly validate |
| `BROKEN` | Foreign/ambiguous footprint, wrong identity or unreliable inspection | **Stop**; inspect; don't patch ownership to force adoption |
| `MIGRATION_CANDIDATE` | **Phase 5 runtime-specific** correctly owned *standalone* Application with no ApplicationSet | Only the code's deliberate one-time parent migration path is eligible; don't equate with ordinary OWNED |
| `HEALTHY` | Independent post-reconcile health and desired-state check passed | Continue to next phase, but CDC still independent |

**Implementation nuance:** The reviewed `automation/phases/phase5/runtime_state.py` explicitly recognizes the fourth `MIGRATION_CANDIDATE` state for a pre-ApplicationSet standalone runtime. The migration path must prove the generated child spec matches the existing Application before changing parent ownership. This state is **not** a global fourth status for every Argo CD workflow.

### 5.3 Common pipeline diagnosis

| Symptom | First source | Response |
| --- | --- | --- |
| Terraform plans secret or EFS replacement | `envs/dev/secret.tf` warning / creation tokens / backend state | **Stop apply**; involve Terraform+storage owner for state reconciliation |
| Phase 3 BROKEN | Argo ownership labels, CRDs, ingress | No foreign adoption or blind Helm reinstall |
| Phase 4 Fluent Bit healthy but CloudWatch empty | ConfigMap inputs/outputs, IAM, AWS API/network | Verify actual ingestion rather than DaemonSet readiness |
| Phase 5 owned but child Application missing | ApplicationSet controller, ownerReference UID and reconciliation | Confirm correctly owned ApplicationSet; do not create competing child manually |
| Phase 5D fails on untouched runtime | All-active fleet acceptance caught existing drift | Address that runtime; don't narrow result artificially |
| Phase 6F reports required skipped | Exact mode, Phase 1 outputs and individual child job results | Correct dependency/condition; no forced green result |

**Evidence:** Preserve the exact workflow run URL/ID/commit, phase, selected action/environment, acceptance diagnostics, redacted plan and approval record. **Do not attach raw Terraform state**, credentials or private repository tokens.

---

## 6. EKS workload, ingress and runtime startup incidents

### 6.1 Inspect before rebooting or redeploying

```bash
kubectl get statefulsets -n goldengate-dev
kubectl get pods -n goldengate-dev -o wide
kubectl get events -n goldengate-dev --sort-by=.lastTimestamp
kubectl get services,ingress -n goldengate-dev
```

For one runtime, **read-only**:

```bash
kubectl describe statefulset gg-postgresql-repltest-001 -n goldengate-dev
kubectl describe pod gg-postgresql-repltest-001-0 -n goldengate-dev
kubectl get pvc gg-postgresql-repltest-001-u02 -n goldengate-dev -o wide
```

**Expected:** one vendor main GoldenGate container and one preparation init container, persistent `/u02` mounted from the original claim, ephemeral `/u03`, correct ServiceAccount and services. A ready TCP management listener on 8443 is **not evidence** that Extract/Replicat are healthy.

### 6.2 Startup identity problem

The vendor image uses Service Manager registration retained on EFS. The Kubernetes folder ID can differ from the actual registered GoldenGate application deployment name. A mounted resolver reads the local Service Manager REST API to identify the **single valid registered application** and validates the effective NGINX routes.

If a pod is running but GoldenGate routes return errors, inspect resolver logs and registered names. **Do not rename Service Manager registration or reinitialize EFS** merely to match the runtime folder name. Zero/multiple valid registrations are an error requiring DBA investigation.

### 6.3 Init container and permissions

The `prepare-u02-permissions` init container handles selected top-level paths and a stale Service Manager PID. It is designed **not** to recursively rewrite permission/ownership over the entire persisted EFS tree. If it fails, inspect targeted path permissions and the mount; avoid a blanket `chmod -R` or `chown -R`, which may damage persistent runtime security and files.

### 6.4 Ingress and network

The Argo CD ingress is the **resident anchor** of the shared internal ALB group; runtime and monitor ingresses join in shared mode. Do not create a second ALB with arbitrary scheme/subnet/security group annotations to “fix” an application route. Distinguish:
- ALB external HTTPS **443**.
- GoldenGate management service HTTPS **8443**.
- Distribution port **9013** where exposed.
- Receiver port **9014** where exposed.
- SQL Server **database** listener port **5002** in the Cloud Factory DEV test module.

Actual network routes/firewalls/DNS and security groups are platform/network-team owned; the application root does not provision the VPC or EKS cluster.

---

## 7. EFS/PVC protection and storage incidents

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-b9-state-safety.png — GoldenGate durable EFS, PVC and lifecycle safety architecture]**

*Figure 2 — EFS, the exact PVC/PV identity and the CSI access-point directory are separate stateful resources. Retaining only the filesystem is not enough to prove access to the original GoldenGate files.*

### 7.1 Why preserving the PVC object is essential

Each eligible managed-mode runtime has Terraform-created EFS and a CSI-provisioned PVC for `/u02`. The current runtime PVC template includes:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-options: Prune=false,Delete=false
```

- `Prune=false` protects against ordinary GitOps prune.
- `Delete=false` protects against deletion through the Application resources finalizer.
- `Retain` on the StorageClass/PV is **not** a substitute for keeping the same Kubernetes claim.
- The EFS CSI configuration uses `subPathPattern: "\${.PVC.name}"` and `ensureUniqueDirectory: "true"`. A deleted and recreated **same-named** claim can legitimately create a different access-point directory.

**Do not delete the PVC to repair a stuck pod.** The correct mounted path might no longer be reachable through a newly provisioned claim, despite the original EFS filesystem remaining.

### 7.2 Read-only storage inventory

```bash
kubectl get pvc -n goldengate-dev -o wide
kubectl get pv
kubectl get storageclass
kubectl describe pvc gg-postgresql-repltest-001-u02 -n goldengate-dev
```

Record the **PVC UID**, claim name, PV, StorageClass, EFS filesystem identity/creation token, CSI access point and active runtime mount. Sensitive IDs should be protected in the evidence appendix.

### 7.3 Managed-EFS safety guards

The Phase 1 model blocks physical removal of managed-mode runtime descriptors; setting `deployment.enabled=false` allows **application-level removal with storage retained**. The AWS-side guard independently checks GoldenGate-managed EFS filesystem tags and deterministic creation tokens, including disabled runtimes. Phase 2 repeats that inventory guard before corporate Terraform apply.

A Terraform proposal to replace existing EFS or protected Secrets Manager resources must be treated as a **stop condition** for ownership/state reconciliation, not a routine “replace and retry.”

### 7.4 DEV access-point cleanup is a break-glass maintenance path

The MAIN `efs-access-point-cleanup` action is **DEV-only**, uses an explicit authorized ID list, runs without Terraform or GoldenGate runtime deployment, and its helper refuses unrelated/foreign/non-CSI/root access points. It independently checks relevant Kubernetes references before access-point deletion and **never deletes the EFS filesystem**.

**This document does not instruct operators to use the cleanup action to fix routine mount failures.** It is a narrow, exceptional, potentially destructive procedure requiring storage/DBA change approval and validated state/backups. Its existence in code is not evidence a recovery exercise has been performed.

### 7.5 Storage recovery decision

| Observation | Safer next step |
| --- | --- |
| Pod Pending, PVC still Bound with original UID | Inspect EFS mount targets, CSI logs, security group and node network |
| PVC Pending or wrong PV/access point | **Stop mutation**; verify expected identity and Terraform guard/state |
| EFS available but GoldenGate config/trails absent | Preserve volume; DBA/storage investigate access point directory and restore records |
| EFS filesystem removed or trail corrupted | Activate **approved** backup/recovery procedure; no documented tested self-repair |
| Runtime intentionally disabled | Verify compute absence and retained original PVC/EFS |
| Re-enable requested | Treat as authorized Deploy and verify **same PVC object**, registration and checkpoints before declaring recovery |

---

## 8. Secrets, certificates and database TLS

### 8.1 Shared versus runtime-specific secrets

Phase 2 protects three shared AWS Secrets Manager resource identities (TLS wildcard certificate, source admin, target admin). Phase 4G read-only verification checks that each has `AWSCURRENT`; this does not prove passwords/certificates actually work. Runtime Secrets Store CSI mounts values using `gg-runtime-sa`, and the runtime chart syncs the approved admin Kubernetes Secret.

**Never paste secrets into values files or restore by creating plaintext passwords in source control.**

### 8.2 CA trustpoint verification

The Phase 5 registrar validates the CSI-mounted bank CA pair, GoldenGate Service Manager HTTPS, actual persisted registered deployment identity and fingerprints. It reconciles trustpoints:
- `ADCB_SUBCA01`
- `ADCB_ROOTCA`

Matching fingerprint means no write; missing trustpoint may be imported through approved automation; a **different existing fingerprint is a conflict requiring investigation**, not a reason to overwrite. The CA chain is signed/validated relative to the mounted bank root but not independently pinned to an out-of-band approved root fingerprint in current POC automation.

### 8.3 PostgreSQL DB TLS is a separate dependency

The PostgreSQL GoldenGate runtime mounts a SHA-256-pinned AWS RDS `eu-west-1` bundle. That does not prove the **active database credential alias** uses `sslmode=verify-full` and correct `sslCa`/hostname settings. Confirm this in the authorized DBA account and capture sanitized alias configuration before declaring hostname-verified TLS complete.

### 8.4 Certificates and runtime incident routing

| Failure | Owner | Safe evidence |
| --- | --- | --- |
| CSI projection missing | Platform/Secrets Manager IAM | Pod events, SPC and role annotation (metadata only) |
| Admin REST HTTP 401/403 | GoldenGate DBA + security | Target secret identity, account, credential rotation record |
| GoldenGate CA conflict | PKI + GoldenGate DBA | Nonsecret issuer/subject, SHA-256 fingerprint and validity dates |
| Ingress TLS hostname mismatch | Network/platform/PKI | Approved host, ACM certificate mapping, ALB/controller events |
| RDS database TLS verification failure | Database SME + PKI | Correct RDS CA bundle, hostname and approved alias flags |

---

## 9. GoldenGate process, trails and CDC incidents

### 9.1 Process health is a DBA decision

GoldenGate Extract, Distribution Path, Receiver Path and Replicat were configured manually in the POC UI, **not generated by the Terraform/Argo CD deployment chain**. Consequently, a green GitHub run or Phase 6 generic monitor acceptance (which permits EMPTY process discovery before DBA setup) is not proof that CDC is currently working.

The tested pipeline is:
- PostgreSQL source runtime `gg-postgresql-repltest-001`, Extract `EPG001`, local trail `pa`.
- Distribution Path `DP_PG_MSSQL_001` using WebSocket.
- SQL Server target runtime `gg-mssql-repltest-001`, Receiver Path `DP_PG_MSSQL_001`, remote trail `ra`.
- Replicat `RMS001`, target checkpoint table `gg_poc.gg_checkpoint`.
- Source `defaultdb.gg_poc.replication_test` → target `goldengate_poc.gg_poc.replication_test`.

### 9.2 Safe symptom-to-check mapping

| Symptom | Most useful evidence | Do not |
| --- | --- | --- |
| Extract `EPG001` ABENDED/stopped | DBA Extract report, PostgreSQL publication/slot, permissions, source WAL | Drop slot or restart blindly |
| Distribution path not streaming | WebSocket connection/TLS, source trail `pa`, path counters | Delete trail or disable TLS |
| Receiver fails | Receiver UI and remote trail `ra`; transport/permission | Delete access point/PVC |
| Replicat `RMS001` ABENDED | DBA report, mapping errors, target privileges, checkpoint progress | Reset/reposition checkpoint without DBA decision |
| Target row missing or divergent | Source/target read-only SQL, matching table/transaction key, recorded lag | Manually update target to fake success |
| Reported lag 0 but missing records | Source commit and target visibility timestamps, process status, actual LCR counters | Assume zero observed lag proves parity |
| Runtime pod available but route invalid | Persisted GoldenGate registered name, NGINX routes, Service Manager API | Reinitialize `/u02` |
| Oracle→PostgreSQL CDC unverified | DBA setup and separate synthetic test | Claim it passed because both runtimes are deployed |

### 9.3 Read-only SQL verification

Connect to the already-approved test databases. This is a **read-only** example for the known synthetic POC ID; use controlled data policies:

```sql
-- PostgreSQL connection: defaultdb
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id=1001;
```

```sql
-- SQL Server connection: goldengate_poc
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id=1001;
```

The accepted November 5 single-row test ended in source and target **zero rows** after DELETE, preceded by matching target INSERT/UPDATE observations. That prior result is **historical functional proof**, not a guarantee of current state after a new incident. See **08 — CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) for exact recorded test and limits.

### 9.4 GoldenGate recovery must be separately approved

This repository does **not** provide a tested bank-approved “run this exact command to rewind/reseed Extract or Replicat” recovery procedure. Changes to Extract/Replicat positioning, SQL Server checkpoint data, PostgreSQL logical slots, EFS trails or cutover direction may create duplicates, gaps or irreversible changes. Define/rehearse these with the GoldenGate DBA and DB SMEs in a non-production dataset before operational publication.

---

## 10. Monitoring, DynamoDB, logs and metrics

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-d9-operational-observability.png — Platform, GoldenGate, process and business-health evidence hierarchy]**

*Figure 3 — Pod readiness, GoldenGate service status, discovered process status and source/target transaction parity must be assessed independently.*

### 10.1 Three separate telemetry planes

| Plane | Producer | What it proves | What it does not prove |
| --- | --- | --- | --- |
| Container stdout/stderr logs | Shared Phase 4 `gg-fluent-bit` DaemonSet | Container log events reached configured CloudWatch groups (if arrival verified) | GoldenGate `/u02` file logs are **not** tailed |
| EKS/container infrastructure metrics | CloudWatch Observability OTel agent | Infrastructure/node/pod metrics where actual datapoints exist | Extract/Replicat transaction correctness |
| GoldenGate process/REST health | Passive `gg-monitor`, DynamoDB and optional custom CloudWatch publishing | Runtime/service/process observed state at a fresh sample | SQL parity, automatic process recovery or SNS delivery |

### 10.2 Operational monitor endpoints

| Endpoint | Healthy meaning | Failure interpretation |
| --- | --- | --- |
| `GET /healthz` | HTTP process is alive | Not a DynamoDB or GoldenGate process test |
| `GET /readyz` | Collector-ready and bounded DynamoDB DescribeTable check | HTTP 503 means not ready or DynamoDB boundary unavailable |
| `GET /api/status` | Latest canonical runtime status | Assess freshness and lease separately |
| `GET /api/processes` | Current process/critical service discovery | EMPTY valid before DBA setup; PARTIAL/UNAVAILABLE, stale or ABENDED blocks acceptance |
| Operator web portal `/` | Human-readable pipeline, process, lag and status | Alert-looking badge is not necessarily delivered alarm |

**Read-only operator observation:** use the approved internal ALB portal and verify each displayed runtime has recent state, active lease owner, current required critical services and expected process status. Do not show full REST responses containing classified endpoints in unrestricted documents.

### 10.3 DynamoDB LEASE and STATE

The monitor uses `gg-eks-pipeline` with runtime ID in key attribute `pipeline` and separate `CONFIG`, `LEASE`, `STATE#_deployment` and `STATE#<process>` record types. Collector writes are lease-fenced. A stale former leader must not overwrite current state. TTL does not instantly delete an expired lease; **record existence is not fresh proof**.

If monitor state is MISSING/stale, inspect collector readiness, DynamoDB IAM/network, lease ownership/renewal and current timestamps. **Do not hand-write fake HEALTHY STATE rows or clear leases blindly.**

### 10.4 CloudWatch gated publishing

Custom metrics in `GoldenGate/Pipelines` publish only if **both** literal booleans are true:
- Deployed `CLOUDWATCH_PUBLISH_ENABLED` global hard switch.
- The runtime's DynamoDB `CONFIG.metricsEnabled` field.

The approved `.github/workflows/80-ops-monitor-metrics-config.yaml` is **dry-run by default**, validates one enabled runtime ID against the canonical registry and uses exact confirmation for a controlled CONFIG update. It operates inside the authenticated Ready monitor pod. Do not manually edit DynamoDB or falsely report metric delivery from an enabled switch alone.

Initial CONFIG also has `alertsEnabled=false`. Terraform-created `gg-alerts` and `gg-metrics-history` tables do **not** establish a deployed SNS/email/on-call notification pipeline or history writer.

### 10.5 Historical Fluent Bit incident and correction

The earlier logging pipeline incorrectly used Kubernetes metadata filtering before enrichment was reliable. Source notes recorded **1,032 tailed/enriched records and 1,032 drops** in the filter stage. The current code uses **two namespace-specific Tail inputs** and tag-matched CloudWatch outputs, not the error-prone metadata-dependent grep/rewrite-tag path.

**Acceptance still pending:** screenshot/Logs Insights proof of real runtime/monitor log ingestion after the correction. Previously dropped logs should not be claimed as recovered. CloudWatch log groups have 30-day defaults and no explicit customer-managed KMS key in current Terraform declarations—bank policy review is required.

---

## 11. Approved lifecycle operations and change controls

### 11.1 Routine authorized workflows

| Operational objective | Preferred interface | Safety limits |
| --- | --- | --- |
| Validate repository model | MAIN `action=validate` or canonical local Python validators | No live Terraform/GoldenGate runtime mutation |
| Reconcile approved desired state | MAIN `action=deploy` | Protected application approval; Terraform governance reviewed; all prerequisites pass |
| Reconcile one selected runtime | MAIN with a valid `deployment_id` | Still perform global active-runtime health acceptance |
| Disable a runtime's compute | Approved descriptor `deployment.enabled=false` and correct deletion matrix | Preserve managed EFS, PVC and `/u02` |
| Re-enable an approved runtime | Descriptor enabled, MAIN Deploy and 5A/5B/5D | Verify original PVC UID/CSI path and registered GG name |
| Change monitor metrics gate | OPS `80-ops-monitor-metrics-config.yaml` | Dry-run default; exact confirmation; global switch required for enabling |
| Synchronize approved GoldenGate images | OPS `91-ops-ecr-image-sync.yaml` | Oracle vendor licensing, digest/security and private ECR review |
| Synchronize approved Observability artifacts | OPS `90-ops-observability-artifact-sync.yaml` | Private digest-pinned artifacts, no generic public registry fallback |
| DEV EFS AP cleanup | MAIN explicit `efs-access-point-cleanup` maintenance action | **Exceptional**, destructive access-point operation; DBA/storage approval required |
| Restore trails/reseed CDC | **No approved one-click workflow established** | DBA-controlled change, backups, data-integrity validation |

### 11.2 State-protected runtime removal

Phase 5C is a guarded application-compute removal route, not GoldenGate database cleanup or EFS decommission. It checks ownership and permitted deletion matrix and verifies post-delete compute absence. The original PVC should remain protected. A physical deletion of managed-mode descriptor is rejected by Phase 1; disabling the descriptor is different from decommissioning data.

### 11.3 Reconciliation is not automatic disaster recovery

A GitOps controller can recreate expected **Kubernetes compute** after an authorized desired-state change. It cannot independently prove the correct GoldenGate trail sequence, redo/logical slot position, target consistency or recovery-point objective. ApplicationSet child regeneration is also not evidence of retained EFS path unless the PVC identity is verified.

### 11.4 Break-glass security and approval

The current MAIN Terraform override default is a known governance finding; do not use it as an informal change-control waiver. Any production procedure must follow approved enterprise privileges, CRQ/incident classification, planned maintenance windows, DBA/Infosec approval and rollback evidence. The operator must capture a before/after snapshot of affected resource identities and process positions.

---

## 12. Recovery decision tree and untested scenarios

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-c9-recovery-decision.png — GoldenGate EKS safe recovery decision and escalation]**

*Figure 4 — Recovery begins with failure classification and identity preservation. Proposed destructive actions are conditional on explicit owner approval and test evidence.*

### 12.1 Scenario runbook matrix

| Scenario | First response / non-destructive checks | Current validation evidence | Owner of actual recovery |
| --- | --- | --- | --- |
| Restarted pod returns with same EFS/PVC | Compare PVC UID/PV, Service Manager registered name, process status and trail positions | **Design implemented; controlled restart test pending** | Platform + GoldenGate DBA |
| Kubernetes node drain/reschedule | Check EFS mount targets/zone, pod events, original PVC identity and healthy reattachment | **Not formally demonstrated** | EKS + storage + DBA |
| EFS mount unavailable | Compare CSI driver, SG/NFS/TLS, EFS filesystem/access-point identity | Guards implemented; restoration not tested | AWS storage + network |
| EFS accidental deletion/corruption | Preserve evidence; identify approved backup/recovery point, affected DB checkpoints | **Restore procedure/test pending** | Storage + DBA + change authority |
| GoldenGate Extract ABENDED | Capture Extract report, slot/publication and WAL/position | Monitor read-only detection exists; auto-healing **not** implemented | GoldenGate/PostgreSQL DBA |
| Replicat ABENDED / target out of sync | Read Replicat report, trail/checkpoint, target constraints; pause risky changes | Functional DML test exists; replay recovery not proven | GoldenGate/SQL Server DBA |
| Argo-owned app missing/OutOfSync | Use ownership classifier; check ApplicationSet generated child | Ownership/reconciliation source implemented | DevSecOps/GitOps |
| Monitor missing/stale | Check Ready pod, lease and DynamoDB state; no fake records | Collector/readiness source implemented; failover drill pending | Monitor/platform owner |
| CloudWatch unavailable | Check log buffering/role/connectivity and metrics gates; do not assume backfill | Config implemented; delivery/load tests pending | Observability |
| Certificate renewal/trustpoint conflict | CA source fingerprint, expiry and strict verification, no force overwrite | Trustpoint registration demonstrated; rotation drill pending | PKI + DBA |
| Source-to-target database cutover | Verify parity, lag, checkpoints, restore and approved cutover/rollback plan | **No production cutover drill** | DBA + architecture/change authority |

### 12.2 Required recovery test plan (proposed, not executed)

1. Establish a dedicated synthetic POC test dataset and capture source/target parity and baseline GoldenGate process/checkpoints.
2. Record original EFS filesystem, PVC UID/PV, CSI access point, active GoldenGate registered name and all live runtime descriptors.
3. Define the expected outcome, maximum tolerable outage/data loss and safe stop conditions with DBA/storage owner.
4. Perform an **approved** non-production restart and separately a node reschedule, observing pod identity, original PVC reattachment and CDC continuity.
5. Repeat only after signed test design for *process fault, restore, replay and lag under load*; never combine multiple destructive fault injections without a rollback point.
6. Verify source/target SQL parity, GoldenGate checkpoint and process status, monitor lease/freshness, and independent CloudWatch arrival.
7. Log actual results, unexpected duplicates/gaps, elapsed outage, rollback actions and owner approval.
8. **Do not publish RPO/RTO as met until measured** and compared against approved bank targets.

This is a **proposed validation plan**, not commands that have been run or approved.

### 12.3 Explicit stop conditions

Stop and escalate before any mutation if one of these occurs:
- Terraform proposes **EFS/secret replacement** or discovers wrong owner tags/creation tokens.
- A PVC has changed UID, points at a new CSI directory, or EFS/trails appear missing.
- Argo CD ownership is `BROKEN` or a runtime `MIGRATION_CANDIDATE` lacks approved migration.
- GoldenGate registered deployment is ambiguous or checkpoint/trail position unknown.
- PKI trustpoint fingerprint differs, approved CA not established or TLS verification fails.
- Source/target data parity differs with potential duplicate/replay implications.
- A required MAIN job failed/skipped and an operator proposes bypassing Phase 6F.
- A real customer/production dataset would be modified under a POC procedure.

---

## 13. Operational validation and shift handover

### 13.1 Daily checks — proposed operating checklist

| Check | Expected evidence | Frequency note |
| --- | --- | --- |
| Correct cluster/runtime inventory | Four enabled DEV runtimes across two logical pipelines, unless changes approved | Suggested daily / per change; **not approved SLA** |
| Argo CD parent/child state | ApplicationSet-owned Application synced and healthy | Suggested per change |
| StatefulSet/CSI/EFS | Ready pods, original PVC bound, no unapproved mount drift | Suggested daily |
| GoldenGate process health | Service Manager, Admin/Dist/Recv, Extract/Replicat process status and lag | DBA/ops agreed cadence needed |
| Monitor collector | `/healthz`, `/readyz`, fresh LEASE/STATE, correct registry entries | Suggested daily; stale threshold 120 sec |
| Actual logs | Recent CloudWatch runtime and monitor events, no Fluent Bit drops | Verify timestamps rather than group existence |
| Container Insights | Actual nonstale EKS/node metrics | Agent presence alone insufficient |
| Custom metrics | Both switches, current datapoints and correct metric dimensions | Disabled is an explicit state; not a failure if not yet approved |
| Alerts / notifications | Actual delivered/tested alarm plus on-call acknowledgment | **Not yet implemented/verified** |
| Data parity | Approved synthetic SQL test or DBA validation matching business requirements | Do not execute mutating SQL without approval |
| Backup/restore readiness | Backup success and tested restore evidence | Formal retention/RPO/RTO policy pending |

### 13.2 Post-change validation gates

After a legitimate deployment or incident correction:
1. Verify correct GitHub workflow run/commit and required internal job results.
2. Verify EKS/Argo resources and owners, especially shared namespace, ServiceAccounts and runtime ApplicationSets.
3. Confirm original EFS/PVC identity and correct CSI secret mounts.
4. Confirm GoldenGate Service Manager registration and HTTPS route identity, CA trustpoints and process status.
5. Confirm current monitor state with fresh lease and proper process discovery.
6. Confirm actual container logs/infrastructure/custom metrics where enabled.
7. When replication behavior was affected, **DBA runs separate synthetic data parity test and checks checkpoints**. Phase 6 generic acceptance alone is insufficient.
8. Attach sanitized before/after evidence and close change only with the accountable owner.

### 13.3 Shift handover record

At shift change or incident transfer, document the environment, incident identifier and time range (with timezone), affected pipeline/runtime IDs, last verified workflow run and commit, and the current problem.

Include the read-only diagnostic evidence, any confirmed data-integrity risk, EFS/PVC identity checks, authorized remediation and corresponding change reference. Name the current accountable operations or DBA team and summarize the observed post-change validation. Do not record credentials, customer data or inaccessible assumptions as facts.


---

## 14. Incident record and evidence templates

### 14.1 Evidence capture register

| ID | Evidence to preserve | Purpose |
| --- | --- | --- |
| OPS-01 | Manager-approved incident ticket/CRQ, timestamps, operator and impact | Change/incident audit |
| OPS-02 | MAIN/phase job results, approved commit and governance input (reason redacted) | Separate Validate, Deploy and exception paths |
| OPS-03 | Argo CD ownership classifier / ApplicationSet child and UID | Distinguish OWNED, BROKEN and migration candidate |
| OPS-04 | Runtime Pod/StatefulSet service account/image/Events, sensitive fields redacted | Kubernetes/identity diagnosis |
| OPS-05 | EFS FS ID/token/tags, PVC UID/PV/StorageClass/CSI AP before and after | Persistent state continuity |
| OPS-06 | GoldenGate actual registered name, server/route and CA trustpoint fingerprints | Service Manager and PKI correctness |
| OPS-07 | Extract/Replicat reports, trail/checkpoint positions, WebSocket Distribution/Receiver paths | Replication recovery facts |
| OPS-08 | Source and target SQL parity evidence for synthetic test ID | Independent CDC correctness |
| OPS-09 | Monitor `/readyz`, fresh LEASE/STATE and discovery, without secret values | Current monitoring signal |
| OPS-10 | Fluent Bit and OTel pod metadata plus real CloudWatch log/metrics datapoints | Actual telemetry delivery |
| OPS-11 | Backup/restore and node-drain test log with approved targets | Distinguish untested from tested resilience |
| OPS-12 | Final RCA, timeline, authorization, follow-up PR and owner sign-off | Auditable closure |

### 14.2 Minimum incident report fields

Record **what was observed** (with timestamps), **what was verified**, **what was only assumed**, **what changed**, and **who authorized that change**. For CDC incidents, include source/target query parity and before/after process/trail/checkpoint evidence. A screenshot of a green monitor dashboard is **not sufficient** without freshness and data-plane checks.

### 14.3 Privacy and publication

Keep real customer data and credentials out of the POC. Before pasting evidence into Confluence, redact internal hostnames as required by ADCB classification, AWS account/role identifiers, private key content, Secrets Manager payloads, source/target DB logins and potentially sensitive logs. Attach approved internal evidence in access-controlled locations only.

---

## 15. Manager POC requirements and production gaps

The supplied manager document explicitly calls for **container recovery after pod restart/rescheduling, no unacceptable data loss/lag, monitoring dashboards/logs/alerts, backup/restore, rollback, security testing and a production go/no-go recommendation**. A successful deployment validates only part of that set.

| Manager requirement | Current implementation/evidence | Remaining acceptance |
| --- | --- | --- |
| Kubernetes/GoldenGate health after restart | Runtime StatefulSet + preserved EFS design; source startup resolver | Controlled restart/reschedule test still pending |
| Trail/checkpoint durability | Protected EFS/PVC and state-aware removal | Verified backup/restore and replay after fault pending |
| Centralized logs | Fluent Bit DaemonSet with corrected two-input routing | Post-fix actual ingestion and retention/KMS evidence pending |
| EKS metrics and process monitoring | OTel metrics, passive REST/DynamoDB monitor | Actual full telemetry and Receiver Path inventory gaps |
| Lag/ABEND and operational alerts | Process monitoring and gated metric publication | SNS/on-call delivery not proven; alert seed disabled |
| Functional CDC data parity | PG→SQL Server ID1001 INSERT/UPDATE/DELETE PASS | Oracle→PostgreSQL, scale and concurrency pending |
| Secure networking/identity | IAM/IRSA/CSI, internal ALB, CA trust registration | Security/PKI audit, live strict DB alias verification pending |
| Backup, DR and rollback | Guarded deployment/state protection, proposed recovery matrix | Formal restore/rollback/cutover drills not performed |
| Performance/availability | GoldenGate process/transport stats, active runtime and monitor | Sustained benchmark, SLO, load, failover RPO/RTO pending |
| Production recommendation | POC infrastructure and one functional CDC route | **Production approval is not established** |

### 15.1 Open risk register

| ID | Risk | Accountable follow-up |
| --- | --- | --- |
| **OPS-REC-01** | Restart/node drain/process replay has no controlled accepted test result | GoldenGate DBA + EKS platform |
| **OPS-REC-02** | EFS backup/restore/PVC access-point reuse not formally rehearsed | Storage + DBA |
| **OPS-SEC-01** | Terraform secret state migration and recovery-window design need review | Terraform/InfoSec |
| **OPS-SEC-02** | Strict DB CA hostname verification and independent root fingerprint approval pending | DBA/PKI |
| **OPS-OBS-01** | CloudWatch log ingestion post-fix, CMK/retention and metric datapoints pending | Observability/security |
| **OPS-OBS-02** | Alarm/SNS/on-call delivery not demonstrated | On-call/monitor owner |
| **OPS-MON-01** | Receiver Path not separately inventoried in passive process UI | Monitor engineering team |
| **OPS-CDC-01** | Oracle→PostgreSQL CDC not tested | GoldenGate DBA/DB SMEs |
| **OPS-GOV-01** | MAIN Terraform override defaults true in reviewed source baseline | Corporate DevSecOps/change owner |
| **OPS-APP-01** | Bank-approved SLA, CRQ references, escalation contacts and formal production runbooks missing | Project operations sponsor |

---

## 16. Source references, diagram register and history

### 16.1 Architecture diagrams in this chapter

| Figure | Repository SVG | Purpose |
| --- | --- | --- |
| 1 | **`diagram-a9-operations-triage.svg`** (Confluence link target: `assets/diagrams/diagram-a9-operations-triage.svg`; link after page creation) | Read-only incident triage and owning-team handoff |
| 2 | **`diagram-b9-state-safety.svg`** (Confluence link target: `assets/diagrams/diagram-b9-state-safety.svg`; link after page creation) | EFS/PVC/CSI storage identity and lifecycle protection |
| 3 | **`diagram-d9-operational-observability.svg`** (Confluence link target: `assets/diagrams/diagram-d9-operational-observability.svg`; link after page creation) | Control-plane/GoldenGate/data-parity monitoring layers |
| 4 | **`diagram-c9-recovery-decision.svg`** (Confluence link target: `assets/diagrams/diagram-c9-recovery-decision.svg`; link after page creation) | Recovery classification and explicit stop/escalation conditions |

The diagrams are **logical engineering guidance**, not low-level network documentation or recorded recovery evidence. All are actual repository-hosted SVG files using the established restrained white/navy/teal style. Export bank-approved versions for Confluence as required.

### 16.2 Implementation source index

**Source reference**

- **`.github/workflows/00-main-goldengate-orchestrator.yaml`** — MAIN action/inputs, six-phase gating and DEV EFS AP cleanup
- **`automation/phases/phase1/phase1_readiness.py`** — Live EKS/OIDC preflight, EFS identity protection, lifecycle guards
- **`automation/phases/phase1/managed_efs_inventory_guard.py`** — Fail-closed EFS ownership/creation token reconciliation
- **`automation/phases/phase1/efs_access_point_cleanup.py`** — Narrow authorized CSI access-point cleanup validator
- **`.github/workflows/10-sub-iam-secrets.yaml` and `envs/dev/*.tf`** — Corporate Terraform, AWS IAM/EFS/secret/DynamoDB/CloudWatch prerequisites
- **`automation/phases/phase3/argocd_state.py` and `argocd_acceptance.py`** — Argo CD ownership and strict post-reconcile verification
- **`automation/phases/phase4/platform_state.py`, `observability_state.py`, `platform_acceptance.py` and `observability_acceptance.py`** — Platform/OTel owner/readiness contracts
- **`helm/goldengate-platform/templates/fluent-bit-*.yaml`** — Runtime/monitor stdout/stderr log routing, privileges and buffering
- **`helm/goldengate/templates/runtime-statefulset.yaml` and `runtime-pvc.yaml`** — StatefulSet startup/init and PVC anti-prune/delete
- **`automation/phases/phase5/runtime_state.py`** — Runtime ABSENT/OWNED/BROKEN/MIGRATION_CANDIDATE and protected PVC
- **`automation/phases/phase5/runtime_acceptance.py`** — All-active runtime parent/child, storage, CSI and ingress health
- **`automation/phases/phase5/phase5_runtime.py` and `ca_trust.py`** — Runtime reconciliation/removal, identity resolution and CA registration
- **`monitoring/monitor/collector.py` and `monitor.py`** — Passive GoldenGate REST, DynamoDB lease/STATE, readiness and portal
- **`automation/orchestration/end_to_end_acceptance.py`** — Phase 6 generic process safety distinct from DBA CDC proof
- **`automation/phases/phase6/phase6_final.py`** — Strict mode-aware success vs legitimately skipped jobs
- **`.github/workflows/80-ops-monitor-metrics-config.yaml`** — Authorized per-runtime CloudWatch metric CONFIG update
- **`.github/workflows/90-ops-observability-artifact-sync.yaml` and `91-ops-ecr-image-sync.yaml`** — Controlled private artifact operations
- **`GoldenGate_EKS_POC_Extracted_Document.docx` and manager reference diagrams** — Original POC goals, rollback/backup, validation, risk and deliverables


### 16.3 Related next chapter

- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 

Other chapters 00–08 are cross-linked in the document control table.

### 16.4 Revision and sign-off

| Version | Date | Description | Status |
| --- | --- | --- | --- |
| **1.0** | 06-Nov-2026 | Microsoft Learn–style operational runbook: glossary and component RACI, incident triage, EKS/GitHub/Argo/CSI/EFS/GoldenGate diagnostics, monitor/log/metrics layers, safe changes, recovery decision tree, four diagrams, incident/evidence templates and manager risk crosswalk | Draft pending cloud, DBA, InfoSec, operations and architecture approval |


---

*This is an evidence-driven diagnostic guide for a DEV POC. No backup restore, node failover, GoldenGate checkpoint movement, database cutover or production rollback procedure is authorized by this document.*


