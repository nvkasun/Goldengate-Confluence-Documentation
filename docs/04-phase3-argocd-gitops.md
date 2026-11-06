# 04 — Phase 3: Argo CD & GitOps

> **Oracle GoldenGate on Amazon EKS — Implementation guide and architecture reference**  
> Deploy and verify the Argo CD control plane safely, using private ECR Helm OCI artifacts and an approval-controlled GitHub Actions workflow.

**Document details**

- **Document ID** — GG-EKS-POC-PH3-001
- **Version / baseline** — 1.1 — 05 November 2026
- **Status** — **Engineering draft; review and final Confluence evidence required**
- **Environment** — DEV POC; AWS `eu-west-1`; EKS `gg-poc-dev`; namespace `argocd`
- **Reviewed source** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; deployed revision to confirm
- **Manager references** — GoldenGate EKS POC extracted document; current-state, conceptual pod and AWS target architecture diagrams
- **Related documents** — [00 — Overview](00-overview.md) · [01 — Detailed Architecture](01-executive-architecture.md) · [02 — Phase 1](02-phase1-deployment-model.md) · [03 — Phase 2](03-phase2-aws-prerequisites.md)
- **Corporate execution evidence** — MAIN run #92, 05-Nov-2026, six phases successful; detailed Phase 3 screenshots/logs to attach
- **Classification / approver** — **[TO CONFIRM — approved ADCB classification, cloud/platform owner, security, GitOps maintainer]**


**In this page:** Learn why Argo CD is used, what Phase 3 installs, how ownership protection works, how Helm charts are published to ECR, how Argo CD authenticates to private OCI repositories, how the shared internal ALB is configured, and how to validate or troubleshoot deployment safely.

> **Important boundary:** This phase **installs/reconciles and accepts the Argo CD platform**. The reviewed `20-sub-argocd.yaml` explicitly says it **does not configure Argo CD Git repository credentials or create any GoldenGate runtime Application or ApplicationSet**. Runtime Applications/Helm reconciliation occur in later phases. It also does not configure GoldenGate Extracts, Replicats, Distribution Paths, Receiver Paths, trails or checkpoints.

### Documentation terminology

**Term reference**

- **GitOps** — Managing a system's desired configuration through version-controlled declarations, then reconciling the running state to match; Argo CD consumes approved Helm/application configuration managed by our deployment workflows
- **Desired state** — The configuration we intend to run, as expressed in versioned files; Argo CD replicas, image tags, repository entries and internal ingress settings
- **Reconciliation** — Detecting and applying changes needed to bring a system closer to its desired state; `helm upgrade --install` reconciles the Argo CD release on each approved Deploy
- **Canonical** — Single authoritative place to define a configuration value, rather than manually duplicating it; `envs/dev/environment.yaml` supplies region, ECR, EKS and shared identity
- **Helm chart** — Versioned package of Kubernetes resource templates and settings; `helm/argocd` bundles the upstream Argo CD chart and enterprise extensions
- **Helm OCI artifact** — Helm chart packaged and stored using a container-registry standard; `oci://<approved-ecr>/helm/argocd`
- **IRSA** — IAM Roles for Service Accounts; lets a Kubernetes workload obtain limited AWS permissions; `argocd-ecr-token-sync` obtains ECR authorization without static access keys
- **Ingress** — Kubernetes object defining how incoming HTTPS traffic routes to a service; `argocd-server-ingress` joins the private ALB group
- **ApplicationSet** — Argo CD resource that generates one or more Applications from a template; Used later for runtime/application lifecycle; **not created by Phase 3**
- **Ownership preflight** — Read-only check that existing cluster resources belong to our expected Helm release; `ABSENT`, `OWNED`, or `BROKEN`
- **Acceptance check** — Independent validation after reconciliation to confirm exact required resource health and configuration; Phase 3D requires `HEALTHY`


---

**Reading guide:** [Start here](../README.md) · [Publication and real screenshot requirements](PUBLICATION_GUIDE.md) · [Original evidence register](EVIDENCE_REGISTER.md). Explanatory SVG diagrams are not substitutes for live evidence.

## 1. Purpose and expected result

### 1.1 What problem Phase 3 solves

GoldenGate workloads run inside a private, controlled EKS cluster. Instead of relying on one-off manual Helm or `kubectl apply` changes, the POC uses GitHub Actions and Argo CD to standardize application-level delivery. The manager's POC requirements call for CI/CD automation, security, repeatability, operational health checks and a clear recovery approach.

Phase 3 establishes the **Argo CD control plane** used by later platform and runtime deployments. It must work without runtime pulls from public container registries or live downloads of the upstream Argo CD Helm chart.

### 1.2 What success looks like

Phase 3 succeeds only after:

1. Phase 1 allowed an authorized Deploy and Phase 2 Terraform prerequisites succeeded.
2. Read-only ownership preflight determined that an Argo CD installation is absent or already owned by this deployment.
3. The one required protected-environment application approval was completed.
4. The locally vendored, validated Argo CD Helm wrapper was packaged and published to private ECR.
5. Helm reconciled the Argo CD release in the correct EKS namespace.
6. Required Argo CD workloads and CRDs were healthy, the private ALB ingress contract was satisfied, and OCI repository credentials were refreshed and verified.
7. A separate fresh health inspector classified the post-reconciliation system **`HEALTHY`**.

**Successful Helm command ≠ full acceptance.** The independent Phase 3D health check is a hard gate for downstream work.

### 1.3 Scope and exclusions

**Phase 3 owns reference**

- **Argo CD Helm wrapper and upstream vendored dependency** — EKS, VPC, OIDC, node groups and enterprise network creation
- **Namespace/release reconciliation and initial CRDs** — Phase 2 AWS IAM/EFS/DynamoDB prerequisites
- **Application-level approval gate within MAIN** — Corporate Terraform approval process
- **ECR Helm OCI publication and pull verification** — Vendor GoldenGate image build/import itself
- **In-cluster ECR OCI repository credential refresh** — EKS node image pulls (a separate AWS permission path)
- **`argocd-server-ingress` and internal ALB group membership contract** — Arbitrary production DNS/firewall/subnet provisioning
- **Strict Argo CD resource health and configuration acceptance** — Creation of GoldenGate runtime Applications/ApplicationSets; GoldenGate CDC process configuration


---

## 2. Architecture and execution flow

![Phase 3 ownership, approval, reconciliation and strict acceptance](https://drive.google.com/thumbnail?id=1-vsOLvkDrekHuwgJ_aru9tmvprgzP_c7&sz=w1700)

*Figure 1 — Phase 3A–3D is a safety-gated convergence process. Ownership classification determines whether reconciliation is safe; acceptance validates that reconciliation actually succeeded.*

### 2.1 Four jobs inside one MAIN-facing phase

The internal workflow `.github/workflows/30-phase-argocd-orchestration.yaml` is invoked through **`workflow_call` only**. It groups four jobs under one Phase 3 parent in the MAIN GitHub Actions interface:

| Job | Exact purpose | Side effects |
| --- | --- | --- |
| **3A — Argo CD Ownership Preflight** (`argocd_preflight`) | Classify existing Argo CD resources as `ABSENT`, `OWNED`, or `BROKEN` | Read-only `kubectl get`; no change to cluster |
| **3B — Authorize Argo CD Deployment** (`goldengate_deploy_authorization`) | One protected GitHub environment approval for the GoldenGate application stages following Terraform | Authorization only |
| **3C — Reconcile Argo CD Desired State** (`reconcile_argocd`) | Call standalone-capable `20-sub-argocd.yaml` to validate, package, publish and Helm-reconcile Argo CD | **Mutates** approved ECR/Kubernetes resources |
| **3D — Validate Argo CD Healthy** (`validate_argocd_ready`) | Independently reread live resources and require exact `HEALTHY` | Read-only strict inspection |

The wrapper publishes `validate_argocd_ready_result` separately from its own overall job result so downstream phases can distinguish exact internal acceptance from wrapper-level skips/failures.

### 2.2 Why both preflight and post-reconcile checks exist

**Preflight:** “Are these resources owned by us so reconciliation is safe?” It deliberately does **not** require the current installation to be perfectly configured. A missing but safely owned resource can be repaired by reconciliation.

**Post-reconciliation:** “Does the result now match the specified desired state and required health?” This is stricter. It verifies readiness, CRDs, service accounts, token sync, repository Secrets and ingress settings.

These questions must not be combined. Otherwise the workflow might either take over a foreign Argo CD installation or skip a legitimate update just because an old installation appeared healthy.

---

## 3. Prerequisites

Before initiating Phase 3, confirm these conditions:

| Prerequisite | Why required | Source/evidence |
| --- | --- | --- |
| Phase 1 success with effective Deploy | Prevents changes from an invalid or Validate-only invocation | `validate_model` job outputs |
| Phase 2 Terraform success | Ensures IAM/IRSA and other AWS prerequisites are present | `terraform_sync_once` result |
| Correct EKS cluster/region/account | Prevents installation on an unintended cluster | Canonical environment and EKS/OIDC preflight |
| Approved CodeBuild runner and OIDC | Allows scoped deployment without static AWS keys | Corporate runner and `RUNNER_ROLE_ARN` |
| Helm and `kubectl` available | Needed for chart validation and release reconciliation | `phase3_argocd.py ensure-deploy-tools` |
| Private ECR chart repository permissions | Enables OCI chart publication and pull | Generated ECR role/policy and account permissions |
| Approved mirrored Argo CD, Redis and kubectl/AWS images | EKS workload has no assumed access to public image registries | `envs/dev/argocd/values.yaml` |
| AWS Load Balancer Controller and private DNS/ACM | Needed for internal UI ingress | Existing enterprise infrastructure |
| Argo CD namespace ownership is safe | Prevents takeover of foreign installation | Phase 3A read-only classification |
| Protected-environment approval | Authorizes application-layer mutation | Phase 3B job; distinct from Terraform governance |

**Do not create EKS or network components from this phase.** If their ownership is unclear, resolve it with the cloud platform/network team.

---

## 4. Canonical configuration and chart structure

### 4.1 Source-of-truth files

**File reference**

- **`envs/dev/environment.yaml`** — Region, EKS identity, ECR registry, internal host, shared ALB group, ACM certificate and IAM role identities
- **`envs/dev/argocd/values.yaml`** — Argo CD DEV replica/image, token-sync, internal ingress and runtime behavior
- **`helm/argocd/Chart.yaml`** — Wrapper Helm chart and pinned local upstream dependency
- **`helm/argocd/values.yaml`** — Reusable structural defaults; not a complete DEV deployment
- **`helm/argocd/templates/ecr-token-sync-*.yaml`** — CronJob, service account, Role and RoleBinding
- **`helm/argocd/templates/argocd-server-ingress.yaml`** — Private HTTPS ingress with standalone/shared ALB safety rules
- **`automation/phases/phase3/phase3_argocd.py`** — Phase 3 orchestration and local/published/reconciliation checks
- **`automation/phases/phase3/argocd_state.py`** — Read-only ownership classifier
- **`automation/phases/phase3/argocd_acceptance.py`** — Strict desired-state and live health classifier


### 4.2 Pinned wrapper and Argo CD versions

The wrapper chart `helm/argocd/Chart.yaml` is `argocd` **version 1.0.1**, with `appVersion v3.2.12`. It vendors upstream `argo-cd` chart **version 9.3.7** through `file://charts/argo-cd`. This permits local Helm rendering without fetching the chart from a public Helm repository during deployment.

The approved DEV overlay specifies private images including:

| Image role | Reviewed DEV image tag |
| --- | --- |
| Argo CD control plane | `aws-cloud-factory-infra-argocd:3.2.12` |
| Single-instance Redis | `aws-cloud-factory-infra-redis-alpine:8.2.3` |
| ECR token-sync utility image | `aws-cloud-factory-infra-aws-kubectl:1.33.13` |

The build validates rendered image references and rejects public registries and unresolved placeholder tags. This is an **image reference policy**, not independent proof that every image has an approved digest, license or vulnerability scan.

### 4.3 DEV deployment posture

The DEV configuration uses **one replica** each for the controller, Argo CD server, repo server and ApplicationSet controller. `redis-ha` is disabled and single Redis is enabled. Dex is disabled because the referenced public image is not mirrored/available in the restricted deployment path; the Argo CD default admin account is enabled, and default RBAC is `role:readonly`.

These settings are **DEV/POC choices**, not production-grade HA/SSO controls. Production design needs a specific SSO/MFA, administrator access, Redis HA, replica, backup and disaster-recovery review.

Argo CD's notifications controller being **enabled** is not evidence that GoldenGate-specific SNS/email alerting is implemented. Those are separate monitoring/alerting capabilities.

---

## 5. Ownership safety classifier — Phase 3A

### 5.1 States and actions

| State | Meaning | Workflow behavior |
| --- | --- | --- |
| **`ABSENT`** | No meaningful Argo CD namespace/CRD/release footprint exists | **Proceed** to protected approval and fresh installation |
| **`OWNED`** | Existing resources carry expected Helm/application ownership labels; they may be incomplete or out of date | **Proceed** to protected approval and reconciliation |
| **`BROKEN`** | Conflicting/foreign ownership, mixed partial resources or ambiguous state | **Block**; do not adopt or overwrite foreign objects |
| Inspection error | Kubernetes API unreachable, permission denied or malformed response | **Block**; never reinterpret as `ABSENT` |

`argocd_state.py` performs only read-only `kubectl get` operations. It checks relevant Argo CD CRDs, controllers, services, token-sync footprint, repository Secret ownership and the ingress. Ownership is confirmed by the appropriate chart/Helm labels, not just by matching a resource name.

**Important:** An existing Argo CD installation that is safely `OWNED` should still be reconciled on every authorized Deploy. `OWNED` does **not** mean `HEALTHY`.

### 5.2 Why the fail-closed rule is necessary

If `argocd-server-ingress` already exists with incompatible ownership labels, automatically installing a similarly named Helm release could hijack the shared internal ALB configuration. Likewise, a partial foreign Argo CD footprint can result in deletion or adoption risks. The workflow stops and requires operator investigation rather than “repairing” potentially unrelated resources.

### 5.3 Safe verification

Use the following **read-only** commands only from an approved, authenticated administrative runner/session:

```bash
kubectl get namespace argocd --show-labels
kubectl get deploy,statefulset,svc -n argocd
kubectl get crd | grep argoproj
kubectl get ingress argocd-server-ingress -n argocd -o wide
```

These commands display live state. They do not change it; however, they require authorized cluster access.

**[EVIDENCE PLACEHOLDER — Phase 3A ownership classification output and read-only resource inventory; preserve the exact selected state and redacted diagnostics.]**

---

## 6. Application authorization — Phase 3B

### 6.1 Approval arrangement

The MAIN flow places the **single GoldenGate-owned protected-environment approval** after Terraform completion and successful Phase 3A ownership preflight, but before Argo CD platform reconciliation and later application phases. `goldengate_deploy_authorization` runs on `ubuntu-latest` and uses the selected protected GitHub environment; it does not need AWS credentials or mutate resources.

This is separate from the **corporate Terraform governance** and its current override-default issue documented in Phases 1 and 2. One approval does not silently replace the other.

### 6.2 Standalone Argo CD workflow

`.github/workflows/20-sub-argocd.yaml` is also independently callable through `workflow_dispatch`. A direct standalone invocation uses its own protected-environment authorization. The `orchestrated_by_main=true` flag is available **only through internal `workflow_call`** after MAIN has already approved the deployment; this prevents duplicate approval requests while avoiding an unauthenticated bypass.

**Do not manually set or simulate `orchestrated_by_main=true` as an operational shortcut.** The intended user interface for normal full-stack deployment remains MAIN.

**[EVIDENCE PLACEHOLDER — Approved protected-environment review, reviewer decision and linked corporate run. Do not include confidential change notes in public documentation.]**

---

## 7. Build, publish and reconcile — Phase 3C

### 7.1 Local chart validation

The standalone-capable workflow's `build_publish_and_deploy` job delegates the implementation to `phase3_argocd.py`. Before obtaining live AWS credentials, it:

1. Validates the environment contract and required Helm/`kubectl` tools.
2. Derives run-scoped chart metadata, including `0.1.<GITHUB_RUN_NUMBER>` as the packaged OCI chart version.
3. Verifies the vendored upstream chart exists and the wrapper has the expected local dependency.
4. Compares the committed Argo CD ECR-read IAM policy against the **exact** policy generated from the canonical environment—no extra/stale/wildcard grants.
5. Checks that `ecrTokenSync.repositories` names match the exact IAM-authorized repository set.
6. Runs Helm dependency build, lint and template; validates the token-sync Role/CronJob and private ingress structure.
7. Rejects rendered public-registry image references and unresolved placeholder tags.
8. Packages the Helm wrapper and keeps the rendered manifest as deployment evidence.

**Implementation caveat:** The helper currently **logs a warning and continues** if `helm dependency build` exits nonzero. It still performs lint/render and requires the vendored dependency, but a nonzero dependency-build return is not itself a hard stop. This deserves CI policy review rather than an unsupported claim that every package step fails closed.

### 7.2 Private ECR publication

Once credentials are obtained using GitHub OIDC, the workflow:

- Gets an ECR authorization password and passes it directly to `helm registry login --password-stdin`, without printing it.
- Checks whether the ECR chart repository exists. Only an explicit `RepositoryNotFoundException` allows creation; unrelated AWS failures are not treated as absence.
- Publishes `helm/argocd` as an OCI chart in private ECR.
- Performs a subsequent `helm pull` for the exact version to verify it is retrievable.

**Registry security nuance:** The helper creates the OCI chart repository with `scanOnPush=true` and **`image-tag-mutability=MUTABLE`** if the repository is absent. Thus the chart publication path should **not** be described as enforcing immutable artifact tags. Version uniqueness/overwrite controls and digest-based release evidence need separate review.

### 7.3 Stateful reconciliation command

Phase 3C builds an authorized EKS kubeconfig using the cross-account deployment role, ensures the `argocd` namespace exists and is labeled, then runs the equivalent of:

```bash
helm upgrade --install argocd   "oci://<approved-ecr>/helm/argocd"   --version "<validated-run-chart-version>"   --namespace argocd   --values envs/dev/argocd/values.yaml   --wait --atomic --cleanup-on-fail --timeout 15m
```

The actual orchestrator also passes environment-derived `--set-string` overrides for private image repositories, ECR role/region, ingress host, certificate and ALB group. The above snippet is **illustrative**, not a recommended standalone bypass of the workflow or its approvals.

**Helm `--atomic`** provides a release-level rollback on failed install/upgrade. It is **not** a substitute for EFS backups, Kubernetes cluster DR, or a GoldenGate checkpoint/trail recovery plan.

### 7.4 Why reconciliation is not skipped on `OWNED`

An existing Argo CD installation may have the correct owner but an old image tag, missing token-sync Secret, changed ingress, or stale desired-state settings. `helm upgrade --install` reapplies committed configuration. The ownership preflight allows this update, and Phase 3D checks whether it actually converged.

---

## 8. Private Helm OCI authentication — in-cluster token refresh

![Private ECR OCI publication, token sync and Argo CD consumers](https://drive.google.com/thumbnail?id=1QYpJ9kMd5r3goltuH0SDNY9OmvUj5Kl9&sz=w1700)

*Figure 2 — The GitHub runner can publish the chart, while a dedicated in-cluster CronJob maintains Argo CD repository credentials for later chart retrieval.*

### 8.1 Why a token-sync CronJob is necessary

The cluster has no assumed public internet route for OCI artifacts. Argo CD needs valid access to private AWS ECR Helm repositories over time. A one-time deployment token is insufficient for a long-running reconciler. The dedicated `argocd-ecr-token-sync` CronJob obtains a new ECR login token using its own IRSA-bound service account and updates Argo CD repository Secrets.

This is **Helm chart repository authentication**. GoldenGate **container image pulls** are performed through EKS image-pull permissions and cross-account ECR policy, not through these Argo CD repository Secrets.

### 8.2 Four configured OCI repository Secrets

| OCI repository path in ECR | Argo CD repository Secret |
| --- | --- |
| `helm/goldengate` | `argocd-ecr-goldengate-oci` |
| `helm/goldengate-monitor` | `argocd-ecr-goldengate-monitor-oci` |
| `helm/goldengate-platform` | `argocd-ecr-goldengate-platform-oci` |
| `helm/amazon-cloudwatch-observability` | `argocd-ecr-amazon-cloudwatch-observability-oci` |

The `helm/argocd` package itself is published by Phase 3, while the CronJob manages these **four downstream chart repository entries**.

### 8.3 Scheduled behavior and security contract

Current DEV values:

```yaml
ecrTokenSync:
  enabled: true
  schedule: "0 */6 * * *"
  serviceAccountName: argocd-ecr-token-sync
```

The schedule runs **every six hours in the Kubernetes CronJob scheduler's configured timezone**; do not assume that means a specifically timed Dubai-local job without confirming scheduler timezone behavior.

The rendered CronJob uses `concurrencyPolicy: Forbid`, `backoffLimit: 1`, `activeDeadlineSeconds: 300`, region-aware AWS STS endpoints, and AWS CLI paths under `/tmp`. It uses the dedicated `argocd-ecr-token-sync` service account and creates/updates repository Secrets with `argocd.argoproj.io/secret-type=repository`, `type: oci` and the appropriate `oci://` URL.

The Kubernetes Role permits `create` for Secrets (not resource-name-scoped, since the object does not yet exist) and **`get`/`update`/`patch`** for the four named Secrets. It does not grant `delete`, `list` or `watch` to the token-sync Role. The corresponding IAM policy is checked for an exact registry repository set.

### 8.4 Immediate post-deployment verification

Rather than waiting six hours after first installation, Phase 3C creates a one-off Job from the CronJob and waits **up to 180 seconds** for success. It then verifies all four Secret names, required repository labels and expected OCI URLs. The verification Job is deleted on success; it is **retained for investigation on failure/timeout**.

Do not dump Secret YAML/data or ECR passwords to Confluence or troubleshooting chat. Verification should display only object names, labels and sanitized nonsecret URL metadata.

---

## 9. Internal ALB ingress and routing

![Argo CD resident internal ALB ingress and strict health checks](https://drive.google.com/thumbnail?id=1k4LpGPliG_qwNQ7GhEcBA0d0h7bpLy9z&sz=w1700)

*Figure 3 — The Argo CD server Ingress is the resident anchor for the shared internal ALB group. Later applications join it using shared-mode rules without duplicating exclusive ALB annotations.*

### 9.1 Ingress design

The Argo CD server remains a **`ClusterIP`** service and is presented through `argocd-server-ingress`, using the AWS ALB Ingress Controller contract. The configuration in `envs/dev/argocd/values.yaml` specifies:

**Setting reference**

- **`argocdServerIngress.enabled`** — `true`
- **`mode`** — `standalone` (resident anchor of the named shared ALB group)
- **`ingressClassName`** — `alb`
- **`serviceName` / `servicePort`** — `argocd-server` / `443`
- **`targetType`** — `ip` (required for ClusterIP backend)
- **`backendProtocol`** — `HTTPS`
- **`listenPorts`** — HTTPS `443`
- **`healthcheckProtocol` / `healthcheckPath`** — HTTPS / `/healthz`
- **`scheme`** — `internal` (standalone anchor owns the exclusive group property)
- **`host`, ALB group, ACM certificate** — Injected from the canonical environment, not duplicated into the DEV overlay


An ALB IngressGroup enables multiple application ingresses to use the same load balancer. Argo CD starts as the **resident/anchor** ingress while no GoldenGate runtime or monitor ingress is yet reconciled. Later runtime/monitor ingresses can join the named group in `shared` mode.

### 9.2 Exclusive versus per-ingress annotations

The standalone Argo CD ingress owns the ALB-level `scheme: internal`. Per-ingress properties such as listener, group, target type and ACM certificate are still declared so the ALB Controller can correctly produce HTTPS rules. Joining applications **must not repeat the exclusive scheme annotation** or independently invent corporate subnet/security-group/CIDR values.

The configuration intentionally leaves `sslPolicy`, subnets, security groups, inbound CIDRs and ALB attributes unspecified for controller/platform discovery. That is **not** evidence of a known fixed subnet list or an unrestricted ingress policy. Actual load balancer placement and firewall reachability must be verified with the network team.

### 9.3 Ingress acceptance

Phase 3 checks rendered and live ingress structure, including namespace, host, backend port, ingress class, target type, group name/order, certificate, HTTPS listener, healthcheck settings and resident `scheme`. It waits **up to 900 seconds** for the AWS Load Balancer Controller to publish an ingress load-balancer address. An incorrect live hostname is an immediate failure, not a transient condition.

**[EVIDENCE PLACEHOLDER — sanitized Ingress description with owner labels, HTTPS listener/ALB address, target health and corporate DNS/ACM validation.]**

---

## 10. Strict health acceptance — Phase 3D

### 10.1 Independent classifier

After the specialist workflow's Helm reconciliation and bounded checks succeed, `validate_argocd_ready` reruns an independent, read-only `strict-acceptance` command using `automation/phases/phase3/argocd_acceptance.py`.

This checker distinguishes **`HEALTHY`** from **`BROKEN`** or an inspection failure and checks the *current actual state*, not the success output of a previous Helm command.

### 10.2 Acceptance matrix

**Component or contract reference**

- **Required Argo CD CRDs** — Required Application and ApplicationSet API extensions exist
- **Core Deployments/StatefulSets** — Ownership and desired generation/replica readiness match
- **Kubernetes Services** — Required services exist
- **ECR-token-sync identity** — ServiceAccount has correct IRSA role; Role and RoleBinding exist
- **CronJob** — Token-sync CronJob exists and is not suspended
- **Repository Secrets** — All four exist with correct Argo CD repository labels and exact OCI URL paths
- **Ingress enabled** — Correct owner labels, host, backend, ingress class, ALB annotations and assigned load-balancer address
- **Ingress disabled in desired config** — Old ingress must be pruned; a still-present object is **not silently accepted**
- **Inspection error** — Missing permissions, network failure or invalid JSON fails acceptance rather than reporting HEALTHY


A fresh acceptance check ensures configuration **drift** (difference between desired and live values) is not mistaken for success. Phase 3D's result is forwarded to later phases as an explicit output and condition.

### 10.3 GitHub evidence

**[EVIDENCE PLACEHOLDER — Phase 3A ABSENT/OWNED preflight, protected approval record, Phase 3C image/chart/Helm/token-sync evidence and Phase 3D HEALTHY result from run #92.]**

---

## 11. Operator validation and expected outputs

Use **read-only** commands from an authorized cluster session. Do not use `kubectl apply` or `helm upgrade` manually to bypass the workflow.

### 11.1 Check the Argo CD platform

```bash
kubectl get pods -n argocd
kubectl get deploy,statefulset,svc -n argocd
kubectl get crd | grep argoproj
kubectl get ingress argocd-server-ingress -n argocd -o wide
helm status argocd -n argocd
```

**Expected:** core workloads ready, Helm release deployed, required Argo CD CRDs present and ingress publishing an ALB address. This does **not** mean GoldenGate runtime Applications exist yet.

### 11.2 Check token-sync infrastructure without viewing secrets

```bash
kubectl get serviceaccount argocd-ecr-token-sync -n argocd
kubectl get role,rolebinding argocd-ecr-token-sync -n argocd
kubectl get cronjob argocd-ecr-token-sync -n argocd
kubectl get secrets -n argocd   -l argocd.argoproj.io/secret-type=repository
```

**Expected:** CronJob enabled, service account/Role/RoleBinding present and all four OCI repository Secret names visible. Do not use commands that print password data; inspecting individual Secret values requires elevated approval and is not necessary for routine acceptance.

### 11.3 Repository-side checks

A local chart render requires the repository, vendored chart, compatible Helm and the appropriate environment-derived nonsecret values. The approved workflow provides these consistently. For focused offline review, inspect the chart and tests rather than attempting an unauthenticated cluster reconcile.

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check
python3 automation/phases/phase3/argocd_state.py --help
python3 automation/phases/phase3/argocd_acceptance.py --help
python3 automation/phases/phase3/phase3_argocd.py --help
```

The `--help` calls are interface inspections; actual ownership/acceptance checks contact the target Kubernetes API and require approved credentials.

---

## 12. Troubleshooting and safe recovery

| Symptom | Likely cause | Recommended safe investigation |
| --- | --- | --- |
| Phase 3A returns `BROKEN` | Foreign or ambiguously owned Argo CD, old labels, partial installation | Review exact resource labels and ownership; **do not adopt/delete automatically** |
| Phase 3A inspection error | `kubectl` authorization, API connectivity or malformed response | Confirm correct role, cluster context and network; do not treat as ABSENT |
| Authorization waiting or denied | Protected GitHub environment approval not completed | Request authorized reviewer action; don't enable a bypass flag |
| Helm chart local validation fails | Vendored chart missing, IAM repo set drift, public image or ingress mismatch | Fix reviewed source/values/policy under PR and rerun |
| `helm dependency build` warns | Dependency resolution attempt failed while local vendored chart exists | Investigate; lint/render may continue, but don't claim full dependency stage passed |
| ECR repository discovery failure | IAM, endpoint, network, token or unavailable ECR API | Distinguish `RepositoryNotFoundException` from access failure; no blind create |
| ECR chart published but Argo cannot retrieve | Expired token or repository Secret mismatch | Check CronJob, IRSA, regional STS, four Secret names and OCI URLs |
| CronJob cannot update Secrets | Insufficient Kubernetes Role or wrong service account | Check scoped RBAC and service-account IRSA; don't grant wildcard admin |
| Token-sync verification Job times out | AWS auth, regional STS, ECR policy, DNS or Kubernetes Secret update | Inspect retained verification Job logs, redacting credentials |
| ALB ingress has no address after bounded wait | ALB controller, subnet/service discovery, target group or network policy | Inspect ingress events and platform dependencies; no guessed SG/subnet settings |
| Ingress host mismatched | Canonical environment/Helm values drift | Correct desired configuration via approved workflow; not an ad hoc patch |
| Argo CD Helm deployed, Phase 3D `BROKEN` | Actual pods/CRDs/ingress/Secret state differs from desired | Use independent acceptance diagnostics; never mark green from Helm output alone |
| Argo CD is healthy but no GoldenGate Applications appear | Phase 3 does not create Applications | Continue authorized downstream application/runtime phase; don't classify Phase 3 as failed |
| Argo CD admin account or Dex production concern | DEV security choices | Record security finding; plan SSO/RBAC and HA hardening before production |

### 12.1 Non-destructive recovery principles

- Do not delete the `argocd` namespace, CRDs, repository Secrets or Helm release simply because a reconciliation check failed.
- Do not patch ownership labels to make a foreign resource look owned.
- Do not replace enterprise ALB settings with guessed subnet/CIDR values.
- Do not dump AWS/ECR credentials, Kubernetes Secret `data` or tokens into logs and Confluence.
- Do not reset EFS `/u02` or GoldenGate process metadata; this phase must not mutate CDC state.
- Use the approved workflow and evidence-driven diagnosis. Helm `--atomic` is bounded release-level protection, not comprehensive cluster/application disaster recovery.

---

## 13. Security and operational review

| Control | Observed implementation | Remaining review |
| --- | --- | --- |
| Deployment authorization | One protected approval for MAIN application stages; separate direct-standalone approval | Confirm actual reviewers and corporate policy |
| Cross-account authentication | Short-lived GitHub OIDC and scoped role assumption | Validate role trust, access logs and credential isolation |
| Chart provenance | Local vendored chart; versioned OCI chart published to private ECR | Digest, immutable promotion, signing/scanning and source approval |
| Image restriction | Public-registry references rejected during local validation | Approved image scans and node pull evidence |
| OCI token lifecycle | In-cluster IRSA CronJob, 6-hour refresh, exact Secret allowlist | Token-failure alerts, CronJob monitoring and credential leak review |
| RBAC | Argo CD default `role:readonly`; token-sync Secret Role scoped by name/verb | DEV admin account enabled; production SSO/MFA and least privilege |
| Private ingress | Internal scheme, ACM certificate, HTTPS backend and named group | Verify corporate DNS, network policy, TLS/cipher profile |
| Availability | Single replica DEV Argo CD/Redis; HA disabled | Production HA, backup/restore, RPO/RTO design not proven |
| Release rollback | Helm `--atomic --cleanup-on-fail` | Broader stateful recovery and CRD change/rollback risks |
| Documentation fidelity | Manager diagrams are architecture references; code is as-built | Bank architecture sign-off and evidence attachment |

The current MAIN Terraform governance-override default issue (documented as GOV-01 in earlier pages) also applies to the prerequisite chain; Phase 3's protected approval is **not** a remediation for that default.

---

## 14. Manager POC requirements and acceptance mapping

| Manager requirement / expectation | Phase 3 response | Status |
| --- | --- | --- |
| GitHub Actions CI/CD and automated deployment | Protected MAIN → grouped Argo CD workflow → private Helm reconciliation | Implemented; MAIN success evidence available |
| Helm-based GoldenGate environment | Argo CD platform and OCI repository groundwork; later phase creates runtime applications | **Phase 3 platform completed, runtime creation later** |
| Private container registry and supply chain | Vendored Argo chart, mirrored private images, OCI chart in Engineering ECR | Implemented; formal artifact approval evidence pending |
| IAM/RBAC, secrets and network isolation | Separate token-sync IRSA/Role, internal ALB ingress, scoped account identity | Implemented; security review pending |
| Standardized operational deployment | Ownership classifier, immutable input model, explicit approvals, state convergence | Implemented; negative-path evidence pending |
| Observability/alerts | Argo CD readiness checks, token sync verification, notifications controller installed | **Not evidence of GoldenGate SNS/alarms** |
| Failure/restart behavior | Helm release atomic rollback and bounded checks | Not a substitute for EKS/Argo HA or CDC disaster recovery |
| Containerized GoldenGate runtime | Argo CD prerequisite control plane | Runtime and CDC evidence belong to later chapters |
| Documentation, risks, runbooks and handover | This page plus evidence and risks below | Engineering draft; final reviewer approval pending |

### 14.1 Distinguishing reference and as-built features

The manager's illustrative diagram contains runtime utility/Fluent Bit sidecars, an alerter and a Kafka/DAA follow-on path. **None of these should be inferred from a successful Phase 3 Argo CD installation.** The implemented GitOps architecture has a standalone Argo CD platform, dedicated token refresh, shared DaemonSet logging later, a separate passive monitor, and DBA-managed GoldenGate replication processes.

---

## 15. Evidence checklist and risk register

### 15.1 Evidence to capture for Confluence

| Evidence ID | Required artifact | Expected result |
| --- | --- | --- |
| P3-01 | Phase 3A ownership preflight in corporate run | `ABSENT` or `OWNED`, no `BROKEN` |
| P3-02 | Protected environment approval | Single authorized application approval after Terraform and preflight |
| P3-03 | Wrapper Helm validation/lint/render/package logs | No public image refs, correct chart/dependency and four repositories |
| P3-04 | Private ECR OCI chart publication and pull | Exact `helm/argocd` chart/version available |
| P3-05 | Helm release status and Argo CD pods | Release deployed and required workloads ready |
| P3-06 | ECR token-sync CronJob, verification Job and Secret metadata | Four Secrets, correct OCI URLs, no credential content |
| P3-07 | Argo CD ingress and ALB | Private HTTPS ingress with correct host/group/ACM and published address |
| P3-08 | Phase 3D independent strict acceptance | `HEALTHY`; diagnostics if failed |
| P3-09 | Source/runner SHA and change approval | Traceable approved deployment version |
| P3-10 | Production-hardening review, when applicable | SSO, default admin, Redis HA, artifacts and recovery decisions |

**[SCREENSHOT PLACEHOLDER — Approved Phase 3 screenshot gallery, sanitized. Do not attach unapproved internal hostnames, auth tokens, ECR password or credential-bearing Secret YAML.]**

### 15.2 Open items

| ID | Finding | Required decision |
| --- | --- | --- |
| P3-SEC-01 | DEV has `admin.enabled=true` and Dex disabled | Production SSO/MFA/RBAC design and review |
| P3-HA-01 | Single replica control-plane and Redis | Define production HA/backup and restore acceptance |
| P3-ART-01 | New ECR OCI chart repo uses mutable tags | Specify immutable promotion/version policy or approved exception |
| P3-VAL-01 | Dependency build failure is tolerated as warning | Review whether production pipeline should fail hard |
| P3-OBS-01 | Token-sync CronJob lifecycle needs proactive monitoring | Configure scheduled-job failure alarms and tested recovery |
| P3-NET-01 | Shared ALB placement is controller-discovered | Capture approved network/IngressGroup placement/ownership evidence |
| P3-SEC-02 | Generated policy exact equality protects token-sync repo set | Formal IAM/RBAC least-privilege verification and evidence |
| P3-EVD-01 | Phase 3 run log/actual corporate commit not attached | Add protected approval, chart digest, acceptance screenshots |
| P3-GOV-01 | MAIN Terraform override default remains inconsistent with normal governance intent | Resolve through approved change, not by changing Phase 3 approval |

---

## 16. Source index, diagrams and revisions

### 16.1 Diagram files

**Figure details**

- **1** — [`diagram-p-phase3-control-flow.svg`](assets/diagrams/diagram-p-phase3-control-flow.svg); Ownership, approval, reconciliation and strict acceptance
- **2** — [`diagram-q-phase3-oci-private-ecr.svg`](assets/diagrams/diagram-q-phase3-oci-private-ecr.svg); Private ECR chart publication and in-cluster token refresh
- **3** — [`diagram-r-phase3-alb-and-drift.svg`](assets/diagrams/diagram-r-phase3-alb-and-drift.svg); Argo CD resident internal ALB ingress and post-reconcile health


All diagrams follow the documentation set's white/navy/teal visual theme and are embedded as **complete native SVG illustrations**. The three files were rebuilt in revision 1.1 after an SVG-generation defect escaped portions of the diagram markup into a footer text field. Diagram content now includes its intended panels, connectors and labels as native SVG elements. Export to approved Confluence formats as needed.

### 16.2 Source-to-feature map

**Source reference**

- **`.github/workflows/00-main-goldengate-orchestrator.yaml`** — MAIN Phase 3 gating and Phase 3 result handoff
- **`.github/workflows/30-phase-argocd-orchestration.yaml`** — Jobs 3A–3D and approval topology
- **`.github/workflows/20-sub-argocd.yaml`** — Standalone-capable Helm build/publish/reconcile specialist workflow
- **`automation/phases/phase3/phase3_argocd.py`** — Implementation of Phase 3 actions and bounded verification
- **`automation/phases/phase3/argocd_state.py`** — Read-only `ABSENT/OWNED/BROKEN` owner classifier
- **`automation/phases/phase3/argocd_acceptance.py`** — Independent strict `HEALTHY/BROKEN` checker
- **`envs/dev/argocd/values.yaml`** — DEV replica, images, CronJob, OCI repositories and internal ingress
- **`helm/argocd/Chart.yaml`, `helm/argocd/charts/argo-cd/`** — Versioned wrapper and locally vendored upstream chart
- **`helm/argocd/templates/ecr-token-sync-*.yaml`** — IRSA service account, Role, RoleBinding and CronJob
- **`helm/argocd/templates/argocd-server-ingress.yaml`** — Standalone/shared internal ALB contract
- **`envs/dev/policies/argocd-ecr-oci-read-dev/`** — Exact private ECR repo permissions
- **`automation/phases/phase3/tests/`** — Unit coverage for ownership, orchestration and acceptance


### 16.3 Related pages

- [00 — Architecture & Implementation Overview](00-overview.md)
- [01 — Detailed Solution Architecture](01-executive-architecture.md)
- [02 — Phase 1 Deployment Model](02-phase1-deployment-model.md)
- [03 — Phase 2 AWS Infrastructure](03-phase2-aws-prerequisites.md)
- [05 — Phase 4 Platform, Security & Observability](05-phase4-platform-observability.md) 
- [06 — Phase 5 GoldenGate Runtime Deployment](06-phase5-runtime-deployment.md) 
- [07 — Phase 6 Monitoring & Final Acceptance](07-phase6-monitor-acceptance.md) 
- [08 — PostgreSQL → SQL Server CDC](08-pg-to-mssql-replication.md) 
- [09 — Operations, Troubleshooting & Recovery](09-operations-troubleshooting-recovery.md) 
- [10 — POC Results & Production Readiness](10-poc-results-production-readiness.md) 

**[CONFLUENCE INTERNAL-LINK PLACEHOLDER]** Replace links to unpublished pages after they have been created and reviewed.

### 16.4 Change history

| Version | Date | Description | Review |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Initial Microsoft Learn–style Phase 3 reference: terminology, prerequisites, architecture, four-step gated convergence, private OCI/ECR, token refresh, ingress, acceptance, troubleshooting and three embedded diagrams | Technical/security/operations review pending |
| 1.1 | 05-Nov-2026 | Rebuilt and verified all three incomplete SVG diagrams; corrected missing panels, arrows and labels caused by escaped markup in the generated SVG footer | Visual defect corrected; technical approval pending |

**Publication review:** Confirm corporate source SHA and workflow evidence, verify sensitive image content, inspect the three diagrams against the live architecture, and obtain cloud platform, GitOps, security and network sign-off before the final Confluence publication.

---

*Documentation is version-controlled, but the deployment evidence and production approval remain separate artifacts. Update this page when Argo CD/OCI versions, approval model, IAM/Ingress configuration or downstream Application creation responsibilities change.*


*Publication QA (06-Nov-2026): Reframed selected reference tables as concise lists, added a reader path and checked navigation and evidence boundaries. Final browser/Confluence diagram inspection and bank sign-off remain pending.*
