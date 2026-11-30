# 05 — Phase 4: Platform, Security & Observability

> **Oracle GoldenGate on AWS EKS — implementation guide and architecture reference**  
> Understand and operate the shared Kubernetes platform, namespace and IAM ownership, Fluent Bit logging, CloudWatch OTel metrics, and non-disclosing shared-secrets validation.

**Document details**

- **Document ID** — GG-EKS-POC-PH4-001
- **Version / baseline** — 1.0 — 05 November 2026
- **Status** — **Engineering draft — cloud/platform, information security, DBA and observability review pending**
- **Environment** — DEV POC; AWS `eu-west-1`; EKS `gg-poc-dev`
- **Code reviewed** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; use the approved workflow run to identify the exact deployed revision
- **Manager reference** — Supplied `GoldenGate_EKS_POC_Extracted_Document.docx`, current 19c PROD/DR diagram, conceptual pod diagram and multi-account AWS reference
- **Corporate deployment evidence** — MAIN run #92, 05-Nov-2026: six-phase workflow shown successful; isolated Phase 4 job logs/evidence to attach
- **Parent pages** — **00 — Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 — Detailed Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) · **02 — Phase 1** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) · **03 — Phase 2** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) · **04 — Phase 3** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation)


**Scope rule:** This page documents the **as-built** Phase 4 platform and observability code and the live POC evidence we have. The manager’s proposed utility sidecar, Fluent Bit sidecar, Kafka/DAA path and separate `gg-alerter` are **reference architecture elements, not deployed Phase 4 features**. GoldenGate Extract/Replicat creation and database CDC belong to operator-led configuration and later evidence pages.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication and real screenshot requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Original evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Explanatory SVG diagrams are not substitutes for live evidence.

## Quick navigation

**Purpose** (Confluence link target: `#1-purpose-and-expected-result`; link after page creation) · **Concepts** (Confluence link target: `#2-terminology-for-new-team-members`; link after page creation) · **Job DAG** (Confluence link target: `#3-phase-4-seven-job-deployment-lifecycle`; link after page creation) · **Platform** (Confluence link target: `#4-shared-goldengate-kubernetes-platform`; link after page creation) · **Fluent Bit** (Confluence link target: `#5-fluent-bit-centralized-container-logging`; link after page creation) · **CloudWatch** (Confluence link target: `#6-cloudwatch-opentelemetry-container-insights`; link after page creation) · **Secrets** (Confluence link target: `#7-shared-secrets-and-identity-validation`; link after page creation) · **Security** (Confluence link target: `#8-security-and-governance-controls`; link after page creation) · **Procedures** (Confluence link target: `#9-validation-and-expected-results`; link after page creation) · **Troubleshooting** (Confluence link target: `#10-troubleshooting-and-recovery`; link after page creation) · **Traceability** (Confluence link target: `#11-manager-requirements-and-evidence-matrix`; link after page creation) · **Risk register** (Confluence link target: `#12-known-limitations-and-production-readiness`; link after page creation) · **References** (Confluence link target: `#13-source-files-diagrams-and-change-log`; link after page creation)

---

## 1. Purpose and expected result

### 1.1 Why Phase 4 exists

GoldenGate runtime deployments need shared supporting resources before a single GoldenGate StatefulSet can be admitted safely: a namespace with one clearly defined owner, a shared IRSA-enabled runtime ServiceAccount, a dedicated least-privilege container-log shipping agent, a separate cluster metrics deployment, and metadata verification that the required administration/TLS secrets exist.

The manager’s POC requirements include *namespace design, IAM/RBAC, secret handling, centralized logs, EKS/container telemetry, monitoring, alerting and operational runbooks*. Our implementation divides these responsibilities across Phase 2 infrastructure, Phase 3 Argo CD, Phase 4 shared components, Phase 5 GoldenGate runtimes, and Phase 6 the passive GoldenGate process monitor. This separation avoids conflicting Kubernetes resource owners and conflating container health with database replication health.

### 1.2 What success means

Phase 4 is complete, for an authorized Deploy, when:
1. Phase 3’s Argo CD wrapper **and** its internal Phase 3D strict acceptance succeeded.
2. The GoldenGate Platform branch safely classified existing resources as `ABSENT` or `OWNED`, reconciled its current Helm desired state, and independently returned `HEALTHY`.
3. The CloudWatch Observability branch independently completed the same ownership → reconciliation → `HEALTHY` contract.
4. The final Phase 4G read-only gate confirmed **exactly three canonical shared Secrets Manager objects**, each with an `AWSCURRENT` version, in the expected workload account.
5. The workflow publishes exact internal job statuses so Phase 5 cannot treat a skipped/broken predecessor as a successful deployment.

**Important:** A successful Phase 4 does **not** establish that historical logs were ingested, every CloudWatch metric has data, alarms notify on call, or GoldenGate is replicating real database changes. Those are separate verification responsibilities.

### 1.3 Phase ownership boundaries

**Phase / component reference**

- **Phase 2** — AWS IAM roles, protected secret resource identities, EFS, DynamoDB and CloudWatch log groups
- **Phase 3** — Argo CD control-plane installation, private OCI credential refresh and internal ingress
- **Phase 4 — this page** — Shared `goldengate-dev` namespace identity, shared runtime ServiceAccount, Fluent Bit DaemonSet, metrics-only CloudWatch Observability and shared secret **metadata** checks
- **Phase 5** — GoldenGate engine runtime StatefulSets, CSI mounts, startup identity logic and enterprise CA trustpoint registration
- **Phase 6** — Passive `gg-monitor` fleet/process status and separately gated GoldenGate-specific metrics
- **Authorized DBA** — Source/target database grants, publications, logical slots, Extracts, Replicats, trails, paths and checkpoint configuration


---

## 2. Terminology for new team members

**Term reference**

- **Canonical configuration** — The one authoritative source of a setting; other components derive it rather than duplicate it; `envs/dev/environment.yaml` supplies cluster, namespaces, registry, roles and log group names
- **Shared platform** — Kubernetes objects used by multiple GoldenGate runtimes; Runtime namespace, `gg-runtime-sa`, and shared logging infrastructure
- **ServiceAccount** — Kubernetes identity assigned to a pod; All four GoldenGate runtimes use `gg-runtime-sa`
- **IRSA** — IAM Roles for Service Accounts; maps a Kubernetes pod identity to an AWS role; `gg-runtime-sa`, `gg-fluent-bit` and `cloudwatch-agent` have distinct roles
- **DaemonSet** — Kubernetes controller that schedules one matching pod per eligible node; Fluent Bit tails node container logs; CloudWatch Agent collects node telemetry
- **ConfigMap** — Non-secret Kubernetes configuration object; Holds the Fluent Bit input/filter/output pipeline
- **Fluent Bit** — Lightweight log collector and forwarder; Sends approved container stdout/stderr records to CloudWatch Logs
- **Container Insights** — AWS EKS/node/pod/container telemetry facility; CloudWatch Observability OTel mode supplies platform metrics
- **OpenTelemetry (OTel)** — Standardized telemetry collection and processing model; CloudWatch Agent operator/agents implement the chosen metrics-only path
- **Ownership preflight** — Read-only test of whether existing resources belong to the expected deployment; `ABSENT` / `OWNED` / `BROKEN`; not a readiness check
- **Reconciliation** — Applying the current declared configuration to safe, owned resources; Argo CD continuously manages platform/observability Applications
- **Strict acceptance** — Fresh, read-only check of actual resources after reconciliation; Requires `HEALTHY`, not merely successful Helm publish or Argo command
- **`AWSCURRENT`** — Secrets Manager version label designating the current version; Phase 4G verifies label existence; it never reads the secret value
- **TTL** — Time-to-live, an expiry field often used for stored state; Relevant to DynamoDB monitor tables (provisioned earlier), not an EFS retention or GoldenGate trail cleanup guarantee


**Architectural principle:** Canonical does *not* mean “everything in one file.” Shared environment values have one owner, while each GoldenGate runtime has its own descriptor and independently persisted GoldenGate configuration. Canonical values still require live-state validation.

---

## 3. Phase 4 seven-job deployment lifecycle

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-s-phase4-seven-job-dag.png — Phase 4 seven-job platform, observability and secrets DAG]**

*Figure 1 — Two parallel reconciliation branches join at the shared-secrets gate. For Deploy, Phase 4G requires both branches’ strict acceptance. For Validate, the platform/observability branches skip and the read-only shared-secret validation can still execute.*

### 3.1 MAIN-facing workflow wrapper

`.github/workflows/40-phase-platform-observability-shared-secrets.yaml` is `workflow_call` only. It groups seven real existing jobs (4A–4G) into one clean MAIN-facing phase while retaining individual job conditions. It synchronously calls the specialist workflows; it does **not** create detached background operations.

| Job | Code/workflow | Actual behavior |
| --- | --- | --- |
| **4A — Platform ownership preflight** | `phase4_platform.py ownership-preflight` and `platform_state.py` | Read-only platform ownership classification |
| **4B — Platform reconcile** | `30-sub-platform.yaml` | Publish validated platform chart and reconcile Argo CD Application |
| **4C — Platform strict acceptance** | `platform_acceptance.py` via `phase4_platform.py` | Require exact desired-state `HEALTHY` |
| **4D — Observability ownership preflight** | `phase4_observability.py ownership-preflight` and `observability_state.py` | Read-only metrics installation ownership |
| **4E — Observability reconcile** | `40-sub-observability.yaml` | Verify private chart/images, reconcile Argo CD Application |
| **4F — Observability strict acceptance** | `observability_acceptance.py` via `phase4_observability.py` | Require OTel agent/resource `HEALTHY` |
| **4G — Shared-secrets validation** | `phase4_shared_secrets.py validate` | Confirm three Secrets Manager objects and their `AWSCURRENT` versions; **read-only** |

### 3.2 Why branches reconcile even when already installed

The ownership check is not a desired-state comparison. `ABSENT` and `OWNED` are both safe to **reconcile on every approved Deploy** so that a new Fluent Bit image, IRSA role, chart version or agent configuration actually reaches the cluster. `BROKEN` or inspection errors block mutation. A healthy-looking old installation is not a reason to skip reconciliation.

Only the **post-reconcile acceptance** classifier may declare `HEALTHY`. It verifies expected Argo CD synchronization, ready resources and exact important settings.

### 3.3 Validate versus Deploy behavior

| Mode | Platform branch 4A–4C | Observability branch 4D–4F | Shared-secret check 4G |
| --- | --- | --- | --- |
| **MAIN Validate** | Skipped (no cluster mutation) | Skipped (no cluster mutation) | **Runs** when Phase 1 passed; read-only AWS metadata check |
| **MAIN Deploy** | Requires Phase 3 success and Argo CD readiness; reconciles and tests | Same prerequisite; independently reconciles and tests | **Runs only after** successful Phase 2, Phase 4C and Phase 4F |
| **Standalone Platform/Observability Validate** | Specialist workflow performs permitted preparation/render checks, no reconcile | Same for observability, although it resolves private ECR artifacts with credentials | Separate from MAIN 4G |
| **Standalone Deploy** | Specialist has its own protected approval when not called through MAIN | Same | MAIN 4G remains its independent shared-secrets gate |

The wrapper is **not globally gated** on `effective_deploy=true`, because that would accidentally prevent Phase 4G from running in Validate mode. Conversely, when Deploy is requested, *skipped* Terraform/platform/observability jobs are **not accepted** as successful predecessors.

### 3.4 Status propagation and credential boundaries

The wrapper exposes `validate_platform_ready_result`, `validate_observability_ready_result` and `validate_shared_secrets_once_result` as the **exact internal result** values. These are deliberately distinct from the wrapper's overall result. Downstream Phase 5 checks them rather than assuming that a “completed wrapper” means every internal gate ran.

For AWS access, temporary GitHub OIDC credentials are scoped to individual steps. Platform and observability shell commands assume the intended EKS deployment role. No AWS access key/secret/session token is committed to repository files or the runner-local non-secret workflow state.


---

## 4. Shared GoldenGate Kubernetes platform

### 4.1 Canonical Helm configuration and roles

**File reference**

- **`helm/goldengate-platform/Chart.yaml`** — Shared platform Helm wrapper version `0.1.0`
- **`helm/goldengate-platform/values.yaml`** — Library defaults; intentionally inert until environment values opt in
- **`platform/dev/goldengate-platform/values.yaml`** — DEV platform options: namespace chart rendering disabled; Fluent Bit enabled
- **`helm/goldengate-platform/templates/runtime-serviceaccounts.yaml`** — Shared runtime ServiceAccount and optional migration-compatible identities
- **`helm/goldengate-platform/templates/runtime-namespace.yaml`** — Optional Namespace template **not rendered in DEV**
- **`helm/goldengate-platform/templates/fluent-bit-*.yaml`** — DaemonSet, ConfigMap, RBAC and dedicated logging ServiceAccount
- **`automation/phases/phase4/phase4_platform.py`** — Local validation, OCI artifact checks, Argo CD reconciliation, post-checks
- **`automation/phases/phase4/platform_state.py`** — Pure read-only pre-reconcile ownership classifier
- **`automation/phases/phase4/platform_acceptance.py`** — Read-only strict post-reconcile checker


### 4.2 Exactly one namespace metadata owner

The DEV overlay specifies:

```yaml
namespaces:
  runtime:
    create: false
```

This is deliberate. The Argo CD Application creates/manages the runtime namespace through `syncOptions: CreateNamespace=true` and `syncPolicy.managedNamespaceMetadata`. Rendering a second Helm Namespace object would compete over `app.kubernetes.io/managed-by` and cause drift (Argo CD vs Helm labels).

The platform's Helm render check therefore requires **zero Namespace objects**, and the strict acceptance ensures the live namespace carries the expected Argo CD-managed metadata. The manager's conceptual “namespace per platform role” is achieved through owner-specific resources, **not** by blindly creating the same Namespace from multiple charts.

### 4.3 One shared GoldenGate runtime identity

The platform chart creates **`gg-runtime-sa`** in `goldengate-dev` with `eks.amazonaws.com/role-arn` populated from the approved environment-derived runtime IAM role. All four current GoldenGate deployments use this identity; onboarding another database engine does not create a new IRSA role or per-flavour ServiceAccount by default.

The shared ServiceAccount uses:

```yaml
argocd.argoproj.io/sync-options: Prune=false,Delete=false
```

This prevents a future Argo CD Application prune/cascading removal from silently deleting the shared identity while pods still depend on it. The `transitionalRuntimeServiceAccounts` list is empty by default in the fresh DEV cluster; compatibility identities are only for explicitly approved migrations, not the new-runtime onboarding model.

### 4.4 Platform scope restrictions

The chart must not create a GoldenGate runtime StatefulSet/Deployment. It owns shared ServiceAccounts and the logging DaemonSet, while the actual engine runtime chart is separate. The runtime namespace belongs to Argo CD's managedNamespaceMetadata contract. Platform validators reject rendered forbidden workload kinds and unexpected IAM role assignments.


---

## 5. Fluent Bit centralized container logging

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-t-phase4-fluent-bit-logs.png — Phase 4 shared Fluent Bit namespace-scoped logging pipeline]**

*Figure 2 — Shared Fluent Bit DaemonSet uses two namespace-specific input paths, dedicated position databases and direct tagged CloudWatch outputs. No runtime sidecar and no persistent GoldenGate `/u02` file-log collection.*

### 5.1 Why a DaemonSet rather than a sidecar

The manager's illustrative runtime diagram shows `fluent-bit` running in each GoldenGate pod. The implemented design uses **one platform-managed `gg-fluent-bit` DaemonSet on eligible nodes**, with its own ServiceAccount `gg-fluent-bit` and restricted CloudWatch Logs IAM role. This avoids modifying the Oracle runtime image and repeating log shipping containers for every engine deployment.

Kubernetes container log files live under the node's `/var/log/containers` directory. Fluent Bit mounts host `/var/log` **read-only**, tails authorized namespace patterns and writes to the **already provisioned** CloudWatch log groups from Phase 2. It is not a generic cluster-wide unrestricted collector.

### 5.2 Precise source-to-destination routing

| Input | Source pattern (logical) | Fluent Bit tag | Destination |
| --- | --- | --- | --- |
| GoldenGate runtime containers | `/var/log/containers/*_goldengate-dev_*.log` | `runtime.*` | Runtime CloudWatch Logs group |
| Passive monitoring containers | `/var/log/containers/*_goldengate-monitoring_*.log` | `monitor.*` | Monitor CloudWatch Logs group |
| GoldenGate `/u02` file reports/errors | **Not tailed** | None | **No current output** |

Actual patterns use environment-derived namespace names, not permanently hardcoded example strings. Fluent Bit handles CRI/docker multiline parsing and Kubernetes pod/container metadata enrichment; routing depends on **the original input tag**, not whether metadata enrichment succeeds.

Two CloudWatch `cloudwatch_logs` outputs use `Match runtime.*` and `Match monitor.*`. `auto_create_group false` enforces the Phase 2 pre-created log-group contract; the logging IAM role is not intended to create arbitrary groups.

### 5.3 Why the design changed — resolved logging failure

The repository's Fluent Bit ConfigMap documents a real development finding: an older **single Tail input + Kubernetes metadata filter + grep + rewrite_tag** pipeline silently discarded all records. The filter matched `$kubernetes['namespace_name']` before metadata enrichment reliably populated that field.

The recorded diagnostic counters showed **1,032 tailed/enriched records, 1,032 dropped by grep, zero rewrite-tag events and zero CloudWatch output processing**. This is a configuration/pipeline design failure, **not proof that the GoldenGate application stopped logging**.

**Implemented corrective design:**
- Two independent file-name namespace-specific Tail inputs, rather than a metadata-dependent general input.
- Stable `runtime.*` and `monitor.*` tags with **direct output matching**.
- Independent Tail position databases to avoid cross-namespace offset confusion.
- Kubernetes metadata enrichment retained for context only; record routing does not rely on it.
- `Read_from_Head` deliberately omitted (default Off), so rollout handles new records rather than unexpectedly replaying historical container files.

This fix is in the committed configuration. **Final evidence required:** actual CloudWatch runtime and monitor log entries after this configuration was deployed. Do not claim that the earlier 1,032 lost records were recovered.

### 5.4 Log buffering and resource boundaries

**Setting reference**

- **Image** — `FLUENT_BIT_IMAGE` must be private ECR `aws-cloud-factory-fluent-bit@sha256:<64 lowercase hexadecimal>`
- **DaemonSet rolling update** — `maxUnavailable: 1`
- **`storage.path`** — `/var/fluent-bit/state/buffer`, node-local `emptyDir`
- **Position databases** — `flb_runtime.db`, `flb_monitor.db`
- **CloudWatch output queue** — `storage.total_limit_size: 128M` per output
- **State volume size** — `emptyDir.sizeLimit: 300Mi`
- **CPU request/limit** — `50m` / `200m`
- **Memory request/limit** — `64Mi` / `256Mi`
- **Flush interval** — 5 seconds
- **Health endpoint** — Port 2020, `/api/v1/health`
- **Kubernetes metadata RBAC** — `get`, `list`, `watch` on namespaces and pods only


The `/var/log` mount is read-only. Writable directories are restricted to `/tmp` and bounded collector state. Container privilege escalation is disabled, root filesystem read-only, all Linux capabilities dropped, and `RuntimeDefault` seccomp used. The chart currently sets `runAsNonRoot: false` because an approved non-root image UID was not yet validated; **do not describe Fluent Bit as fully non-root**.

**Operational limitation:** `emptyDir` buffering is bounded but not durable across node/pod replacement. Log retention in CloudWatch, queue loss under long outages, and required monitoring alarms must be verified against bank policy.

### 5.5 Application file-log limitation

GoldenGate application files such as `/u02/ggserr.log` and `/u02/dirrpt/*.rpt` are **not** read by the current node-level container log Tail patterns. The DaemonSet does not mount the GoldenGate EFS `/u02`. An approved file-log-forwarding design would need explicit authorization and independent tests (filesystem security, volume mount strategy, duplication, log volume, backup/retention).

### 5.6 Read-only validation

```bash
kubectl get daemonset gg-fluent-bit -n goldengate-dev
kubectl get configmap gg-fluent-bit-config -n goldengate-dev
kubectl get serviceaccount gg-fluent-bit -n goldengate-dev
kubectl get pods -n goldengate-dev -o wide
```

**Expected:** DaemonSet desired/available scheduling is appropriate for eligible nodes; current image digest matches the approved `FLUENT_BIT_IMAGE`; ConfigMap contains two authorized input patterns and separate outputs. CloudWatch delivery must be checked in the AWS log groups, not inferred from DaemonSet readiness.


---

## 6. CloudWatch OpenTelemetry Container Insights

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-u-phase4-otel-metrics.png — Phase 4 metrics-only CloudWatch OTel architecture]**

*Figure 3 — Independent OTel Container Insights deployment using a private upstream chart and digest-pinned images. It does not replace Fluent Bit or the GoldenGate-specific monitor.*

### 6.1 What this component does

The specialist workflow `.github/workflows/40-sub-observability.yaml` deploys the upstream **`amazon-cloudwatch-observability` Helm chart, version `6.2.0`**, pulled from the approved private ECR `helm/amazon-cloudwatch-observability` repository. The upstream chart source is not vendored in this application repo; the workflow downloads and renders the approved chart.

Its principal purpose is **EKS cluster/node/pod/container infrastructure telemetry**. It must not introduce another application/container log collector or automatic tracing stack that conflicts with the agreed monitoring boundaries.

### 6.2 Observability settings

The DEV overlay `platform/dev/goldengate-observability/values.yaml` explicitly defines:

| Capability | DEV setting | Rationale |
| --- | --- | --- |
| `otelContainerInsights.enabled` | `true` | Chosen OTel EKS/container metrics path |
| `otelContainerInsights.logs.enabled` | `false` | Avoid extra log pipeline |
| `containerLogs.enabled` | `false` | Fluent Bit remains sole application/container log collector |
| Classic `containerInsights.enabled` | `false` | Avoid duplicate classic metric pipeline |
| `applicationSignals.enabled` | `false` | No implicit APM/trace auto-instrumentation |
| Auto-monitor all services | `false` | No unapproved application injection |
| `dcgmExporter.enabled` | `false` | GPU exporter not required for this POC |
| `neuronMonitor.enabled` | `false` | Neuron accelerator monitoring out of scope |
| `kubeStateMetrics.enabled` | `true` | Kubernetes state metrics |
| `nodeExporter.enabled` | `true` | Host/node metrics |
| Agent DaemonSet | `cloudwatch-agent`, `hostNetwork: true` | Per-node metrics capture |
| Cluster scraper | `cloudwatch-agent-cluster-scraper` Deployment, `hostNetwork: false` | Cluster-level collection |

### 6.3 Private image pinning

The workflow resolves four approved private ECR image tags to actual digests and validates ECR repository **IMMUTABLE** tag settings before use:

**Component reference**

- **CloudWatch Agent Operator** — `aws-cloud-factory-cloudwatch-agent-operator:3.4.2`
- **CloudWatch Agent** — `aws-cloud-factory-cloudwatch-agent:1.300069.0b1529`
- **kube-state-metrics** — `aws-cloud-factory-kube-state-metrics:v2.18.0`
- **node-exporter** — `aws-cloud-factory-node-exporter:v1.11.1`


The generated values replace image tags with immutable `@sha256:` references for the rendered Kubernetes resources. This is stronger than relying on mutable tags in an approved registry and is independently verified in strict acceptance.

**Important distinction:** The chart version is `6.2.0`; each agent/image version is a separate value. Do not label these as the same software version.

### 6.4 Reconciliation and strict acceptance

The observability ownership preflight uses read-only Kubernetes inspection: `ABSENT` and `OWNED` are safe to reconcile; `BROKEN` or inspection failure blocks. The specialist workflow prepares local state, resolves private ECR images/chart, renders and validates values, reconciles the Argo CD Application, and performs bounded live checks. The independent Phase 4F acceptance then requires:
- Argo CD Application is **`Synced`** and **`Healthy`**.
- Correct managed namespace metadata and `cloudwatch-agent` IRSA role.
- Required Deployments: operator controller, cluster scraper, `kube-state-metrics`.
- Required DaemonSets: `cloudwatch-agent`, `node-exporter`.
- Agent CR modes and host-network choices exactly match DEV declarations.
- Workload image repositories/digests are private and allowed.
- Forbidden components (container log DaemonSet, target allocator, Application Signals, DCGM or Neuron CRs) are absent.

An `OWNED` installation is **always reconciled on Deploy** and never skipped because it looked healthy at preflight time.

### 6.5 Read-only verification

```bash
kubectl get applications.argoproj.io -n argocd
kubectl get deployments -n amazon-cloudwatch
kubectl get daemonsets -n amazon-cloudwatch
kubectl get serviceaccount cloudwatch-agent -n amazon-cloudwatch
kubectl get amazoncloudwatchagents.cloudwatch.aws.amazon.com -n amazon-cloudwatch
```

**Expected:** the approved observability Application has current desired-state health; required agents/controllers are ready and service-account role matches the Terraform-controlled CloudWatch IAM role. Actual telemetry acceptance additionally requires observed CloudWatch metrics/data points with the correct cluster/namespace context.


---

## 7. Shared secrets and identity validation

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-v-phase4-secrets-identity.png — Phase 4 IAM, runtime identity and shared-secrets validation]**

*Figure 4 — One protected shared runtime identity, separate logging role and a read-only cross-account verification of existing Secrets Manager objects.*

### 7.1 What Phase 4G checks

The `validate_shared_secrets_once` job invokes `automation/phases/phase4/phase4_shared_secrets.py validate --environment dev`. It discovers the **three exact** shared secret names from the canonical deployment-model command rather than maintaining its own duplicated list.

These are the shared secret identities created/protected through Phase 2:
1. Shared wildcard TLS/certificate secret.
2. GoldenGate source administrator secret.
3. GoldenGate target administrator secret.

### 7.2 AWS identity and API scope

The script assumes `RUNNER_ROLE_ARN` in the build/source account, then assumes `EKS_DEPLOY_ROLE_ARN` into the intended workload account using short-lived STS credentials. It verifies the assumed account matches the expected workload account derived from that role ARN.

It invokes **only**:
- `secretsmanager:DescribeSecret`
- `secretsmanager:ListSecretVersionIds`

It confirms each secret exists and has an `AWSCURRENT` version. **It never calls `GetSecretValue`**, does not print a secret payload, and does not write assumed AWS credentials into `GITHUB_ENV`, `GITHUB_OUTPUT` or a persistent state file.

### 7.3 What Phase 4G does not establish

An `AWSCURRENT` label is **not** proof that:
- The wildcard certificate/private key pair is valid or unexpired.
- The source/target admin credentials can authenticate to GoldenGate.
- A CSI mount succeeded on a specific runtime pod.
- The RDS database server certificate was verified.
- GoldenGate truststore fingerprints match the approved bank CA.
- Secret rotation and restoration work end-to-end.

Those require independent Phase 5/runtime/security acceptance. The bank's `ADCB_ROOTCA` and `ADCB_SUBCA01` trustpoint verification was later demonstrated on all four runtimes, but should not be misattributed to this Phase 4G metadata-only job.

---

## 8. Security and governance controls

### 8.1 Identity separation matrix

| Identity | Principal responsibility | Forbidden conflation |
| --- | --- | --- |
| `gg-runtime-sa` | GoldenGate runtime Secrets Manager/KMS access | Should not become general monitor/CloudWatch writer |
| `gg-fluent-bit` | Write to Terraform-created runtime/monitor CloudWatch log groups; read pod/namespace metadata | No `logs:CreateLogGroup`, no GoldenGate administration or runtime secrets |
| `cloudwatch-agent` | Publish platform/container metrics | Not responsible for GoldenGate process metrics or application logs |
| Argo CD deployment operator | Reconcile approved Kubernetes applications | Does not create/reposition database replication process state |
| `gg-monitor` (Phase 6) | Passive GoldenGate REST health, DynamoDB lease/state and gated business metrics | No automatic Extract/Replicat start, stop or repair |
| Runner/EKS deploy role | Scoped AWS read/apply operations and authorized review | Must not be conflated with each runtime's permanent pod permissions |

### 8.2 Kubernetes resource and image safety

- The platform chart validates that it is not rendering forbidden workload resources or multiple competing namespaces.
- Shared ServiceAccounts have explicit anti-prune annotations to avoid destructive GitOps pruning.
- Fluent Bit image must be a **private ECR immutable digest** matching the configured repository.
- CloudWatch agents resolve four private ECR tag references to digests, validate registry immutability and reject unrelated public images.
- Temporary AWS access tokens remain step-scoped and short-lived.
- Ownership classification uses read-only Kubernetes `get` calls; `BROKEN` or uncertain state fails closed.
- Post-deploy health is independently evaluated, not inferred from an Argo CD sync invocation alone.

### 8.3 Logging and compliance limitations

Phase 2 Terraform currently creates runtime/monitor log groups with 30-day default retention and no explicitly configured customer-managed `kms_key_id` for those groups. Check actual bank retention/CMK requirements separately; nothing in Phase 4 can retroactively guarantee log encryption at rest or compliant history duration.

Fluent Bit buffers use bounded node-ephemeral storage. High-volume or prolonged connectivity failures may exceed available queue capacity; durable ingestion guarantees, retention and recovery are not demonstrated by the Helm chart alone.

### 8.4 Existing governance finding

The MAIN workflow's `terraform_governance_override` default remains `true` in the reviewed mirror, although its normal-use description says false. Phase 4's protected approval/strict acceptance does **not** resolve that upstream governance finding. Document it consistently as open GOV-01; changes to workflows require separate authorized PRs.

---

## 9. Validation and expected results

### 9.1 Prerequisites to validate before checking Phase 4

| Requirement | Expected |
| --- | --- |
| MAIN Deploy authorization | Phase 1 and 2 successful, Phase 3 wrapper + exact Phase 3D acceptance successful |
| AWS identity | Correct workload account and region, authorized OIDC/STS roles |
| Argo CD OCI chart access | Four downstream chart repositories authenticated by Phase 3 |
| Runtime namespace | Argo CD-managed namespace metadata, not Helm-owned duplicate |
| CloudWatch log groups | Runtime/monitor log group names pre-created in Phase 2 |
| Fluent Bit image | Exact `FLUENT_BIT_IMAGE` private digest supplied as operational configuration |
| Metrics images/chart | Approved private ECR repositories contain required chart 6.2.0 and four images |
| Secrets | Protected Terraform-managed shared TLS and administrator identities exist |

### 9.2 Verification by layer

| Layer | Check | Expected | Evidence status |
| --- | --- | --- | --- |
| 4A | Platform ownership state | `ABSENT` or `OWNED` | Source behavior verified; corporate log to attach |
| 4B | Platform Argo CD reconciliation | Platform desired state applied | Successful MAIN run; individual sync evidence pending |
| 4C | Platform strict acceptance | `HEALTHY`, Fluent Bit matching exact config and image | Strict checker in source; screenshot/log pending |
| 4D | Observability ownership | `ABSENT` or `OWNED` | Source behavior verified; log pending |
| 4E | Observability Argo CD reconciliation | Private OTel chart installed with digest-pinned images | Successful MAIN run; individual image evidence pending |
| 4F | Observability strict acceptance | `HEALTHY`, no forbidden log/APM/GPU workloads | Checker in source; AWS metric evidence pending |
| 4G | Three shared secrets | Each has `AWSCURRENT`; values not read | Code-defined and successful workflow; full output pending |
| Fluent Bit actual output | Logs visible in both CloudWatch log groups | **Pending independent ingestion evidence** |
| Container Insights actual output | EKS/node/pod metrics visible for correct cluster | **Pending independent metrics evidence** |
| Business process metrics | Phase 6 `gg-monitor` gates + DynamoDB CONFIG | **Outside Phase 4 and not assumed enabled** |
| Alert delivery | Real alarm transition and SNS/on-call response | **Not yet demonstrated** |

### 9.3 Read-only operator commands

Run only through an approved workstation/VDR or runner with the correct EKS context and read-only permissions:

```bash
kubectl get namespace goldengate-dev --show-labels
kubectl get serviceaccount gg-runtime-sa -n goldengate-dev
kubectl get serviceaccount gg-fluent-bit -n goldengate-dev
kubectl get daemonset gg-fluent-bit -n goldengate-dev
kubectl get configmap gg-fluent-bit-config -n goldengate-dev

kubectl get deployments -n amazon-cloudwatch
kubectl get daemonsets -n amazon-cloudwatch
kubectl get serviceaccount cloudwatch-agent -n amazon-cloudwatch
kubectl get amazoncloudwatchagents.cloudwatch.aws.amazon.com -n amazon-cloudwatch
kubectl get applications.argoproj.io -n argocd
```

These commands do not change cluster resources. **Do not publish credentials, `kubectl describe secret` output, full IAM principals or private endpoint identifiers without bank authorization.**

### 9.4 Repository-level tests

Implementation modules have accompanying unit tests:
- `automation/phases/phase4/tests/test_phase4_platform.py`
- `test_platform_state.py` and `test_platform_acceptance.py`
- `test_phase4_observability.py`, `test_observability_state.py` and `test_observability_acceptance.py`
- `test_phase4_shared_secrets.py`

The presence of tests does not imply a fully passing current CI suite. Retain actual test logs, environment and code SHA in the evidence package.

### 9.5 Evidence capture register

**[P4-01]** Corporate run #92 Phase 4A–4G summary with exact internal statuses and authorized input.

**[P4-02]** Platform `ABSENT/OWNED` preflight and Argo CD platform Application `Synced/Healthy`.

**[P4-03]** Argo CD-managed `goldengate-dev` namespace labels and `gg-runtime-sa` role annotation (redacted).

**[P4-04]** Fluent Bit DaemonSet correct image digest, ready pods, `gg-fluent-bit-config` input/output rules and metadata-only Kubernetes RBAC.

**[P4-05]** CloudWatch runtime and monitor log events actually ingested **after** two-input routing fix, timestamps and log groups redacted as required.

**[P4-06]** Private OTel chart 6.2.0 pull, four resolved image digests, Argo CD Application and required agent/metrics object statuses.

**[P4-07]** Actual CloudWatch Container Insights metric data points for the cluster, with metric name, period and dimensions.

**[P4-08]** Three shared Secrets Manager identities with `AWSCURRENT` validation and no value retrieval.

**[P4-09]** Security review for log retention/KMS, image provenance, IAM/RBAC and non-root Fluent Bit limitation.

**[P4-10]** Negative-path verification for BROKEN ownership, wrong image digest, stale namespace owner and missing secret current version.

---

## 10. Troubleshooting and recovery

| Symptom | Likely cause | Safe investigation / response |
| --- | --- | --- |
| Platform preflight `BROKEN` | Foreign ownership or ambiguous resource labels | Inspect live ownership; do not adopt/patch/delete objects blindly |
| `goldengate-dev` namespace drift | Helm Namespace rendered and competing with Argo CD metadata | Ensure `namespaces.runtime.create=false`; reconcile approved platform source |
| Runtime cannot access Secrets Manager | Wrong `gg-runtime-sa` role binding, IRSA/OIDC or KMS/secret policy | Check namespace/service account annotation and Terraform role; no shared static AWS keys |
| Fluent Bit DaemonSet not Ready | Invalid image digest, permissions, unavailable nodes, volume/security context | Inspect controlled pod status/events; preserve log buffers where possible |
| Fluent Bit logs absent in CloudWatch | Input path mismatch, AWS IAM, endpoint reachability, output config or queue | Compare runtime/monitor namespace patterns and output group; verify CloudWatch event arrival |
| Fluent Bit reports records dropped | Metadata-dependent grep filtering or long lines/buffer pressure | Confirm current **two namespace Tail inputs** and direct tag-matched output; do not restore old filter pipeline |
| CloudWatch log group missing | Phase 2 Terraform destination not provisioned | Repair Phase 2 ownership; Fluent Bit deliberately cannot create groups |
| `/u02` report/error files missing from CloudWatch | Current DaemonSet never tails EFS application files | This is a **known design limitation**; plan separate authorized file-log ingestion |
| OTel chart import/pull fails | Private ECR repository, tag immutability, digest or OCI credentials | Validate ECR roles/digests/chart, private network and Argo CD Secret |
| Duplicate container logs or traces | Upstream OTel defaults accidentally enabled | Confirm `containerLogs=false`, classic Insights=false, Application Signals=false |
| Observability strict acceptance `BROKEN` | Missing/unready agents, wrong namespace labels, IRSA, chart version or forbidden CRs | Use checker diagnostics; do not mark Healthy from chart publish alone |
| Phase 4G missing `AWSCURRENT` | Secret absent, not current or wrong account | Review Phase 2 protected secret state/version lifecycle; **no `GetSecretValue`** required |
| Deploy Phase 4G skipped | Terraform/4C/4F did not succeed | Inspect exact job status and prerequisite gates; do not bypass with Validate-mode assumptions |
| Monitor/dashboard reports no business metrics | Phase 6 global/per-runtime publisher gates disabled | Do not treat absent process metric as zero/healthy; review Phase 6 separately |

### 10.1 Stateful and change-management safeguards

A platform logging or observability incident **does not authorize** deleting GoldenGate pods/EFS, dropping PostgreSQL logical slots, repositioning trails/checkpoints, changing administrator credentials, or bypassing GitHub approvals. Diagnostics must remain targeted to the relevant control plane. Changes to shared logging/agent image are reconciled through the normal Phase 4 workflows and checked for unrelated runtime impact.

### 10.2 What “rollback” means here

The platform and observability Helm/Argo desired state can be restored through an approved prior chart/values/image reference and a controlled reconciliation. That **does not** constitute database replication or storage rollback. Log backlog availability is limited by the collector buffer; previously dropped data may not be recoverable. Retained Kubernetes namespace and ServiceAccount ownership must be respected during rollback and cleanup.

---

## 11. Manager requirements and evidence matrix

| Manager requirement | Our Phase 4 approach | Current status |
| --- | --- | --- |
| Standard namespace and access design | Argo CD owns runtime namespace metadata; one shared `gg-runtime-sa` | **Implemented; detailed live metadata evidence pending** |
| IAM/RBAC/IRSA | Separate runtime, logging and CloudWatch agent roles; constrained pod metadata read | **Implemented; formal security audit pending** |
| Secrets Manager and approved secret handling | Exact three shared Secrets Manager names; read-only AWSCURRENT metadata validation | **Implemented; full secret rotation/CSI runtime evidence later** |
| TLS and administrative access | Phase 4 checks prerequisite secret existence, not certificate content | **Actual truststore registration belongs Phase 5** |
| Centralized container logs | Platform-level Fluent Bit DaemonSet with namespace-restricted inputs | **Implemented; CloudWatch delivery acceptance pending** |
| EKS/container metrics | CloudWatch Observability OTel Container Insights | **Implemented; observed metric evidence pending** |
| GoldenGate process health/lag | Separate passive monitor design | **Phase 6; not the CloudWatch Agent responsibility** |
| Alerts/notifications | Terraform routing seed exists but disabled, custom publisher gated | **Not end-to-end demonstrated** |
| Security and controlled rollout | Ownership check → reconcile → strict acceptance; explicit approval inherited | **Source implemented; approval evidence pending** |
| Recovery and operational support | Fail-closed checks, runbooks and diagnostic separation | **Formal logging/recovery/HA tests pending** |
| Image supply/governance | Private image digest checks and role-limited OCI access | **Implemented; image scanning and licensing evidence pending** |
| Existing reference pod diagram | Conceptual sidecars and alerter **not copied into runtime** | **Intent preserved; actual design documented accurately** |

---

## 12. Known limitations and production readiness

| Risk ID | Finding | Action / acceptance owner |
| --- | --- | --- |
| **LOG-01** | Container stdout/stderr only; `/u02` GoldenGate report/error file logs not collected | Design approved application file-log forwarding, avoid duplicate/confidential log leakage |
| **LOG-02** | Historic grep/rewrite-tag pipeline previously dropped records | Preserve incident/fix evidence, verify new CloudWatch ingestion and alert on output failures |
| **LOG-03** | Bounded collector queues use ephemeral `emptyDir` | Evaluate log loss under node restart/prolonged CloudWatch outage |
| **SEC-01** | `runAsNonRoot=false` for Fluent Bit until image UID verified | Vendor image hardening review, non-root feasibility test |
| **SEC-02** | Log groups currently 30-day retention, no explicit customer-managed KMS key | Bank compliance/security decision, retention/CMK remediation where needed |
| **OBS-01** | OTel Container Insights is separate from GoldenGate CDC process metrics | Verify actual cluster metrics independently and publish owners |
| **OBS-02** | GoldenGate metrics/alarms/notification delivery still gated or incomplete | Complete Phase 6 and approved alerting tests |
| **SEC-03** | Phase 4G checks metadata, not secret payload/certificate validity | Verify CSI mount and certificate/truststore in Phase 5 |
| **HA-01** | No demonstrated GoldenGate/telemetry multi-node recovery or RPO/RTO | Controlled resilience tests and metrics pipeline monitoring |
| **GOV-01** | MAIN Terraform override default remains a review finding | Correct upstream with approved PR, preserve audit evidence |
| **TEST-01** | Platform and Observability negative-path test logs not attached | Capture tests for foreign ownership, IRSA/image mismatch and missing resources |
| **DOC-01** | Corporate actual deployed commit and accepted screenshot evidence not attached | Record approved SHA, workflow, timestamps, reviewers and screenshots |

**Production readiness boundary:** A successful DEV deployment and functioning POC CDC do **not** prove enterprise log retention, notification delivery, resilient collector recovery, security compliance, full observability of Oracle GoldenGate file logs, or a production operating SLA.

---

## 13. Source files, diagrams and change log

### 13.1 Embedded architecture diagrams

**Figure details**

- **1** — **`diagram-s-phase4-seven-job-dag.svg`** (Confluence link target: `assets/diagrams/diagram-s-phase4-seven-job-dag.svg`; link after page creation); Seven jobs and mode-aware shared-secrets join
- **2** — **`diagram-t-phase4-fluent-bit-logs.svg`** (Confluence link target: `assets/diagrams/diagram-t-phase4-fluent-bit-logs.svg`; link after page creation); Namespace-restricted container log flow and CloudWatch destinations
- **3** — **`diagram-u-phase4-otel-metrics.svg`** (Confluence link target: `assets/diagrams/diagram-u-phase4-otel-metrics.svg`; link after page creation); OTel Container Insights metrics-only installation
- **4** — **`diagram-v-phase4-secrets-identity.svg`** (Confluence link target: `assets/diagrams/diagram-v-phase4-secrets-identity.svg`; link after page creation); Shared runtime and logging identities, read-only secret metadata gate


These four SVG files are committed inside `docs/assets/diagrams/` and embedded inline. They use the consistent white/navy/teal documentation theme. Before final Confluence publication, export to approved image formats and secure architecture/network approval.

### 13.2 Implementation reference index

**Source reference**

- **`.github/workflows/40-phase-platform-observability-shared-secrets.yaml`** — Phase 4A–4G MAIN-facing wrapper, cross-branch gates and exact result outputs
- **`.github/workflows/30-sub-platform.yaml`** — Specialist platform validation, OCI chart publication, Argo CD reconciliation and post-check
- **`.github/workflows/40-sub-observability.yaml`** — Specialist private OTel chart/image verification and Argo CD reconciliation
- **`automation/phases/phase4/phase4_platform.py`** — Platform implementation orchestration
- **`automation/phases/phase4/platform_state.py`, `platform_acceptance.py`** — Platform ownership vs strict acceptance
- **`automation/phases/phase4/phase4_observability.py`** — OTel observability orchestration and private artifact validation
- **`automation/phases/phase4/observability_state.py`, `observability_acceptance.py`** — Observability ownership vs strict acceptance
- **`automation/phases/phase4/phase4_shared_secrets.py`** — Read-only Secrets Manager AWSCURRENT verification
- **`helm/goldengate-platform/Chart.yaml`, `values.yaml`** — Shared platform chart and defaults
- **`helm/goldengate-platform/templates/fluent-bit-*.yaml`** — Fluent Bit ConfigMap, DaemonSet, RBAC, ServiceAccount
- **`helm/goldengate-platform/templates/runtime-serviceaccounts.yaml`** — Shared `gg-runtime-sa`, anti-prune and migration-compatible identities
- **`platform/dev/goldengate-platform/values.yaml`** — DEV platform values and namespace ownership
- **`platform/dev/goldengate-observability/values.yaml`** — Metrics-only OTel and four private images
- **`envs/dev/cloudwatch_logs.tf`, `cloudwatch_observability.tf`** — CloudWatch pre-created log destinations
- **`envs/dev/environment.yaml`** — Authoritative environment/namespace/IAM/ECR log group names
- **`automation/phases/phase4/tests/`** — Unit test modules for Phase 4 components


### 13.3 Adjacent Confluence chapters

- **00 — Architecture & Implementation Overview** (Confluence link target: `00-overview.md`; link after page creation)
- **01 — Detailed Solution Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **02 — Phase 1 Deployment Model & Validation** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation)
- **03 — Phase 2 AWS Infrastructure & Prerequisites** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation)
- **04 — Phase 3 Argo CD & GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation)
- **06 — Phase 5 GoldenGate Runtime Deployment** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) 
- **07 — Phase 6 Monitoring & Final Acceptance** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation) 
- **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) 
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 


### 13.4 Change history

| Version | Date | Changes | Review |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Microsoft Learn–style Phase 4 architecture and operations guide; seven-job DAG; Fluent Bit corrected logging path; OTel metric-only model; shared IAM/secrets; four embedded diagrams; validation, troubleshooting and risks | Engineering draft; formal review pending |

**Required reviewers:** cloud/EKS infrastructure, GitOps/DevSecOps, information security/PKI, GoldenGate DBA, central observability/CloudWatch operations, architecture owner and POC sponsor.

---

*Implementation claims reflect reviewed source and the known 05-Nov-2026 DEV baseline. Update this page when the corporate workflow revision, image references, Fluent Bit output behavior, metrics configuration, secret validation or production acceptance status changes.*


