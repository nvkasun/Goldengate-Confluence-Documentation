# 06 — Phase 5: Oracle GoldenGate Runtime Deployment

> **Oracle GoldenGate on AWS EKS — implementation guide and architecture reference**  
> How runtime descriptors become safely managed GoldenGate StatefulSets, with private ECR/Helm OCI delivery, ApplicationSet reconciliation, EFS-backed state, AWS Secrets Manager CSI integration, registered-deployment identity resolution, and idempotent enterprise CA trust registration.

**Document details**

- **Document ID** — GG-EKS-POC-PH5-001
- **Version / baseline** — **1.0 — 05 November 2026**
- **Documentation status** — **Engineering implementation draft — architecture, cloud platform, GoldenGate DBA and security sign-off pending**
- **Environment** — DEV POC, AWS `eu-west-1`, EKS `gg-poc-dev`, namespace `goldengate-dev`
- **GoldenGate runtime version** — `23.26.3.0.6` in reviewed runtime descriptors; Oracle GoldenGate for PostgreSQL, SQL Server and Oracle
- **Code baseline** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; use the approved workflow run to identify the exact deployed revision
- **Corporate deployment reference** — Successful MAIN six-phase run **#92**, 05-Nov-2026, user-provided evidence; exact corporate source SHA and job logs require attachment
- **Manager references** — `GoldenGate_EKS_POC_Extracted_Document.docx`; existing 19c PROD/DR, conceptual GoldenGate pod and AWS multi-account architecture diagrams
- **Parent / preceding chapters** — **00 — Solution Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 — Detailed Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) · **02 — Phase 1** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) · **03 — Phase 2** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) · **04 — Phase 3** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) · **05 — Phase 4** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation)


> **Source-of-truth and scope:** This page documents the **implemented** runtime deployment model, not an imagined GoldenGate installation. The manager's drawing with utility, logging and alerting sidecars was a reference proposal; the current POC uses **one vendor GoldenGate main container per pod plus one preparation init container**, separate platform Fluent Bit, a separate monitor, and **operator-managed** Extract/Replicat processes. Successful runtime deployment is not itself evidence that a database transaction was replicated.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication and real screenshot requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Original evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Explanatory SVG diagrams are not substitutes for live evidence.

**CDC transport evidence clarification (06-Nov-2026):** The genuine receiver screenshot `image(20261105-171713).png` labels **Transfer Protocol: WS** and shows a port-443 endpoint. It supports WebSocket traffic and target trail writes; it does **not by itself establish WSS/TLS end-to-end or certificate validation**. Verify GoldenGate Distribution path security, ALB termination and the receiver endpoint separately before making a TLS compliance claim.

## Quick navigation

**Purpose and prerequisites** (Confluence link target: `#1-purpose-prerequisites-and-architecture-boundaries`; link after page creation) · **Terminology** (Confluence link target: `#2-terminology-for-new-engineers`; link after page creation) · **Lifecycle** (Confluence link target: `#3-four-job-phase-5-runtime-lifecycle`; link after page creation) · **Inventory** (Confluence link target: `#4-deployed-goldengate-runtime-inventory`; link after page creation) · **Artifact delivery** (Confluence link target: `#5-runtime-image-and-helm-oci-delivery`; link after page creation) · **StatefulSet anatomy** (Confluence link target: `#6-statefulset-and-service-architecture`; link after page creation) · **Storage** (Confluence link target: `#7-efs-pvc-and-goldengate-state-protection`; link after page creation) · **Secrets** (Confluence link target: `#8-secrets-store-csi-and-administrative-identity`; link after page creation) · **Registered name** (Confluence link target: `#9-persistent-service-manager-registration-and-nginx-routing`; link after page creation) · **CA trust** (Confluence link target: `#10-enterprise-ca-trustpoint-registration`; link after page creation) · **ApplicationSet** (Confluence link target: `#11-argo-cd-applicationset-and-runtime-presence`; link after page creation) · **Strict acceptance** (Confluence link target: `#12-strict-runtime-acceptance-for-phase-5d`; link after page creation) · **Runbooks** (Confluence link target: `#13-operational-checks-and-troubleshooting`; link after page creation) · **Traceability** (Confluence link target: `#14-manager-poc-requirements-traceability`; link after page creation) · **Risks** (Confluence link target: `#15-known-limitations-and-production-readiness`; link after page creation) · **References** (Confluence link target: `#16-implementation-references-and-change-history`; link after page creation)

---

## 1. Purpose, prerequisites and architecture boundaries

### 1.1 Why Phase 5 exists

Phases 1–4 establish a trusted environment model, application AWS prerequisites, a functioning Argo CD control plane, and shared namespace/IAM/logging/metrics infrastructure. **Phase 5 turns each enabled GoldenGate descriptor into its own persistent Kubernetes runtime**, applies the approved vendor image/chart, checks stateful storage and administrative access, and registers the bank's CA trustpoints without resetting the data-replication configuration.

The manager's POC success criteria require a repeatable container deployment, secured Kubernetes/runtime identity, persistent trails/checkpoints, accessible GoldenGate management services, functional replication, and restart/recovery validation. This phase delivers the **runtime platform** portion. Database connectivity and actual CDC require separate operator configuration and SQL-based functional evidence.

### 1.2 Prerequisites

| Requirement | Why necessary | Source / verification |
| --- | --- | --- |
| Canonical environment and runtime descriptors | Prevent duplicated environment/engine identity | `envs/dev/environment.yaml`, `envs/dev/pipelines/<pipeline>/<runtime>/values.yaml` |
| Phase 1 model and storage safety | Reject invalid descriptors and protected EFS deletion/transition | Phase 1 success and managed EFS inventory gates |
| Phase 2 application Terraform | Required IAM, EFS, Secrets Manager objects and CloudWatch prerequisites | Corporate Terraform approval/run and actual AWS resources |
| Phase 3 Argo CD | Provides ApplicationSet controller, API, private OCI auth and resident internal ALB ingress | Phase 3 wrapper success **and** strict Phase 3D acceptance |
| Phase 4 shared platform and shared secrets | Runtime namespace, `gg-runtime-sa`, safe observability and three current secret versions | Phase 4 wrapper and exact Phase 4G `success` |
| Private GoldenGate images | Approved Oracle images already synchronized into Engineering ECR | Actual ECR image version/digest and licensing/scanning evidence |
| EFS CSI + Secrets Store CSI provider | StorageClass/PVC mount and read-only AWS secret projections | Cluster addon health and relevant IAM |
| Private DB network paths | GoldenGate can contact source/target systems | Network/DBA connectivity and firewall approval |
| Single protected application deployment approval | Governs runtime compute mutations | MAIN Phase 3 authorization; Phase 5 does not request per-runtime duplicate approvals |

**Security note:** Don't place real credentials, Secret payloads, PEM private keys, unrestricted IAM policies, internal DNS endpoints, or account identifiers into Confluence. Publish only sanitized evidence.

### 1.3 Explicitly out of scope for Phase 5 automation

- Creating/updating database accounts, schemas, publication/slot configuration, GoldenGate credential aliases, Extract, Replicat or Distribution/Receiver Path definitions.
- Starting/stopping/repositioning existing data replication processes based on GitOps drift.
- Wiping or recreating `/u02`, trail files or checkpoints when a pod refuses to start.
- Proving CDC transaction correctness, throughput SLA, RPO/RTO, failover, backup/restore or GoldenGate-specific alarm delivery.
- Replacing the production Oracle GoldenGate 19c Classic INJIZAT/DOZ estate.

---

## 2. Terminology for new engineers

**Term reference**

- **Canonical** — The single authoritative definition of a setting or runtime identity; Folder name identifies a runtime; `environment.yaml` defines shared values
- **`singleRuntime`** — One isolated GoldenGate runtime per Kubernetes StatefulSet/Helm release; Each `gg-...` descriptor produces one deployment
- **StatefulSet** — Kubernetes controller intended for workloads with a stable pod identity and persistent state; GoldenGate pod `<runtime>-0`
- **Init container** — Container that completes preparation before the main application starts; `prepare-u02-permissions`
- **PersistentVolumeClaim (PVC)** — Kubernetes claim that binds a stable volume to a pod; `<runtime>-u02`
- **EFS CSI** — Driver that dynamically mounts AWS EFS into Kubernetes; EFS access point, StorageClass and PVC mount at `/u02`
- **`Retain`** — Storage reclaim behavior that prevents automatic underlying PV deletion after claim release; Per-runtime EFS StorageClass reclaim policy
- **Secrets Store CSI** — Driver/provider that mounts approved external secrets into a pod; AWS admin and certificate objects
- **Helm OCI chart** — A versioned Kubernetes application package stored in a registry; `oci://<approved-ecr>/helm/goldengate`
- **ApplicationSet** — Argo CD controller resource that generates and manages an Application; One per GoldenGate runtime
- **Reconciliation** — Apply the current version-controlled Kubernetes desired state; Refresh a runtime ApplicationSet/child Application
- **Service Manager** — GoldenGate management service that holds registered application deployments; Local REST discovery of the real registered deployment name
- **Trail** — GoldenGate stream file with captured/received change records; Source `pa`, target `ra` in the verified CDC pipeline
- **Trustpoint** — Trusted CA certificate registered in GoldenGate's certificate store; `ADCB_SUBCA01`, `ADCB_ROOTCA`
- **`AWSCURRENT`** — Current-version marker in Secrets Manager; Metadata verified in Phase 4G; not a proof the secret is valid for login
- **Strict acceptance** — Independent read-only verification that live resources fully match required state; Phase 5D `HEALTHY`/ `BROKEN` classifier


**Key distinction:** A **runtime ID** in Git/Kubernetes is not necessarily the same as the **registered GoldenGate deployment name** retained in the Service Manager database. The runtime startup hooks determine the real registered name without renaming existing GoldenGate state.

---

## 3. Four-job Phase 5 runtime lifecycle

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-w-phase5-runtime-lifecycle.png — Phase 5 runtime deployment, removal and global acceptance architecture]**

*Figure 1 — Safe ownership preflight → selected-runtime reconciliation and CA registration; separate guarded removal branch; strict acceptance over the complete active runtime inventory.*

### 3.1 MAIN-facing orchestrator

`.github/workflows/50-phase-goldengate-runtimes.yaml` is **internal `workflow_call` only**. It groups the actual Phase 5A–5D work under one MAIN-facing job. It does not introduce a public push trigger or an ungated automatic EFS cleanup route.

| Step | GitHub job ID | Responsibility / current safety |
| --- | --- | --- |
| **5A — Runtime ownership preflight** | `runtime_ownership_preflight` | Read-only `ABSENT/OWNED/BROKEN` check for **selected** runtime(s); requires Phase 1 Deploy and Phase 4/secret acceptance |
| **5B — Build, validate and reconcile** | `build_publish_and_deploy` | Per selected runtime: resolve live inputs/image/EFS, render/inspect/package chart, publish OCI, reconcile ApplicationSet, validate runtime and register bank CAs |
| **5C — Remove undesired runtimes** | `delete_removed_argocd_applications` | Separate, **mutating** path for approved disabled/removed compute: requires successful Phase 1, Deploy, application authorization, Phase 3/3D acceptance and a deletion candidate |
| **5D — Validate all active runtimes** | `validate_active_runtimes` | Independent, read-only `HEALTHY/BROKEN` validation for **every active descriptor**, including unchanged runtimes not selected for 5B |

The wrapper exports the exact results for each internal job. The downstream Phase 6 acceptance must not confuse an outer workflow success with a skipped or failed child job.

### 3.2 Selection and concurrency

The selected deployment matrix comes from Phase 1; **blank `deployment_id`** in MAIN means environment-wide selected runtimes. For real Deploy, 5A/5B process selected runtimes sequentially (`max-parallel: 1`, fail-fast for selected installation) to avoid masking an earlier failure with an unrelated concurrent runtime rollout. Each runtime has its own concurrency group.

In contrast, Phase **5D reads the global `active_runtime_matrix`**. Even if only one descriptor changed, a degraded existing runtime must prevent the overall runtime acceptance from claiming success.

### 3.3 Action and mode nuance

A successful repository model validation does not authorize a runtime mutation. Phase 5B supports local validation/render preparation paths when invoked with a non-deploy matrix value, but a real MAIN Deploy is gated by the upstream authorizations and Phase 4 prerequisites. Phase 5C explicitly handles lifecycle removal, and it does **not** run Terraform/EFS decommission.

The Phase 5C workflow file still includes a historical `github.event_name == 'push'` compatibility clause; the reviewed MAIN workflow itself is **`workflow_dispatch` only**. Do not describe this as a live push-triggered deployment process.

### 3.4 Why `OWNED` does not mean “skip”

Preflight tests **ownership safety**, not whether the exact current chart, image and ApplicationSet revision is already running. Both `ABSENT` and `OWNED` proceed through reconciliation. Conflicting/foreign ownership or an API inspection failure returns `BROKEN`/hard failure. Phase 5D separately verifies actual readiness and required state.


---

## 4. Deployed GoldenGate runtime inventory

### 4.1 Two pipelines, four runtime descriptors

| Logical pipeline | Runtime identity / descriptor folder | Database engine and role | POC acceptance status |
| --- | --- | --- | --- |
| `repltest-pg-to-mssql-001` | `gg-postgresql-repltest-001` | PostgreSQL **source** | Deployed; Extract `EPG001` and Distribution Path `DP_PG_MSSQL_001` running |
| `repltest-pg-to-mssql-001` | `gg-mssql-repltest-001` | Microsoft SQL Server **target** | Deployed; Receiver and Replicat `RMS001` running |
| `repltest-ora-to-pg-002` | `gg-oracle-repltest-002` | Oracle **source** | Runtime deployed; end-to-end CDC **not yet proven** |
| `repltest-ora-to-pg-002` | `gg-postgresql-repltest-002` | PostgreSQL **target** | Runtime deployed; end-to-end CDC **not yet proven** |

All four runtime descriptors use the GoldenGate release `23.26.3.0.6`; the actual private ECR image digests must be captured from the approved corporate workflow.

### 4.2 Descriptor hierarchy

```text
envs/dev/pipelines/
├── repltest-pg-to-mssql-001/
│   ├── gg-postgresql-repltest-001/values.yaml
│   └── gg-mssql-repltest-001/values.yaml
└── repltest-ora-to-pg-002/
    ├── gg-oracle-repltest-002/values.yaml
    └── gg-postgresql-repltest-002/values.yaml
```

Each descriptor carries `deployment.enabled`, pipeline, role, engine, GoldenGate image repository name/tag, EFS mode, CSI/ingress options and runtime configuration. The **folder name** is the canonical Kubernetes/Helm runtime identity; `deployment.pipeline` is topology metadata, **not** an instruction to automatically create GoldenGate CDC process objects.

### 4.3 Engine-specific boundaries

A PostgreSQL runtime may require a pinned RDS database CA bundle and operator-defined logical decoding/credential alias options. A SQL Server runtime needs SQL Server-specific connectivity, target credential, and checkpoint behavior. Oracle runtime prerequisites require Oracle database permissions/registration. Helm deploys the runtime, but **DB-specific correctness remains an operator/DBA responsibility**.


---

## 5. Runtime image and Helm OCI delivery

### 5.1 Vendor image supply

An approved separate workflow, `.github/workflows/91-ops-ecr-image-sync.yaml`, imports GoldenGate vendor images from Oracle Container Registry into private Engineering-account ECR. Phase 5 **does not build a new Oracle GoldenGate binary image on every Deploy**. It looks up each descriptor's approved image repository/tag and checks the private ECR image digest before generating or publishing the runtime Helm chart.

**Supply-chain security qualification:** A verified ECR digest and successful pod image pull do not themselves establish that Oracle licensing, CVE scanning, SBOM, patch approvals or immutable promotion controls have been formally accepted. Preserve those evidence artifacts.

### 5.2 Runtime chart and effective values

The reusable chart source is `helm/goldengate`, with a strict `singleRuntime` contract. The environment-specific runtime descriptor supplies the effective engine/role and Kubernetes settings. Shared settings, including ECR registry, DNS/ALB group, ACM certificate and runtime IAM ServiceAccount, derive from `envs/dev/environment.yaml` and approved runner inputs.

Important Helm defaults are **library defaults**, not automatically the current active runtime configuration: e.g. `persistence.enabled=false` and `runtime.storage.u02.type=emptyDir` in `helm/goldengate/values.yaml` must be overridden for persistent managed-mode DEV runtimes.

### 5.3 Package integrity safeguards

The Phase 5 Python implementation performs a stronger package/source check than “Helm package completed”:

- The expected chart root must be the physical repository-owned `helm/goldengate` directory, never a symlink.
- All source-tree descendants must be regular files/directories; symlinks, device files and other special objects are rejected.
- Every packaged archive member must be under the canonical `goldengate/` root; no absolute paths, traversal, symlink/hardlink/device members or duplicates.
- The archive's regular-file member set must exactly equal the current chart source plus the runtime-specific `values-deployment.yaml`.
- Packaged chart files are checked **byte-for-byte** against the source; only the canonical version/appVersion changes to `Chart.yaml` are allowed.
- The injected `values-deployment.yaml` must match the current selected descriptor exactly, preventing a substituted older/sibling runtime package.

This establishes **source-to-artifact correspondence**, not a separate signed provenance attestation.

### 5.4 Runtime deployment sequence (5B)

| Order | Step | Expected result |
| --- | --- | --- |
| 1 | `prepare-deployment` | Bind runtime identity, deployment model, mode and planned chart version |
| 2 | `resolve-live-inputs` | Read ECR image/digest, managed EFS ID if needed, IAM/DNS/ALB and runtime details |
| 3 | `validate-local` | Render exact runtime chart; reject invalid pod/storage/CSI/ingress/identity schema |
| 4 | `publish-chart` (Deploy) | Publish controlled runtime Helm OCI package to `helm/goldengate` |
| 5 | `validate-cluster-prerequisites` (Deploy) | Confirm shared runtime ServiceAccount, Kubernetes prerequisites, permissions and storage readiness |
| 6 | `reconcile-runtime` (Deploy) | Create/update the owned runtime ApplicationSet and generated Application via Argo CD |
| 7 | `post-deploy-diagnostics` (Deploy) | Bounded live status/diagnostics for convergence |
| 8 | `register-ca-trust` (Deploy) | Idempotent CA trustpoint reconciliation after Argo CD reports runtime ready |
| 9 | Upload artifacts and summary | Retain rendered, packaged and pulled non-secret evidence in the workflow |

The wrapper intentionally avoids requests for one extra GitHub approval per selected runtime; the single approved MAIN application deployment authorization covers the entire rollout.

---

## 6. StatefulSet and service architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-x-phase5-statefulset-anatomy.png — GoldenGate StatefulSet and Kubernetes service anatomy]**

*Figure 2 — Each GoldenGate runtime is a single-container vendor process deployment with an init preparation step, persistent `/u02`, scratch `/u03`, CSI credentials/certificates and registered-deployment-aware management routing.*

### 6.1 Kubernetes objects created per runtime

| Object | Role |
| --- | --- |
| `StatefulSet/<runtime>` | Stable one-runtime GoldenGate workload, usually one replica |
| `Service/<runtime>` | ClusterIP management HTTPS service plus engine-role service ports |
| `Service/<runtime>-headless` | Stable StatefulSet DNS/service identity |
| `Ingress/<runtime>-ingress` | Approved HTTPS hostname through the shared internal ALB group |
| `PVC/<runtime>-u02` | Protected claim for persistent GoldenGate state (when chart-owned EFS claim) |
| `StorageClass/gg-efs-dev-<runtime>` | EFS CSI access-point provisioning and mount contract |
| `SecretProviderClass/<runtime>-admin` | Projects administrative credentials and syncs the Kubernetes admin Secret |
| `SecretProviderClass/<runtime>-certificate` | Projects approved TLS/certificate material into the runtime |
| `ConfigMap/<runtime>-goldengate-identity` | Mounted registered-deployment startup and resolution scripts |
| `ConfigMap/<runtime>-database-trust` | Optional/required pinned database CA bundle for PostgreSQL runtimes |
| Argo CD ApplicationSet and Application | Own the runtime desired state and regeneration behavior |

Exact resources vary by descriptor, such as existing PVC versus chart-owned PVC or optional CSI/database-trust settings.

### 6.2 Pod anatomy and init container

The Helm chart renders:
- **One init container** `prepare-u02-permissions` using the same approved GoldenGate image.
- **Exactly one main GoldenGate container** (engine-specific container name).
- No runtime utility, database failover, monitor or Fluent Bit sidecars.

The init container creates only the expected top-level directories `/u02/oggf`, `/u02/oggf/certificate` and `/u03`; it sets controlled permissions on **those top-level paths**, performs a temporary write test, and removes a stale `/u02/ServiceManager/var/run/ServiceManager.pid` if present. It deliberately **does not recursively chown/chmod the entire persisted EFS tree** or delete trails/parameters/checkpoints.

The init container currently runs with `runAsUser: 0`, `runAsGroup: 0`. The reviewed main GoldenGate runtime descriptors also run the vendor process as UID/GID 0; the POC is **not** a non-root-hardened GoldenGate deployment. Vendor compatibility, Pod Security Admission, runtime capabilities and EFS permissions require production review.

### 6.3 Service and port contracts

| Service endpoint | Typical current contract | Meaning |
| --- | --- | --- |
| HTTPS / Service Manager routing | Runtime ClusterIP **8443** | Management and reverse-proxy endpoint |
| Distribution | **9013** when source descriptor declares it | GoldenGate Distribution server traffic |
| Receiver | **9014** when target descriptor declares it | GoldenGate Receiver server traffic |
| Performance Metrics | **9015** | GoldenGate service metrics |
| Readiness/liveness | TCP probe on HTTPS port | Demonstrates a listener is available, **not** that CDC is correct |

ALB HTTPS listener **443** is separate from internal pod/service port 8443. The shared ALB ingress uses **`target-type: ip`** for ClusterIP services and declares its own HTTPS listener/certificate settings. Only the resident/standalone ingress owns ALB-global exclusive annotations like `scheme: internal`; runtime joining ingresses use `shared` mode.

The successful PostgreSQL→SQL Server path used **WebSocket** between Distribution and Receiver. This transport choice should not be confused with the database's own native PostgreSQL/SQL Server listener connectivity.

### 6.4 Operational health caveat

A running StatefulSet, reachable Service Manager and green Argo CD Application prove runtime control-plane readiness. GoldenGate Extract, Distribution, Receiver and Replicat **processes may still be unconfigured, abended or lagging**. The DBA-level and data-level evidence belongs to the CDC validation chapter.

---

## 7. EFS, PVC and GoldenGate state protection

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-y-phase5-efs-preservation.png — GoldenGate EFS persistence, protected PVC and runtime disable architecture]**

*Figure 3 — GoldenGate durable state survives controlled compute removal only when both the managed EFS filesystem **and the identity of the claim/access-point path** are preserved.*

### 7.1 Storage responsibilities

| Layer | Owner | Purpose / protection |
| --- | --- | --- |
| Managed EFS filesystem/mount targets | Phase 2 Terraform, per eligible runtime | Durable filesystem outside pod lifecycle; fail-closed decommission |
| Existing EFS option | Independently managed EFS owner | Explicit concrete filesystem ID, if chosen |
| EFS CSI StorageClass | Runtime Helm | `efs.csi.aws.com` with `provisioningMode: efs-ap` |
| PVC | Runtime Helm (unless `existingClaim` used) | Stable Kubernetes claim that binds to CSI-created PV/access-point directory |
| `/u02` | Main pod's EFS mount | Service Manager state, trails, checkpoints, parameters, recovery-related files |
| `/u03` | Pod `emptyDir` | Disposable runtime scratch |

### 7.2 EFS CSI provisioner configuration

The chart sets `fileSystemId` to the concrete ID resolved before rendering, chooses `Retain` reclaim policy, uses `subPathPattern: "\${.PVC.name}"`, `ensureUniqueDirectory: "true"`, and configures TLS EFS mounting. In **managed** mode, the filesystem ID must be resolved through Terraform/AWS; a descriptor must not independently specify it. In **existing** mode, the owner-supplied ID is validated.

The EFS CSI driver creates access points/directories **based on PVC identity and dynamic provisioning**. Retaining the EFS filesystem while deleting/recreating a same-named PVC is **not sufficient** to guarantee the original access-point directory is reused.

### 7.3 The essential PVC anti-deletion contract

`helm/goldengate/templates/runtime-pvc.yaml` adds:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-options: Prune=false,Delete=false
```

The two annotations serve different lifecycle boundaries:
- `Prune=false` protects the PVC during ordinary Argo CD pruning.
- `Delete=false` protects it from cascading Application deletion, including the Argo CD resources finalizer path.

Do not substitute `PruneLast=true`: that changes prune ordering and **does not provide equivalent state protection**.

### 7.4 Disable versus delete and re-enable

When an approved descriptor is disabled:
1. Phase 1 classifies the runtime as undesired and preserves managed-EFS inventory.
2. Phase 5C checks authorization and ownership, then removes the owned runtime **compute/application** footprint.
3. The protected PVC and managed EFS are retained.
4. A later authorized re-enable should reuse the **same PVC object** and the same persistent directory, with GoldenGate registration resolved from existing Service Manager state.

A physical deletion of a managed EFS descriptor is normally blocked earlier. The runtime workflow **does not** perform an EFS filesystem decommission. The future decommission procedure would require DBA validation, storage backup/recovery evidence, change approval and a separately implemented safe mechanism.

### 7.5 Storage verification

**Read-only examples** from an approved cluster session:

```bash
kubectl get pvc -n goldengate-dev
kubectl get storageclass
kubectl get statefulsets -n goldengate-dev
kubectl describe pvc gg-postgresql-repltest-001-u02 -n goldengate-dev
```

For a selected runtime, inspect the effective claim name, PV binding, StorageClass name and Argo CD annotations. Do **not** delete/recreate a claim to test persistence. EFS recovery, pod recreation and node drain tests remain pending formal approval and should use a controlled synthetic workload.


---

## 8. Secrets Store CSI and administrative identity

### 8.1 Source of credentials

The bank-approved secret resource identities originate in **AWS Secrets Manager**, with protected TLS and source/target administrator objects created/managed by Phase 2 Terraform. Phase 4G confirms exactly three current-version secret objects, without reading their values.

The runtime Helm chart creates **Secrets Store CSI `SecretProviderClass` objects** for each runtime. These define the approved AWS Secrets Manager object names, extraction aliases and read-only CSI volume mounts; the pod assumes the shared **`gg-runtime-sa` IRSA** identity.

### 8.2 Admin and certificate mount contract

| Material | Kubernetes runtime integration | Use |
| --- | --- | --- |
| GoldenGate admin username/password | Admin CSI `SecretProviderClass`; synced Kubernetes Secret `<runtime>-admin` | Main container environment keys `OGG_ADMIN`, `OGG_ADMIN_PWD` |
| Bank wildcard certificate/key/chain | Certificate CSI `SecretProviderClass`, read-only filesystem mount | NGINX/GoldenGate HTTPS serving and approved bank CA trust source |
| Identity startup scripts | `<runtime>-goldengate-identity` ConfigMap projected as read-only files | Resolve actual persisted registered deployment; check NGINX |
| PostgreSQL server CA bundle | Digest-pinned ConfigMap, read-only directory | DBA-configured PostgreSQL credential alias server TLS verification |

The admin Secret is **synchronized by CSI** rather than directly templated into Helm. Its absence may be a mount/CSI/provider/IRSA issue, not a reason to create plaintext credentials in a GitHub values file.

### 8.3 Secret boundary and validations

The local chart renderer rejects admin source/target secret mixing, invalid SecretProviderClass object mapping, unexpected role overrides and mounting sensitive values at disallowed paths. Phase 5D verifies the expected CSI volumes, synced admin identity references and exact mounts without printing values.

**Never use these as an emergency shortcut:** committing passwords into `values.yaml`, copying Secrets Manager plaintext into Confluence, broadening the runtime IAM role to all secrets, or replacing the bank wildcard TLS source without PKI approval.

---

## 9. Persistent Service Manager registration and NGINX routing

### 9.1 Why the runtime ID can differ from the real GoldenGate deployment name

GoldenGate Service Manager stores registered application deployments on persistent `/u02`. The environment's Kubernetes runtime identity, such as `gg-postgresql-repltest-001`, is a **bootstrap name**. If the EFS volume was initialized previously, the registered application deployment can legitimately have a different name.

Blindly rewriting `OGG_DEPLOYMENT` or re-creating `/u02` would risk hiding or corrupting the existing working GoldenGate configuration. The implemented solution **discovers and reuses** the persisted name.

### 9.2 Identity hooks and fail-closed behavior

The chart packages:

```text
helm/goldengate/files/goldengate-identity/
├── 00-goldengate-identity.sh
├── 99-goldengate-identity.sh
└── resolve_deployment.py
```

These are mounted through a ConfigMap at `/opt/goldengate-identity` and as **individual file `subPath` mounts** into image setup/startup hook paths under `OGG_DEPLOYMENT_SCRIPTS`. The chart does **not mount over entire vendor hook directories**, which would hide existing image-provided initialization logic.

The resolver calls the local Service Manager API at `http://127.0.0.1:9011/services/v2/deployments`, parses registered names, and:
- Retries for startup readiness where permitted.
- Requires **exactly one** valid application deployment for the runtime.
- On a fresh volume, requires the registration to match the expected bootstrap name.
- On a preexisting volume, accepts a single valid different registered name and logs the distinction.
- Rejects missing/invalid/ambiguous multiple registrations instead of guessing.
- Checks that rendered NGINX deployment-scoped routes reference the **actual registered name**, with no unresolved `\${OGG_DEPLOYMENT}` placeholder.

This is an application-identity compatibility mechanism; it does **not** create Extracts, rename registered deployments, purge EFS or repair database CDC state.

### 9.3 Example of legitimate name mismatch

Suppose a runtime descriptor says `gg-postgresql-repltest-001`, but the old persistent Service Manager still reports one application deployment named `PostgreSQL_Source_POC`. The resolver should use **that actual registered deployment** for routing and acceptance instead of assuming that the runtime ID is the service registration. If two registrations are found, the correct outcome is **fail closed and investigate**, not picking the first alphabetically.

*The example registered name above is illustrative, not a claim about the real DEV registration. Capture the live redacted result as evidence.*

---

## 10. Enterprise CA trustpoint registration

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-z-phase5-ca-identity.png — GoldenGate persistent identity, CSI certificate chain and CA reconciliation]**

*Figure 4 — The Phase 5 CA registration uses the approved CSI-mounted bank CA pair to reconcile GoldenGate Service Manager trustpoints; database server TLS validation is a separate trust boundary.*

### 10.1 What is registered

After runtime Argo CD reconciliation reports success, Phase 5B invokes `automation/phases/phase5/ca_trust.py` through `phase5_runtime.py register-ca-trust` **for each eligible selected runtime**, sequentially and with fail-closed error handling.

| Trustpoint label | Type | Order |
| --- | --- | --- |
| `ADCB_SUBCA01` | `truststore` | Intermediate CA first |
| `ADCB_ROOTCA` | `truststore` | Root CA second |

The correct GoldenGate Service Manager type in the tested runtime was **`truststore`**, not an invented `ca` certificate type. Registration uses the GoldenGate REST API under `/services/v2/deployments/<actual-registered-name>/certificates`.

### 10.2 Trust source and certificate validation

The source of truth for the CA chain in this POC is the **bank-managed Secrets Manager secret mounted by Secrets Store CSI**. The script examines the chain before import:
- Exactly two PEM CA certificates with the expected CA subjects/identities.
- `basicConstraints` CA validity.
- Validity dates and self-signed root expectation.
- Cryptographic verification that the subordinate was signed by the root and the root self-signature verifies.
- Hostname and certificate verification enabled on the HTTPS connection to Service Manager.

**Important limitation:** The CA chain is **not independently pinned to an external approved SHA-256 fingerprint**. Signature verification demonstrates chain integrity relative to the mounted root, but an independently audited trust-anchor fingerprint would be an additional PKI control for production.

### 10.3 Registered name and safe credentials

The registrar determines the real registered application name via the runtime's identity resolver and verifies NGINX routes use it. It gets admin credentials in memory from the runtime-specific synced Kubernetes Secret. The script does not print or store the password in the documentation/logs.

The runtime's HTTPS endpoint and configured certificate chain must be verified; disabling TLS verification with `-k` or `verify=False` is **not** part of this accepted automation.

### 10.4 Reconciliation and idempotency

The registrar **reads the trustpoint inventory before writing** and reports a stable per-label outcome:

| State | Meaning | Action |
| --- | --- | --- |
| `MATCHED` | Existing trustpoint SHA-256 fingerprint equals the approved mounted CA | No write |
| `MISSING` | No existing trustpoint with required label | In check mode, report only |
| `IMPORTED` | Newly created trustpoint, read back and fingerprint-matched | Write only the missing label |
| Conflict/error | Existing label fingerprint differs, invalid chain, wrong registration or inaccessible API | **Fail closed; no destructive overwrite** |

HTTP success alone is insufficient: the script reads the just-imported certificate back and compares the actual stored fingerprint against the CA bytes. Import conflicts are not silently replaced.

### 10.5 Evidence baseline and TLS distinction

In the accepted POC, **both trustpoints were visible in all four GoldenGate runtime UIs** after the successful deployment. That demonstrates GoldenGate management trustpoint configuration, **not** that a PostgreSQL database alias has strict TLS verification enabled.

The PostgreSQL runtime chart independently mounts a pinned **AWS RDS `eu-west-1` database CA bundle** as a read-only ConfigMap with a SHA-256 check and rollout checksum. The runtime design expects a DBA alias such as `sslmode=verify-full;sslCa=<approved-mounted-bundle-path>`. However, the original functional CDC alias used encryption without certificate validation. **Do not claim the live source alias enforces `verify-full` until separately captured and verified.**


---

## 11. Argo CD ApplicationSet and runtime presence

### 11.1 One ApplicationSet per runtime

The implemented Phase 5 reconciliation **creates/manages a runtime ApplicationSet**, with one generated Argo CD Application pointing at the private `oci://<ecr>/helm/goldengate` chart and matching Helm release name. This gives a controller-owned child Application that can be re-created if the child is removed, while the source ApplicationSet remains declared and owned.

A healthy child Application is **not by itself proof** that the ApplicationSet/controller ownership chain is correct.

### 11.2 Parent/child ownership validation

The source and strict acceptance logic check:
- Correct ApplicationSet name, labels, namespace and generated Application template.
- Exact expected private ECR OCI repository URL, destination namespace and Helm release name.
- Generated Application `Synced` and `Healthy`.
- A **single controller ownerReference** from the child Application to the expected ApplicationSet, with the correct name, kind/API version and exact **current UID**.
- The expected runtime resource footprint, including StatefulSet, Service/Ingress, CSI objects and storage safety.

A missing ApplicationSet, wrong child owner UID or foreign Application ownership is a **real error**, even when the child Application happens to be healthy at that moment. This is a crucial self-healing/ownership guarantee.

### 11.3 Controlled removal flow (5C)

Phase 5C does not blindly issue `kubectl delete application` in response to Git configuration. It first:
1. Confirms Deploy mode, the valid Phase 1 deletion matrix, successful Phase 3 application authorization and strict Argo CD health.
2. Validates the runtime ID, storage mode, removal reason and actual Kubernetes ownership.
3. Removes only **owned undesired runtime ApplicationSet/Application compute** through the defined safe procedure.
4. Verifies runtime compute absence while respecting retained state/resources.

This path is intentionally independent from the Phase 4 reconciliation chain, but **not** independent of approval/Argo CD ownership. The storage-protection rules prevent it from becoming an EFS decommission action.

### 11.4 What re-enable should preserve

The desired re-enable outcome is **the same PVC identity and EFS access-point directory**, a safely reconciled ApplicationSet/child Application, and the registered Service Manager deployment name resolved from `/u02`. No success claim is made for a real disable/re-enable persistence drill until an approved test captures before/after PVC UID, trail/checkpoint and CDC consistency evidence.

---

## 12. Strict runtime acceptance for Phase 5D

### 12.1 Why a final read-only checker is necessary

A successful OCI chart push or Argo CD sync request can coexist with incorrect CSI mounts, a stale registered-name hook, wrong EFS identity, missing ApplicationSet, or a non-ready main container. Phase 5D independently observes actual Kubernetes state using **read-only `kubectl get`** operations. Managed-mode EFS ID is resolved with a **read-only** AWS EFS lookup by the caller; the checker itself does not mutate AWS or Kubernetes.

### 12.2 Expected checks

| Domain | Required acceptance |
| --- | --- |
| Runtime declaration | Correct active descriptor and `singleRuntime` model |
| GitOps ownership | ApplicationSet exists and is correctly owned; generated Application has correct controller ownerReference and `Synced/Healthy` |
| StatefulSet | Correct namespace, labels, replica readiness, image identity and exactly approved container/init structure |
| Runtime identity | Shared `gg-runtime-sa`, bootstrap `OGG_DEPLOYMENT`, read-only mounted identity scripts/configuration |
| Persistence | Correct claim/source type, StorageClass, resolved concrete EFS ID and non-prunable chart-owned PVC |
| Pod mounts | Correct `/u02`, `/u03`, admin and TLS CSI volumes; no unexpected sensitive mounts |
| Database CA | PostgreSQL approved pinned bundle bytes, ConfigMap checksum, read-only volume and mount (when required) |
| Management endpoints | Expected ClusterIP/Headless Service ports and approved internal ALB ingress |
| Administration | Synced admin Secret and CSI references consistent with runtime role |
| Security | Approved private image, consistent ServiceAccount roles, no forbidden sidecars/workloads |
| Final classification | **`HEALTHY`** or **`BROKEN`**, not an optimistic “present” response |

### 12.3 Runtime health vs process health

The current basic Kubernetes readiness/liveness probe is a TCP check on the GoldenGate HTTPS port. It does not inspect:
- Oracle GoldenGate Extract/Replicat status.
- Trail sequence/checkpoint positions.
- Database source-to-target record matching.
- Lag/error rates and business transaction correctness.

These are operator/GoldenGate UI and **Phase 6 passive monitor + separate CDC SQL evidence** responsibilities. An environment-wide pipeline is acceptable as a deployment only when the runtime gates pass; functional CDC is a separate acceptance category.

### 12.4 Recorded functional evidence for this POC

For the PostgreSQL→SQL Server pipeline, a controlled synthetic record `id=1001` was inserted, updated and deleted **at the PostgreSQL source only**. SQL Server showed the matching inserted row, updated values and final absence after delete. GoldenGate source Extract and target Replicat each reported **1 INSERT, 1 UPDATE and 1 DELETE**; the Distribution and Receiver statistics showed a functioning WebSocket transport path.

This proves one end-to-end functional CDC pattern at the test baseline—not backup/restore, disaster recovery, a throughput target or Oracle→PostgreSQL CDC. See the **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation).

---

## 13. Operational checks and troubleshooting

### 13.1 Safe read-only checks

Use an approved, authenticated Kubernetes session on the correct EKS cluster. **Do not run mutating commands simply to verify the documentation.**

```bash
# Runtime inventory and readiness
kubectl get statefulsets -n goldengate-dev
kubectl get pods -n goldengate-dev -o wide
kubectl get services -n goldengate-dev
kubectl get ingress -n goldengate-dev

# Storage inventory — do not delete or recreate claims
kubectl get pvc -n goldengate-dev
kubectl get storageclass

# GitOps parent/child ownership
kubectl get applicationsets.argoproj.io -n argocd
kubectl get applications.argoproj.io -n argocd

# CSI resources (metadata only)
kubectl get secretproviderclasses.secrets-store.csi.x-k8s.io -n goldengate-dev
```

For the PostgreSQL source example, inspect the specific runtime without extracting credentials:

```bash
kubectl get statefulset gg-postgresql-repltest-001 -n goldengate-dev
kubectl get pvc gg-postgresql-repltest-001-u02 -n goldengate-dev
kubectl get ingress gg-postgresql-repltest-001-ingress -n goldengate-dev
```

**Expected:** the runtime's StatefulSet/pod are Ready, Kubernetes ownership matches canonical IDs, appropriate PVC is Bound, Argo CD parent/child resources exist, CSI/identity mounts are declared, and the HTTPS ingress targets the expected ClusterIP service. Actual Extract/Replicat status is checked separately.

### 13.2 Deployment problems and safest first response

| Symptom | Likely cause | Safe first investigation |
| --- | --- | --- |
| 5A classifies `BROKEN` | Foreign/ambiguous ApplicationSet, Application or resource labels | Inspect labels and parent/child ownership; **do not force adoption** |
| Chart validates locally but publish fails | ECR repository permission, chart identity/package verification or OCI login | Review exact ECR/policy/OCI package evidence; no public registry fallback |
| Image pulls fail | Engineering ECR image policy, node pull permission, unreachable ECR endpoint | Compare descriptor repo/tag, validated digest and network path |
| StatefulSet remains Pending | PVC binding, EFS mount target/SG, CSI or node scheduling | Inspect events and PV/PVC identity; don't wipe EFS |
| `prepare-u02-permissions` fails | Path ownership/writability or stale PID cleanup issue | Review init logs, EFS and file permissions; **avoid recursive chmod/chown** |
| Repeated Service Manager startup failure | Persisted stale PID or genuinely broken runtime state | Confirm init cleanup and Service Manager logs; preserve all `/u02` contents |
| NGINX management endpoint returns errors | Registered Service Manager deployment differs from bootstrap name or NGINX routes stale | Run approved identity diagnostics; don't rename registration/delete state |
| Admin Secret missing | CSI/provider/IRSA/KMS, wrong source-vs-target secret | Verify SecretProviderClass and mount status; do not hardcode credentials |
| Corporate CA import fails | Invalid/mismatched bank chain, wrong registered deployment, TLS, conflicting trustpoint fingerprint | Read registrar diagnostics; no insecure TLS `verify=False`, no overwrite |
| PostgreSQL DB SSL fails | Active alias CA path/hostname validation and regional RDS CA mismatch | DBA verifies `sslmode=verify-full` and current mounted bundle |
| Argo CD child exists but 5D `BROKEN` | Missing/incorrect ApplicationSet controller UID or resource drift | Inspect parent/child ownerReference and exact resource checks |
| Disabling runtime removes its state | PVC incorrectly pruned/deleted or EFS identity changed | **Stop**; recovery/backup owner investigates; no reinitialization |
| 5D fails on unchanged runtime | Global inventory check detected pre-existing drift | Treat as real fleet issue, not a false PR failure |
| Runtime green but no CDC | DBA Extract/Replicat/path not configured, broken stream or DB privilege | Check GoldenGate reports and independent DML validation; no chart-only fix |

### 13.3 Recovery safety boundaries

The following operations are **not** safe routine troubleshooting steps:
- Deleting EFS filesystem or its CSI access point.
- Deleting and recreating a PVC merely because the pod is Pending.
- Reinitializing `/u02` or renaming registered GoldenGate deployments to match folder IDs.
- Deleting PostgreSQL replication slots, publications or GoldenGate trails.
- Resetting checkpoints or manually repositioning Replicat without DBA evidence.
- Disabling CA signature or HTTPS hostname verification.
- Replacing GoldenGate images with unapproved public-registry builds.

Helm/Argo CD chart rollback can reverse desired Kubernetes compute configuration through an approved change. It does **not** automatically roll back GoldenGate state or database transactions. Any real recovery requires a tested DBA/cloud runbook and known-good backups.

### 13.4 Evidence gallery to attach in Confluence

**[P5-01]** Four canonical runtime descriptors and selected/active job matrices (sanitized).  
**[P5-02]** Corporate MAIN #92 Phase 5A/B/C/D screenshots and individual success/skip explanations.  
**[P5-03]** Engineering ECR image repositories, Oracle GoldenGate tags/digests, licensing/scan approval.  
**[P5-04]** Approved private `helm/goldengate` OCI chart package and validated source-to-package manifest.  
**[P5-05]** Four Argo CD ApplicationSets and their generated Applications `Synced/Healthy`.  
**[P5-06]** Four StatefulSets and pod/container inventory showing one main and one init container, expected images and IRSA.  
**[P5-07]** EFS/PVC/StorageClass/CSI mapping and anti-prune `Prune=false,Delete=false` without sensitive IDs.  
**[P5-08]** Admin/certificate SecretProviderClass metadata and read-only mount presence **without secret values**.  
**[P5-09]** Registered-deployment identity and NGINX route verification output for a new or reused EFS state.  
**[P5-10]** Four Service Manager CA Management screenshots, `ADCB_SUBCA01` and `ADCB_ROOTCA` fingerprint checks.  
**[P5-11]** PostgreSQL DB CA bundle hash and active credential alias verification when hardened.  
**[P5-12]** 5D active-fleet HEALTHY acceptance; synthetic CDC screenshot set 20–28 referenced separately.  
**[P5-13]** Future approved restart/reschedule/PVC recovery and rollback drill, with non-destructive results.

---

## 14. Manager POC requirements traceability

| Manager expectation | Phase 5 implementation | Actual acceptance boundary |
| --- | --- | --- |
| Containerized GoldenGate runtime | Vendor GoldenGate main container, StatefulSet, per-engine descriptors | Deployed for four runtimes |
| Repeatable automated release | MAIN → 5A ownership → 5B OCI/chart/Argo CD reconciliation → 5D acceptance | Successful corporate run; granular logs to attach |
| GoldenGate private image provenance | Approved image sync, ECR digest and package validation | Image availability implemented; formal scan/licensing evidence pending |
| Stateful trails/checkpoints | Dedicated EFS `/u02`, protected PVC, safe enable/disable lifecycle | Implementation verified; full persistence recovery drill pending |
| Kubernetes identity and access | Shared `gg-runtime-sa` plus Secrets Store CSI | Implemented; security review/rotation test pending |
| TLS and approved CA trust | HTTPS ingress/CSI certificate; automated `truststore` CA reconciliation | Two CA labels observed in all four runtime UIs |
| Source/target database connectivity | Engine-specific services and network access | PostgreSQL→SQL Server CDC functionally validated |
| Extract, trail, Distribution, Receiver, Replicat | Runtime enables DBA-owned GoldenGate process configuration | PG→MSSQL proven; Oracle→PG pipeline still not functionally tested |
| Startup and management health | Init container, identity resolver, NGINX verification, readiness probes | Code and runtime running; planned restart/recovery test pending |
| Monitoring and logs | Runtime ports/metrics and separate Phase 4/6 components | Native GG statistics proven; alert delivery not proven |
| Rollback and HA/DR | Guarded removal, EFS/PVC retention, strict global fleet acceptance | Design implemented; failover/RPO/RTO not demonstrated |
| No production/customer data in POC | Synthetic record `id=1001` used for functional CDC | Verified synthetic test method |

**Manager diagram deviation:** The conceptual Oracle→PostgreSQL pod shows utility and Fluent Bit sidecars plus a separate alerter. The delivered runtime deliberately **does not use those sidecars**. This is an as-built architectural choice, not evidence the manager drawing was “incorrect.” It should be reviewed and accepted by the project architecture owner.

---

## 15. Known limitations and production readiness

| ID | Finding / unresolved concern | Action or responsible domain |
| --- | --- | --- |
| **SEC-01** | Vendor main container and init preparation currently run as root | Security/vendor-compatible non-root/capabilities, runtime policy and EFS review |
| **SEC-02** | Source of bank CA trust is CSI secret, not independently pinned to external approved root fingerprint | PKI review/fingerprint attestation and certificate rotation drill |
| **SEC-03** | Active PostgreSQL credential alias strict `verify-full` still requires independent evidence | DBA verify actual alias and hostname-validated connection |
| **ART-01** | ECR lookup/OCI package integrity not equal to formal image licensing/scan/signing approval | Supply-chain approval, SBOM/scan/digest/promotion record |
| **STATE-01** | EFS `Retain` plus protected PVC implements guardrails, not a backup | Test EFS backup/restore and same-volume restart/reschedule |
| **STATE-02** | ApplicationSet/Application deletion can affect compute while database replication state persists | Approved disable/re-enable drill and DBA consistency review |
| **HEALTH-01** | TCP management readiness ≠ Extract/Replicat or data-path health | Process-based monitoring and independent SQL/GoldenGate acceptance |
| **HA-01** | POC has one runtime replica per StatefulSet; no proven failover/RPO/RTO | Production HA model and controlled failure simulations |
| **ALERT-01** | GoldenGate-specific alert routing not yet accepted end-to-end | Phase 6 and operations notification tests |
| **CDC-02** | Oracle→PostgreSQL runtime pair exists but CDC is unproven | DBA configure and test with synthetic transactions |
| **GOV-01** | MAIN Terraform governance override defaults `true` in reviewed source baseline | Fix under approved change process and reconcile corporate execution |
| **DOC-01** | Corporate exact deployed SHA, actual 5A–5D logs/approval and architecture sign-offs not attached | Insert sanitized Confluence evidence and reviewer decisions |

**Production recommendation is not yet granted.** Completion of runtime delivery, even with verified PostgreSQL→SQL Server DML, does not establish cross-region DR, transparent failover, consistent database state after recovery, acceptable high-volume lag, independent PKI approval, or operational alert delivery.

---

## 16. Implementation references and change history

### 16.1 Embedded architecture diagrams

| Figure | File | Focus |
| --- | --- | --- |
| 1 | **`diagram-w-phase5-runtime-lifecycle.svg`** (Confluence link target: `assets/diagrams/diagram-w-phase5-runtime-lifecycle.svg`; link after page creation) | Phase 5A–5D selection, removal and global acceptance |
| 2 | **`diagram-x-phase5-statefulset-anatomy.svg`** (Confluence link target: `assets/diagrams/diagram-x-phase5-statefulset-anatomy.svg`; link after page creation) | GoldenGate pod, EFS, Secrets Store CSI, identity and service boundary |
| 3 | **`diagram-y-phase5-efs-preservation.svg`** (Confluence link target: `assets/diagrams/diagram-y-phase5-efs-preservation.svg`; link after page creation) | EFS/StorageClass/PVC lifecycle protection |
| 4 | **`diagram-z-phase5-ca-identity.svg`** (Confluence link target: `assets/diagrams/diagram-z-phase5-ca-identity.svg`; link after page creation) | Trustpoint verification, actual registered name and DB CA separation |

All images are stored under `docs/assets/diagrams/` and embedded as SVG directly in this Markdown. They are logical diagrams requiring architecture review, not authorized packet-routing/network plans. Export approved PNGs for Confluence if necessary.

### 16.2 Source-to-feature implementation index

**Source reference**

- **`.github/workflows/50-phase-goldengate-runtimes.yaml`** — Internal Phase 5A–5D orchestrator and exact downstream results
- **`automation/phases/phase5/phase5_runtime.py`** — Deployment, live input/ECR/EFS resolution, render validation, package integrity, chart publication, Argo CD reconciliation, removal and summary
- **`automation/phases/phase5/runtime_state.py`** — Read-only runtime ownership, ApplicationSet/Application/storage footprint preflight
- **`automation/phases/phase5/runtime_acceptance.py`** — Read-only strict active-runtime acceptance, including pod mounts/identity/StorageClass/CSI and parent/child ownership
- **`automation/phases/phase5/ca_trust.py`** — CSI-mounted enterprise CA chain validation and REST trustpoint reconciliation
- **`automation/phases/phase5/tests/`** — Unit tests for runtime deployment, ownership, acceptance and CA handling
- **`helm/goldengate/Chart.yaml`, `values.yaml`** — Helm chart metadata and library defaults
- **`helm/goldengate/templates/runtime-statefulset.yaml`** — Pod init/main containers, mounts, probes and identity runtime
- **`helm/goldengate/templates/runtime-pvc.yaml`, `efs-storageclass.yaml`** — PVC anti-prune, EFS CSI access point provisioning and Retain
- **`helm/goldengate/templates/runtime-secretproviderclass.yaml`** — Admin/certificate AWS Secrets Store CSI projection
- **`helm/goldengate/templates/runtime-service.yaml`, `runtime-headless-service.yaml`, `runtime-ingress.yaml`** — Runtime network/access contracts
- **`helm/goldengate/templates/runtime-identity-configmap.yaml`** — Identity resolver/hooks packed into Kubernetes ConfigMap
- **`helm/goldengate/files/goldengate-identity/`** — Service Manager registered-name resolver and setup/startup scripts
- **`helm/goldengate/templates/runtime-database-trust-configmap.yaml` and `files/database-trust/`** — Pinned PostgreSQL RDS database CA trust material
- **`envs/dev/pipelines/`** — Four actual enabled runtime descriptors
- **`envs/dev/efs.tf`, `goldengate_inventory.tf`** — Terraform-managed EFS inventory/ownership safety
- **`helm/goldengate-platform/templates/runtime-serviceaccounts.yaml`** — Shared protected `gg-runtime-sa` identity
- **`.github/workflows/91-ops-ecr-image-sync.yaml`** — Approved vendor image import/sync before runtime deployment


### 16.3 Related documentation

- **00 — Architecture and Implementation Overview** (Confluence link target: `00-overview.md`; link after page creation)
- **01 — Detailed Solution Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **02 — Phase 1 Deployment Model & Validation** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation)
- **03 — Phase 2 AWS Infrastructure & Prerequisites** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation)
- **04 — Phase 3 Argo CD & GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation)
- **05 — Phase 4 Platform, Security & Observability** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation)
- **07 — Phase 6 Monitoring & Final Acceptance** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) 
- **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) 
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 


### 16.4 Change history and sign-off

| Version | Date | Change | Status |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Detailed Microsoft Learn–style runtime guide; four architecture diagrams; Phase 5A–5D, OCI package integrity, StatefulSet/EFS/CSI, registered deployment name, CA trustpoints, ApplicationSet safety, operations, evidence and risk matrix | Engineering review pending |

**Reviewers needed:** GoldenGate/DBA SME, EKS/cloud platform, DevSecOps/GitOps, security/PKI, storage/backup team, network/ALB owner and project architecture lead.

---

*This is a version-controlled description of the reviewed DEV POC, not a runbook authorizing destructive production operations. Update this page whenever GoldenGate images, registered-name logic, chart templates, storage/CSI identity, trustpoint workflow or acceptance evidence changes.*


