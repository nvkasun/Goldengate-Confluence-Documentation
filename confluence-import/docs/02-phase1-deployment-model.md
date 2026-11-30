# 02 — Phase 1: Folder-Driven Deployment Model & Validation

> **Oracle GoldenGate on AWS EKS — Implementation Deep Dive**  
> *Canonical environment contract, runtime discovery, deployment-mode selection, fail-closed governance, EKS preflight and stateful EFS protections*

**Document details**

- **Document ID** — GG-EKS-POC-PH1-001
- **Version / baseline** — 1.0 — 05 November 2026
- **Status** — **As-built engineering draft — technical and security review required**
- **Platform** — DEV POC, AWS `eu-west-1`, EKS `gg-poc-dev`
- **Parent documentation** — **00 — Architecture & Implementation Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 — Detailed Solution Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **Implementation reviewed** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; use the approved workflow run to identify the exact deployed revision
- **Corporate run evidence** — 05-Nov-2026, MAIN Deploy run **#92** succeeded (screenshot supplied; corporate SHA/individual preflight detail to attach)
- **Requirements baseline** — Manager's `GoldenGate_EKS_POC_Extracted_Document.docx` and supplied architecture diagrams


> **What this page establishes:** Phase 1 defines what a GoldenGate runtime **is**, whether a workflow may proceed, which environments and runtimes are selected, and which persistent-state changes must be blocked. It does **not** deploy GoldenGate or configure database connections, Extract, Replicat, trails, checkpoints, publication, or Distribution/Receiver Paths.

**Source-versus-evidence rule:** A code path tagged *implemented* means it is present in the reviewed implementation source. A successful corporate MAIN run proves top-level workflow success at that point, **not** that every negative-path guard was independently exercised. All production governance claims require the corporate repository, approval record and logs. The manager's architectural reference with runtime sidecars and a separate alerter is **not** the Phase 1 implementation.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Evidence and original screenshots** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation) · **Publication standard** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation). Architecture diagrams explain the design; only genuine approved screenshots prove an actual test or deployed state.

## Document navigation

**Purpose** (Confluence link target: `#1-purpose-and-architectural-role`; link after page creation) · **System boundaries** (Confluence link target: `#2-phase-1-scope-and-interfaces`; link after page creation) · **Inputs and actions** (Confluence link target: `#3-workflow-trigger-and-operator-input-contract`; link after page creation) · **Canonical model** (Confluence link target: `#4-single-source-of-truth-and-folder-driven-discovery`; link after page creation) · **Implementation sequence** (Confluence link target: `#5-exact-phase-1-execution-sequence`; link after page creation) · **EFS guards** (Confluence link target: `#6-managed-efs-and-storage-safety-contracts`; link after page creation) · **Governance** (Confluence link target: `#7-terraform-governance-approval-and-audit-contract`; link after page creation) · **Outputs** (Confluence link target: `#8-phase-1-output-and-downstream-dag-contract`; link after page creation) · **Validation** (Confluence link target: `#9-reproducible-validation-and-acceptance`; link after page creation) · **Troubleshooting** (Confluence link target: `#10-failure-scenarios-and-safe-response`; link after page creation) · **Evidence** (Confluence link target: `#11-evidence-and-manager-requirements-traceability`; link after page creation) · **Risks** (Confluence link target: `#12-implementation-limitations-and-next-actions`; link after page creation) · **Sources** (Confluence link target: `#13-source-index-and-document-control`; link after page creation)

---

## 1. Purpose and architectural role

### 1.1 Why Phase 1 exists

The manager's POC objectives require a consistent containerized GoldenGate deployment, repeatable GitHub Actions delivery, enterprise IAM and network controls, safe persistence for trails/checkpoints, auditable operational acceptance and rollback/recovery preparation. In a stateful CDC system, deploying an invalid or stale descriptor can be more dangerous than simply failing a Helm release. Incorrect storage identity, incorrect AWS account, silently disabled runtime metadata, and uncontrolled permissions can cause outages or put retained replication state at risk.

Phase 1 centralizes the necessary **fail-before-mutation** decisions before Terraform and application reconciliation. Its job name in the MAIN workflow is:

`Phase 1 | Validate Folder-Driven Deployment Model`

It is implemented in the `validate_model` GitHub Actions job of `.github/workflows/00-main-goldengate-orchestrator.yaml`, delegating its implementation to Python and shell modules rather than duplicating parsing or inventory logic in YAML.

### 1.2 Operating principles

| Principle | Concrete Phase 1 behavior |
| --- | --- |
| Canonical inputs | One non-secret `environment.yaml`; runtime values reside in deterministic `pipelines/<pipeline>/<runtime>/values.yaml` folders |
| Strict validation | Fail on malformed YAML, duplicate YAML keys, forbidden settings, unsupported runtime model or secret-like values |
| Action awareness | Validate, Deploy and narrow EFS-access-point cleanup have distinct contracts and downstream effects |
| Stable identity | Runtime folder name drives canonical runtime ID, Kubernetes naming and EFS creation-token identity |
| No hidden replication automation | Top-level descriptor `replication:` is forbidden, including null/disabled variants |
| Governed cloud access | EKS and EFS live-read checks only in Deploy or authorized cleanup; verify workload account and cluster OIDC |
| Stateful safety | Managed EFS cannot silently disappear because an application runtime is disabled or folder deleted |
| Fail closed | Unsafe storage transitions, unexpected EFS ownership or malformed output contracts prevent downstream changes |
| Traceability | Structured job outputs and a human-readable Phase 1 acceptance summary |

### 1.3 How it fits the six-phase architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-j-phase1-validation-flow.png — Phase 1 execution in the MAIN lifecycle]**

*Figure 1 — Phase 1 combines repository validation, action selection, EFS guards, optional live AWS/EKS preflight and structured outputs. Only an approved Deploy continues to Terraform and the subsequent platform/runtimes phases.*


---

## 2. Phase 1 scope and interfaces

### 2.1 In scope

Phase 1 validates GitHub runner prerequisites, resolves the selected environment, validates canonical configuration and generated IAM policy consistency, computes active runtime inventory, determines effective deployment mode and governance parameters, checks changed/deleted runtime candidates and storage transitions, conditionally verifies live EKS access and EFS inventory, publishes JSON matrices and confirms a mode-aware acceptance contract.

### 2.2 Outside Phase 1

**Capabilitys explained**

- **Terraform resource plan/apply** — Phase 2 / corporate reusable Terraform workflow
- **Argo CD ownership and reconciliation** — Phase 3
- **Shared platform, CSI, Fluent Bit and observability installation** — Phase 4
- **GoldenGate image/chart and StatefulSet convergence, CA trustpoints** — Phase 5
- **Passive GoldenGate monitor and final deployment acceptance** — Phase 6
- **GoldenGate database aliases, CDC processes, trails and paths** — Authorized DBA / GoldenGate operator — independent manual POC operations
- **EFS backup/restore and production-safe decommission** — Separate approved operational/teardown procedure; not implemented by Phase 1


### 2.3 Authoritative files

**Files explained**

- **`envs/dev/environment.yaml`** — Canonical non-secret AWS/EKS/network/IAM/DNS identity
- **`envs/dev/pipelines/<pipeline>/<runtime>/values.yaml`** — Engine/role, enabled flag, per-runtime image/ingress/storage/resource configuration
- **`automation/goldengate-environment.py`** — Strict environment schema, derived values, safe GitHub environment export, deterministic IAM policy generation/check
- **`automation/goldengate-deployment-model.py`** — Strict descriptor parser, runtime inventory/registry and expected managed-EFS inventory
- **`automation/phases/phase1/phase1_readiness.py`** — Mode-aware orchestration, runner state, EKS preflight, EFS checks, canonical outputs and acceptance
- **`automation/phases/phase1/detect-goldengate-deployments.sh`** — Changed/selected/disabled runtime matrix and transition triage; wraps canonical model where applicable
- **`automation/phases/phase1/managed_efs_inventory_guard.py`** — Pure read-only EFS expected/actual classification
- **`automation/phases/phase1/efs_access_point_cleanup.py`** — Narrow DEV cleanup validation and Kubernetes reference screening
- **`.github/workflows/00-main-goldengate-orchestrator.yaml`** — Human workflow inputs, Phase 1 job steps and downstream jobs/conditions
- **`envs/dev/goldengate_inventory.tf`, `envs/dev/efs.tf`** — Terraform-side mirror of the canonical descriptor and persistent storage invariants


The current MAIN workflow is **manual `workflow_dispatch` only**. Although one older internal code comment still describes historical push-mode compatibility, the present workflow does not declare a push trigger; do **not** describe Phase 1 as automatically running on every `envs/dev` push.

---

## 3. Workflow trigger and operator input contract

### 3.1 Entry point

Workflow: **`00 | MAIN | GoldenGate EKS End-to-End Deployment`**

Trigger: `workflow_dispatch` with an operator-controlled environment/action and optional runtime selection. The workflow is concurrency-scoped by repository branch and uses `cancel-in-progress: false` to prevent silent cancellation of an active environment convergence.

### 3.2 Current input schema

| Input | Current declared behavior | Important qualification |
| --- | --- | --- |
| `environment` | Required choice; current option `dev`, default `dev` | No assumption that UAT/PROD is supported by this workflow |
| `action` | Required choice; `validate` (default), `deploy`, `efs-access-point-cleanup` | No `destroy` action exists in the reviewed MAIN workflow |
| `deployment_id` | Optional string, blank by default | Blank = environment-wide active runtime scope; populated = selected runtime scope |
| `terraform_governance_override` | Boolean; **actual code default `true`** | **Known governance concern:** description says normal runs should leave it false |
| `terraform_governance_override_reason` | Optional string; currently pre-filled with a POC justification | Non-empty text required when override enabled; pre-fill is not an authorization record |
| `efs_replacement_authorized_ids` | Optional comma-separated EFS filesystem IDs, normally empty | Exceptional one-time DEV reset/replacement authorization subject to guards |
| `efs_access_point_cleanup_ids` | Optional comma-separated EFS access point IDs, normally empty | Only valid with `action=efs-access-point-cleanup`; does not delete file systems |

**Critical distinction:** `action` defaults to Validate, but `terraform_governance_override` separately defaults to `true` in this mirror. A user selecting Deploy without changing the override input could invoke break-glass behavior. This discrepancy is an explicit remediation item, not silently corrected here.

### 3.3 Mode-specific behavior

| Mode | Core Phase 1 checks | Live AWS/EKS? | EFS access point deletion? | Terraform / runtimes? |
| --- | --- | --- | --- | --- |
| **Validate** | Strict descriptor/environment/IAM checks; runtime/matrix and local safety classification | **No** live EKS/EFS inventory checks | No | No |
| **Deploy** | Above checks + approved governance derivation, EKS/OIDC/Kubernetes API and live managed-EFS inventory | **Yes**, read-only preflight | No normal cleanup | Subsequent approved phases may execute |
| **EFS access-point cleanup** | Repository checks, live EKS/EFS preflight, exact target/access-point ownership and reference validation | **Yes** | Only exact authorized access points; after checks | **No** Terraform or runtime deployment |

“Read-only preflight” means the validation requests do not create/modify EKS/EFS resources; assuming temporary AWS credentials or writing a runner-local kubeconfig is an authentication preparation step. The separate cleanup mode is explicitly **mutating**, but narrowly scoped to EFS access-point cleanup and not a Deploy.

### 3.4 Selected-runtime versus environment-wide execution

`deployment_id=""` means the selection concerns **all enabled descriptors**. Setting a specific runtime ID limits applicable deployment work, subject to the same safety checks and shared infrastructure dependencies. Do not assume single-runtime selection bypasses environment-wide managed-EFS inventory safeguards or means Terraform only contains that one runtime's objects.

The folder-driven registry is the authoritative runtime set. **Current baseline:** two logical pipelines and four enabled runtime descriptors, not four independent manually named jobs.

---

## 4. Single source of truth and folder-driven discovery

### 4.1 Model diagram

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-k-runtime-discovery.png — Canonical GoldenGate deployment discovery and matrices]**

*Figure 2 — `environment.yaml` establishes shared AWS/EKS identity; descriptor directories establish individual runtime identities; strict parsers produce selection/output matrices and prevent stale duplicated configuration.*

### 4.2 Canonical environment contract

`envs/dev/environment.yaml` carries DEV identity: AWS region/workload account, EKS cluster, issuer, namespaces, approved ECR registry, shared DNS/ALB settings, secret names, role names and selected logging/observability values. This file contains **references**, never credential contents.

`automation/goldengate-environment.py` strictly loads it, validates required structures and rejects credential-shaped keys or values; it derives role/ARN values and emits controlled `NAME=value` records for `GITHUB_ENV`. As a second gate, `phase1_readiness.py` validates the received environment format and rejects malformed records/control-character injection. The generated IAM policy JSON in `envs/dev/policies/` must equal the deterministic result of the canonical environment tool; manual drift fails validation.

**Approved local read-only verification examples:**

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check
```

These commands evaluate the checked-out repository. They do not access or modify the EKS cluster.

### 4.3 Runtime descriptor tree and identity

```text
envs/dev/pipelines/
├── repltest-pg-to-mssql-001/
│   ├── gg-postgresql-repltest-001/
│   │   └── values.yaml       # source
│   └── gg-mssql-repltest-001/
│       └── values.yaml       # target
└── repltest-ora-to-pg-002/
    ├── gg-oracle-repltest-002/
    │   └── values.yaml       # source
    └── gg-postgresql-repltest-002/
        └── values.yaml       # target
```

Folder name `<runtime>` is the canonical runtime identity, while `deployment.pipeline` supplies **topology metadata** and `deployment.role` distinguishes source/target. All descriptors use the supported `deploymentModel: singleRuntime`. Onboarding an engine must not require copying the entire MAIN workflow to a fifth hand-coded job.

### 4.4 Representative descriptor fields

This is a **sanitized illustrative excerpt**, not a file to apply directly:

```yaml
deployment:
  enabled: true
  pipeline: repltest-pg-to-mssql-001
  role: source

deploymentModel: singleRuntime

runtime:
  deploymentType: postgresql
  businessDomain: repltest
  containerName: ogg-postgresql
  replicas: 1
  image:
    repositoryName: ogg-postgresql
    tag: "23.26.3.0.6"
  storage:
    u02:
      type: efs
    u03:
      type: emptyDir

persistence:
  enabled: true
  provider: efs
  efs:
    mode: managed
```

The full actual descriptor also configures CSI flags, image pull behavior, management services, ingress routing, monitoring labels, database trust, resource context, EFS StorageClass and lifecycle parameters. **Never copy this excerpt in place of the complete validated descriptor**.

### 4.5 Strict parser and forbidden configuration

The canonical parser `automation/goldengate-deployment-model.py` rejects malformed or duplicate-key YAML and enforces cross-field contracts. Representative invalid shapes include:

| Rejected shape | Why it is rejected |
| --- | --- |
| A top-level `replication:` key — even `null` or `enabled:false` | The former declarative GoldenGate replication automation was retired; process state is now operator-owned |
| Root `enabled:`, `lifecycle.state`, or `runtime.enabled` | `deployment.enabled` is the **only** supported runtime-presence control |
| `runtime.ogg.deploymentName` | The actual registered Service Manager deployment is resolved from retained `/u02` at startup |
| Descriptor-specific `runtime.image.repository` | Full ECR repository derives from shared registry + `repositoryName` |
| Descriptor-specific `global.environment` | Environment identity belongs only in `environment.yaml` |
| Runtime-specific shared IRSA role or admin/TLS secret overrides | Prevent drift from shared platform identity and role-derived credential mapping |
| Descriptor `ingress.hostDomain`, ALB group or cert ARN | These are shared environment invariants, not per-runtime overrides |
| Direct passwords, access tokens, DB URLs or other secret-like keys | Secrets must be referenced through approved secret managers |
| Unsupported `deploymentModel`, role or inconsistent EFS configuration | Prevent invalid deployments and storage identity ambiguity |

**These are infrastructure/runtime metadata checks.** Phase 1 does not inspect or reconstruct the GoldenGate Extract and Replicat configuration persisted in the actual runtime.

### 4.6 Runtime states and output behavior

A descriptor can be enabled (`deployment.enabled: true`), present but disabled (`false`), or physically removed from Git. These states are **not equivalent**:

- Enabled means the runtime belongs to the active inventory.
- Disabled means the application may be selected for controlled removal, but its managed EFS descriptor and storage identity **remain**.
- Physical descriptor deletion is separately evaluated and is blocked for managed-EFS storage unless a future approved decommission model exists.

`goldengate-deployment-model.py` can emit `validate`, `list`, `environment-matrix`, `registry`, `describe`, `shared-secrets`, `runtime-identities` and `managed-efs-inventory` outputs. The managed-EFS expected inventory intentionally includes **both enabled and disabled** descriptors.

---

## 5. Exact Phase 1 execution sequence

The MAIN `validate_model` job runs on the approved GitHub Actions CodeBuild runner and follows this ordered flow, with extra guards under the respective action contract.

| Order | Step in `00-main...` | Implementation / acceptance |
| --- | --- | --- |
| 1 | Checkout repository | Fetch full history (`fetch-depth: 0`) for runtime diff classification |
| 2 | Verify Python/PyYAML | `phase1_readiness.py prerequisites` |
| 3 | Resolve environment | `resolve-environment`; fail on unsafe environment token |
| 4 | Validate folder-driven model | `validate-model`; delegates to `goldengate-deployment-model.py validate` |
| 5 | Validate/load environment | `load-environment`; strict environment file and guarded GitHub environment export |
| 6 | IAM policy consistency | `validate-iam-policies`; deterministic `render-iam-policies --check` |
| 7 | Active runtime state | `active-runtime-state`; canonical registry → active runtime matrix |
| 8 | Effective action | `effective-deploy`; Validate vs Deploy vs authorized cleanup |
| 9 | Terraform governance | `terraform-governance`; strict bool, reason and manual-action derivation |
| 10 | AWS role and EKS preflight, if applicable | Build role and deploy-role assumption; workload account check; EKS ACTIVE/ARN/OIDC; Kubernetes API namespace read |
| 11 | Runtime selection | `detect-deployments`; Git-diff/selected runtime or environment-wide matrices |
| 12 | Managed-EFS deletion guard | `managed-efs-deletion-guard`; physical removal blocked for managed EFS |
| 13 | Storage transition guard | `storage-transition-guard`; unsupported identity migration blocked |
| 14 | Access-point cleanup, only in its mode | `efs-access-point-cleanup`; verify target/AP and K8s references, then exact bounded deletion |
| 15 | Managed-EFS inventory, if applicable | `managed-efs-inventory`; compare expected vs sanitized AWS EFS inventory |
| 16 | Canonical output publication | `publish-outputs`; required keys, booleans/JSON arrays |
| 17 | Phase 1 acceptance | `acceptance`; modes and preflight prerequisites checked, job summary written |

**Important:** The live EKS and EFS steps are conditional; a local Validate action should **not** be described as proving EKS existence, IRSA account access or EFS ownership. Conversely, a Deploy pass proves a successful preflight at the time of execution, not full lifecycle recovery or failover.

### 5.1 Runner-side state and credential handling

The orchestration tool writes non-secret Phase 1 control state to `$RUNNER_TEMP/goldengate-phase1-state.json` (or a local temporary fallback outside CI). The JSON tracks selected environment, selected action/effective mode, active runtime matrix, deployment/removal matrices, override derivation and completion of conditional checks. It is **runner-local execution state**, not AWS persistence and not database transaction state.

Live EKS/EFS preflight assumes a constrained cross-account role via short-lived STS credentials; returned values are masked and passed to the subprocess environment rather than exported into the repository. `kubectl` API access is established after validating workload account and EKS OIDC; Phase 1 reads the known `kube-system` namespace. The tooling may prepare runner-local kubeconfig, but does not apply Kubernetes objects during the preflight.

### 5.2 No runtime process automation

Nothing in this job creates database credential aliases, creates `EPG001` or `RMS001`, populates a PostgreSQL logical publication, writes trail records or configures GoldenGate Distribution/Receiver paths. The end-to-end CDC results proven later on 05-Nov-2026 are separate application-level acceptance, covered in **08 — PostgreSQL → SQL Server CDC** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) when published.

---

## 6. Managed EFS and storage safety contracts

### 6.1 Architecture diagram

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-l-phase1-efs-safety.png — Phase 1 managed EFS safety classification]**

*Figure 3 — Git expected storage identities compared with live AWS-managed EFS tags, creation tokens and state, before Terraform changes. Current managed EFS is durable GoldenGate application state, not a disposable deployment artifact.*

The manager's proposal explicitly calls for persistent GoldenGate trails, checkpoints and configuration. Our POC addresses that with one dedicated managed EFS filesystem per eligible runtime and multiple non-destructive safety controls.

### 6.2 EFS storage modes and identity

| Mode / situation | Phase 1 invariant | Terraform/operations consequence |
| --- | --- | --- |
| `persistence.enabled=true`, provider `efs`, mode `managed` | Descriptor may **not** supply `fileSystemId` | Deterministic token `<environment>-<runtime>-efs`; EFS module owns FS + mounts |
| Mode `existing` | Explicit syntactically valid `fs-...` ID required | App references independently governed existing EFS; separate owner consent required |
| `deployment.enabled=false`, managed EFS | Descriptor still participates in expected managed EFS inventory | Runtime may be disabled; EFS **not automatically decommissioned** |
| Physical removal of managed-mode descriptor | Deletion guard blocks | Restore descriptor or pursue future separately approved decommission process |
| EFS change `managed↔existing`, managed→disabled/non-EFS, or existing-ID replacement | Storage transition guard detects an unsupported identity migration | Revert transition and plan separate migration; not an ordinary release |
| Unexpected existing managed FS/tags/token | AWS EFS inventory guard fails closed | Investigate ownership and Terraform state; do not overwrite or “clean up” arbitrarily |

The `envs/dev/efs.tf` managed-EFS decommission set remains **empty** and includes a precondition requiring it to remain empty. The Terraform code intentionally cannot authorize a normal decommission based solely on Git presence.

### 6.3 AWS-side inventory comparison

`managed_efs_inventory_guard.py` is a pure comparator fed by sanitized `aws efs describe-file-systems` results and expected inventory from `goldengate-deployment-model.py managed-efs-inventory`. It checks:

- Creation-token ownership collisions across visible file systems, including incorrectly or untagged objects.
- `ManagedBy`, `GoldenGateEnvironment`, `GoldenGateDeploymentId`, `GoldenGateStorage=u02` identity completeness and consistency.
- Exact self-consistent creation token derived from environment and deployment ID.
- One file system per managed runtime (duplicate runtime identity rejected).
- Unsafe EFS lifecycle values (`deleting`, `deleted`, `error`) and unexpected/orphaned runtime EFS file systems.
- Authorized replacement IDs: proper syntax, bounded count, membership, expected old identity and lifecycle/ownership checks.

**Do not assume “no AWS EFS found” is always a failure:** a genuinely new enabled runtime may have no filesystem yet; Terraform can create it after the checks pass. Conversely, an unrecognized previously managed filesystem is not silently ignored as harmless.

### 6.4 Explicit EFS replacement and access-point cleanup

A limited one-time **DEV-only** exception is available to deal with stale EFS creation-token/storage identities, but it is heavily scoped:

1. Authorized filesystem IDs must be supplied, valid, and correspond to GoldenGate-managed filesystems of the current environment/runtime.
2. The existing filesystem must have the relevant stale token and be in a supported state; a canonical current-token filesystem is not eligible for replacement.
3. The replacement precondition checks that relevant EFS access points have been removed where required and that no unsafe Kubernetes references remain.
4. The separate `action=efs-access-point-cleanup` path validates exact access-point IDs, CSI ownership, live EFS inventory and Kubernetes object references. It **deletes access points only**, not the filesystem, and performs **no Terraform deployment**.
5. Every such action needs an auditable operator authorization/change record; passing the implementation's input validation does not mean an ADCB CAB approval exists.

Do not turn an exception into a generic “cleanup” workflow or recommend running it merely because a normal plan fails. These gates protect existing `/u02` trails/checkpoints and must not be bypassed to turn a workflow green.

### 6.5 Guard outcome decision matrix

| Condition | Current documented outcome |
| --- | --- |
| New runtime; valid model; no conflicting managed EFS | **Permit preflight**; Terraform may provision new filesystem |
| Existing runtime unchanged; matching EFS tags/token | **Permit** |
| Disabled runtime descriptor retained | **Permit application-level disable**; EFS preserved |
| Physically removed managed-EFS descriptor | **Block** |
| Changed storage provider/mode or existing FS identity | **Block** |
| Managed FS duplicate identity, malformed ownership tag or unexpected orphan | **Block** |
| Authorized, isolated stale access point under cleanup action | **Conditional narrow cleanup only**, no filesystem deletion and no Terraform |
| Incomplete/malformed AWS inventory response | **Block** rather than treating response as empty |

---

## 7. Terraform governance, approval and audit contract

### 7.1 Reviewed behavior

`terraform_governance_override` is derived centrally by `phase1_readiness.py terraform-governance`. When true on a manual run, the tool requires a non-empty reason and forwards the authorized override value/reason to the corporate Terraform chain. The implementation notes that the override leaves non-compliance recorded and cannot waive required manual approval.

**Architecture/security finding:** The checked `00-main-goldengate-orchestrator.yaml` declares:

```yaml
terraform_governance_override:
  type: boolean
  default: true
```

Yet its description says **“Leave false for normal execution.”** The justification input also has a non-empty default text. Therefore **the current defaults do not enforce an explicit operator opt-in for break-glass**. A reason being present does not establish an approved change ticket or legitimate exception. The successful corporate run #92 displayed `governance-override=true`, and the source code alone cannot establish the actual corporate policy attestation.

### 7.2 Required governance resolution

**GOV-01 — Review priority:** Compare the deployed corporate workflow definition with the reviewed source baseline, review the authorized override reason/approval and, through a normal PR/change process, change the override default to `false` and require an explicit, current rationale for exceptional use. Do not patch the deployment repository as a side effect of documentation changes.

### 7.3 Other workflow permissions

The MAIN workflow uses `id-token: write` for AWS OIDC role assumption and read-only checkout privileges, with only necessary additional job-specific permissions. Phase 1's runner obtains build-account credentials and conditionally assumes a workload-account deploy role for preflight. Authentication, authorization and approval are **separate layers**; having a valid AWS IAM role does not itself authorize a production-impacting change.

---

## 8. Phase 1 output and downstream DAG contract

### 8.1 Published job outputs

Phase 1 exposes structured outputs consumed by subsequent workflow jobs. The names are documented here because they are part of the interface contract:

| Output | Meaning |
| --- | --- |
| `selected_environment` | Validated environment token |
| `effective_deploy` | Literal boolean string controlling whether Deploy phases may run |
| `has_active_deployments` | Whether canonical registry contains enabled runtime descriptors |
| `active_runtime_matrix` | JSON list of active runtimes for per-runtime downstream actions |
| `has_changes` | Whether deployment selection identifies work |
| `deployment_matrix` | Selected runtime JSON matrix |
| `has_deletions` | Whether removal/disable candidates exist |
| `deletion_matrix` | Candidate removals, with reasons and storage-mode metadata |
| `has_storage_transition_violations` | Boolean safety classification |
| `storage_transition_violations` | JSON details of unsafe storage identity changes |
| `terraform_governance_override` | Validated derived boolean governing Terraform exception |
| `terraform_governance_override_reason` | Validated reason, empty when override off |
| `efs_replacement_authorized_ids` | Exceptional validated EFS ID scope from inventory step |

Matrices are generated from canonical logic and emitted as safe GitHub Actions values; the job validates literal booleans and JSON-array shapes and fails on missing outputs.

### 8.2 Downstream behavior

- **Phase 2:** `terraform_sync_once` runs only if `validate_model` succeeded and `effective_deploy == true`; governance and replacement scope are forwarded from Phase 1, not recomputed.
- **Phase 3:** Argo CD ownership/reconciliation is gated on Phase 1 Deploy mode and successful Terraform prerequisite phase.
- **Phases 4/5:** Shared platform and runtimes are conditionally chained; wrapper workflows use explicit `always()` / exact needs status handling to preserve fail-closed final reporting.
- **Phase 6:** Receives mode and earlier job-status outputs to distinguish actual failures from intentional skips rather than claiming acceptance on a skipped upstream job.
- **Validate / cleanup:** No runtime deployment permitted, regardless of runtime matrix content.

Phase 1 acceptance writes a readable GitHub job summary including environment, mode, active runtime count, selected work, removals, EKS prerequisite status, managed EFS safety and final pass/fail.

### 8.3 Simplified implementation contract

```text
MAIN workflow_dispatch
    |
    v
validate_model / Phase 1
    |-- canonical environment + descriptor + IAM checks
    |-- active/selected/deletion matrices
    |-- mode-aware governance
    |-- Deploy or Cleanup only: EKS/OIDC + AWS-side EFS preflight
    |-- storage and deletion guards
    |-- publish outputs and acceptance
    |
    +-- Validate: stop after repository validation / no Terraform
    +-- EFS cleanup: exact scoped access-point operation / no Terraform
    +-- Deploy and PASS:
            Phase 2 Terraform
                 -> Phase 3 Argo CD
                 -> Phase 4 Platform/observability/secrets
                 -> Phase 5 GoldenGate runtime/CA
                 -> Phase 6 Monitor/final acceptance
```

---

## 9. Reproducible validation and acceptance

### 9.1 Non-destructive repository checks

The following commands can be run from the **checked-out repository root** on an approved workstation/CI runner with Python 3 and PyYAML. They inspect repository configuration only; they do not need AWS credentials.

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check

python3 automation/goldengate-deployment-model.py --environment dev validate
python3 automation/goldengate-deployment-model.py --environment dev list
python3 automation/goldengate-deployment-model.py --environment dev environment-matrix --deploy false
python3 automation/goldengate-deployment-model.py --environment dev managed-efs-inventory
```

**Command behavior:** `environment-matrix --deploy false` prints canonical runtime selection JSON in a validation-oriented mode; it does not launch the workflow. `managed-efs-inventory` prints the expected inventory **from Git**, not an actual AWS account EFS inventory.

### 9.2 Approved CI checks

For a full Phase 1 CI validation, use the MAIN `workflow_dispatch` interface and select `action=validate`. For Deploy, use the approved engineering change process and confirm all GitHub inputs, especially governance override and EFS exception fields, before starting. Do not use the EFS cleanup action without storage-owner authorization and non-destructive Kubernetes/EFS reference evidence.

### 9.3 Expected positive acceptance criteria

| Test | Expected result | Status at documentation baseline |
| --- | --- | --- |
| Valid canonical DEV configuration | Strict environment schema succeeds | **Implemented; corporate run success supports successful execution** |
| Four active runtimes from two pipelines | Canonical registry lists four, exact names match descriptors | **Implemented and live runtime inventory demonstrated** |
| IAM render/check | Committed policies match derived environment model | **Implemented; isolated stdout proof to attach** |
| Validate action | No live AWS/EKS inventory work, no Terraform/Argo runtime mutation | **Source behavior verified; separate manual Validate screenshot pending** |
| Deploy action | Read-only live EKS/OIDC/API and AWS EFS inventory checks before Terraform | **Source behavior verified; corporate Phase 1 log evidence to attach** |
| Unsupported storage transition | Fails Phase 1 before Terraform | **Guard implemented; negative-test execution evidence pending** |
| Disabled managed runtime | Application may be disabled without implicit EFS deletion | **Guard implemented; controlled disable proof pending** |
| Physical managed-EFS descriptor deletion | Fails closed | **Guard implemented; controlled negative-test evidence pending** |
| Missing/malformed/foreign EFS ownership | Fails closed | **Guard implemented; controlled negative-test evidence pending** |
| Phase 1 outputs accepted by downstream jobs | Correct booleans/JSON matrices and job dependencies | **Successful corporate environment-wide MAIN run #92; detailed artifact pending** |

### 9.4 Phase 1 verification evidence

The successful environment-wide deployment establishes that the Phase 1 orchestration completed in the recorded POC workflow, but the complete corporate job transcript and approval trail are not included in this documentation.

The Phase 1 operator validates the canonical runtime inventory, environment identity, OIDC/EKS access, managed EFS ownership and governance decision before any dependent Terraform step. Negative tests for malformed descriptors, foreign EFS or unauthorized lifecycle transitions are safeguards implemented in code; their separate execution records are not asserted as completed.

Refer to the **evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation) and the **final POC assessment** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) for the evidence boundary and outstanding approvals.


---

## 10. Failure scenarios and safe response

| Symptom / failure | Likely code-level category | Safe response |
| --- | --- | --- |
| Duplicate YAML mapping keys / malformed descriptor | Strict YAML loader, schema validation | Fix Git descriptor; rerun Validate; no runtime mutation |
| `replication:` / `runtime.enabled` rejected | Retired descriptor schema copied from old implementation | Remove forbidden legacy metadata; **do not add back automatic replication configuration** |
| IAM policy drift | `render-iam-policies --check` differs from environment contract | Regenerate through approved tooling/PR, review changed role scope, rerun |
| No active runtimes | `deployment.enabled=false` or descriptors absent | Confirm intended presence; do not create dummy runtime just to make count nonzero |
| Incorrect AWS account or EKS OIDC | EKS live preflight identifies mismatch | Check expected environment identity, role/access and actual cluster; fail closed |
| EKS API `kube-system` read fails | Runner Kubernetes authorization/network issue | Repair approved network/identity; no privilege bypass |
| Managed EFS file system appears orphaned | Unexpected tagged runtime/storage identity in live AWS | Reconcile canonical descriptor, Terraform state and owner tags before any deletion |
| Managed↔existing EFS transition blocked | Forbidden storage migration | Revert descriptor and plan approved migration with backup/rollback |
| Managed filesystem descriptor physically removed | Deletion protection | Restore descriptor and retain EFS; separate decommission not yet available |
| EFS AP cleanup fails Kubernetes-reference check | Claim/PV/StatefulSet/Application still points to target | Stop; investigate dependencies, do not force remove live access point |
| Governance override enabled by default | Incorrect UX/default versus intended policy | Escalate as GOV-01; correction via approved PR, not an ad hoc override of the control |
| Downstream phases skipped after Phase 1 | Action Validate/cleanup, effective_deploy false, or Phase 1 failed | Inspect job outputs and summary; do not equate intentional skips with deployment failure |
| Corporate code differs from mirror | Source of truth discrepancy | Compare corporate SHA/run artifacts; update documentation to observed corporate behavior |

### 10.1 Explicitly prohibited shortcuts

Never delete or recreate a managed EFS filesystem, reset GoldenGate `/u02`, drop logical slots, truncate trails, edit checkpoint positions, falsify a healthy EFS inventory, or disable validations simply to force Phase 1 green. The problem must be diagnosed and resolved at its authoritative layer.

### 10.2 Restoration and rollback boundary

Phase 1 can reject a new Git configuration **before** a downstream mutation. It is **not** a rollback tool that can restore previously lost trail data, regenerate source DB logical history or reverse an approved Terraform change. Any correction to underlying AWS/EFS or GoldenGate process state requires the relevant accountable owner and a separate tested runbook.

---

## 11. Evidence and manager requirements traceability

| Manager POC requirement | Phase 1 contribution | Evidence / limitation |
| --- | --- | --- |
| Repeatable GitHub Actions CI/CD | Manual MAIN workflow, mode-aware selection and canonical outputs | Corporate run #92 proves environment-wide workflow succeeded |
| Infrastructure configuration as code | Environment contract and IAM policy drift check | Code implementation; individual Terraform outcomes in Phase 2 page |
| Secure IAM/RBAC and approved network access | Correct target role/account, EKS/OIDC/Kubernetes read preflight | Implemented; formal least-privilege review separate |
| Persistent state for trails/checkpoints/config | Managed-EFS deletion, transition and inventory controls | Code-verified safeguards; restart/restore test pending |
| Controlled rollback/decommission | Storage identity gates and fail-closed preconditions | Preventive safety only; operational rollback remains Phase 9 document |
| New runtime onboarding | Folder-driven descriptor model and dynamic output matrix | Four existing runtimes proven; fifth-runtime onboarding not yet accepted |
| Auditability | Mode, override, per-phase job summary and deterministic outputs | Corporate approval reason and run log attachment pending |
| Replication success | Phase 1 intentionally does **not** configure database replication | Data-plane proof belongs to dedicated CDC test child page |
| Recovery and scaling | Phase 1 guards dangerous state transitions | Does **not** prove node failover, RTO/RPO or performance |
| No customer/production test data | DEV runtime topology metadata | Synthetic-only enforcement depends on actual database/test governance beyond Phase 1 |

### 11.1 Deviations from manager's conceptual diagrams

The manager's GoldenGate pod illustration contains utility-sidecars and Fluent Bit sidecars, illustrates Kafka/DAA and a separate alerter, and suggests a broader automated topology-as-data mechanism. The deployed Phase 1 contract instead discovers infrastructure/runtime descriptors, rejects a `replication:` declaration, and treats DBA processes as opaque persistent state. It relies on a shared separate monitor and platform Fluent Bit DaemonSet **outside** the GoldenGate pod, and does not deploy a POC Kafka path as part of this phase.

The manager's AWS architecture proposal provides contextual account/network/observability targets. Actual AWS resource ownership and connectivity must come from the reviewed repository and enterprise-approved diagrams, not from copying the proposal's conceptual arrows into production truth.

---

## 12. Implementation limitations and next actions

| Item | Current condition | Required decision/test |
| --- | --- | --- |
| **GOV-01 — HIGH priority** | `terraform_governance_override` defaults true, contrary to stated normal-use direction; reason pre-filled | Confirm corporate workflow, update to false-by-default under approved change, record override attestation |
| **EFS-01** | Managed EFS destruction is deliberately unsupported in normal GitOps lifecycle | Design separately governed, backup-aware teardown with DB/operator validation; do not weaken current guard |
| **TEST-01** | Corporate workflow success exists but isolated negative-path screenshot/evidence set not attached | Execute safe unit/fake-AWS guard cases and archive results |
| **TEST-02** | Validate-only CI and selection-specific use cases not separately evidenced here | Capture explicit Validate and selected-runtime job summaries |
| **OWN-01** | Named owners and incident authorization matrix not established in this document | Map cloud, DBA, platform, security and storage approvers |
| **ENV-01** | DEV only in current MAIN environment choice | Avoid implying production deployment; design promotion gates separately |
| **DOC-01** | Corporate workflow SHA and individual run logs not yet attached | Link exact corporate commit, change ticket, governance decision and Phase 1 summary |
| **SEC-01** | Role/OIDC logic is present, not a completed security certification | Review least privilege, policy generation, caller scope and attestation |

### 12.1 Definition of done for documentation page 02

**Technical draft completed:** The exact model, action contract, strict parsing, mode-aware preflight, storage safety controls, governance behavior and downstream outputs have been explained from source. Three image diagrams are embedded. 

**Publication acceptance pending:** Attach the approved corporate Phase 1 evidence and security/change approvals, confirm final reviewer names, and reconcile any differences between the corporate deployed code and the reviewed implementation code. Do not mark the page as bank-approved until these are supplied.

---

## 13. Source index and document control

### 13.1 Architecture diagram register

| Diagram | Embedded repository image | Purpose |
| --- | --- | --- |
| Figure 1 | **`diagram-j-phase1-validation-flow.svg`** (Confluence link target: `assets/diagrams/diagram-j-phase1-validation-flow.svg`; link after page creation) | Repository validation, action routing, output acceptance |
| Figure 2 | **`diagram-k-runtime-discovery.svg`** (Confluence link target: `assets/diagrams/diagram-k-runtime-discovery.svg`; link after page creation) | Canonical environment, runtime descriptors and output matrices |
| Figure 3 | **`diagram-l-phase1-efs-safety.svg`** (Confluence link target: `assets/diagrams/diagram-l-phase1-efs-safety.svg`; link after page creation) | Storage identity, AWS-side inventory and fail-closed EFS protection |

All diagrams follow the common white/navy/teal professional documentation theme. Confluence final exports can replace the repo-managed SVGs once independently reviewed.

### 13.2 Source reference index

| Area | Repository path |
| --- | --- |
| MAIN Phase 1 job and inputs | `.github/workflows/00-main-goldengate-orchestrator.yaml` |
| Phase 1 orchestration / modes / outputs | `automation/phases/phase1/phase1_readiness.py` |
| Canonical environment | `envs/dev/environment.yaml` |
| Environment parser and IAM policy compiler | `automation/goldengate-environment.py` |
| Canonical runtime descriptor model | `automation/goldengate-deployment-model.py` |
| Runtime selection / diff classification | `automation/phases/phase1/detect-goldengate-deployments.sh` |
| EFS expected/actual guard | `automation/phases/phase1/managed_efs_inventory_guard.py` |
| Narrow EFS AP cleanup validator | `automation/phases/phase1/efs_access_point_cleanup.py` |
| Terraform state/storage mirror | `envs/dev/goldengate_inventory.tf`, `envs/dev/efs.tf` |
| Relevant tests | `automation/phases/phase1/tests/` and canonical model/environment test modules |
| Manager background | `GoldenGate_EKS_POC_Extracted_Document.docx` and approved diagrams (reference only) |

### 13.3 Linkage to the rest of the Confluence set

- **00 — Oracle GoldenGate EKS Architecture & Implementation** (Confluence link target: `00-overview.md`; link after page creation)
- **01 — Executive & Detailed Solution Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **03 — Phase 2 AWS Infrastructure & Prerequisites** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation)
- **04 — Phase 3 Argo CD & GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) 
- **05 — Phase 4 Platform, Security & Observability** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) 
- **06 — Phase 5 GoldenGate Runtime Deployment** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) 
- **07 — Phase 6 Monitoring & Final Acceptance** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) 
- **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) 
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 


### 13.4 Revision history

| Version | Date | Summary | Status |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Phase 1 implementation documentation, strict descriptor contract, three diagrams, mode-aware preflight, EFS fail-closed guards, governance and requirements mapping | Engineering draft; sign-off pending |

---

*This page is source-controlled documentation. As the workflow evolves, update the implementation SHA, the exact approved corporate inputs, the storage governance contract and the evidence matrix rather than silently repurposing a previously signed-off diagram.*


