# 07 — Phase 6: GoldenGate Monitoring & Final Acceptance

> **Oracle GoldenGate on AWS EKS — Microsoft Learn–style implementation and operations reference**  
> Deploy the shared passive monitor, understand its state and process-discovery contracts, safely control optional CloudWatch publishing, and verify the six-job end-to-end deployment acceptance chain.

**Document details**

- **Document ID** — GG-EKS-POC-PH6-001
- **Version / baseline** — **1.0 — 06 November 2026**
- **Status** — **Engineering draft — corporate log/evidence review and cloud/DBA/security acceptance pending**
- **Environment** — DEV POC, AWS `eu-west-1`, EKS `gg-poc-dev`
- **Runtime namespaces** — `goldengate-dev`, `goldengate-monitoring`, `argocd`
- **Code reviewed** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; use the approved workflow run to identify the exact deployed revision
- **Reference baseline** — Manager's GoldenGate EKS POC document and proposed architecture diagrams, compared with the actual monitor/workflow/Helm/DynamoDB source
- **Known integration proof** — Corporate MAIN workflow **#92** on 05-Nov-2026 completed its six top-level phases; precise Phase 6A–6F logs and live monitoring screenshots to attach
- **Related pages** — **00 — Overview** (Confluence link target: `00-overview.md`; link after page creation) · **01 — Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation) · **02 — Phase 1** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) · **03 — Phase 2** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation) · **04 — Phase 3** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation) · **05 — Phase 4** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation) · **06 — Phase 5** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation)


**Read first:** A successful **Phase 6 deployment acceptance** means that the configured platform and shared monitor can observe all enabled runtime deployments, that those deployments are current and healthy, and that any *discovered* GoldenGate processes pass generic safety checks. **It does not require the DBA to have configured an Extract or Replicat yet** and is **not** a substitute for synthetic INSERT/UPDATE/DELETE proof. The manager's proposed active alerter, automatic process recovery, and Kafka/DAA path are not assumed implemented just because a monitor dashboard exists.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication and real screenshot requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Original evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Explanatory SVG diagrams are not substitutes for live evidence.

## Quick navigation

**Overview** (Confluence link target: `#1-why-phase-6-exists`; link after page creation) · **Concepts** (Confluence link target: `#2-terminology-and-operating-model`; link after page creation) · **Workflow** (Confluence link target: `#3-six-job-monitor-and-final-acceptance-workflow`; link after page creation) · **Architecture** (Confluence link target: `#4-shared-monitor-runtime-and-architecture`; link after page creation) · **DynamoDB** (Confluence link target: `#5-dynamodb-state-lease-and-fencing`; link after page creation) · **GoldenGate APIs** (Confluence link target: `#6-goldengate-rest-discovery-critical-services-and-pms`; link after page creation) · **Dashboard** (Confluence link target: `#7-operator-portal-health-status-and-process-views`; link after page creation) · **CloudWatch** (Confluence link target: `#8-cloudwatch-metric-contract-and-two-switch-publication`; link after page creation) · **Acceptance** (Confluence link target: `#9-phase-6d6e-health-and-process-acceptance`; link after page creation) · **Final gate** (Confluence link target: `#10-phase-6f-mode-aware-final-validation`; link after page creation) · **Procedures** (Confluence link target: `#11-read-only-operational-verification`; link after page creation) · **Troubleshooting** (Confluence link target: `#12-troubleshooting-and-safe-recovery`; link after page creation) · **Evidence** (Confluence link target: `#13-poc-evidence-and-acceptance-register`; link after page creation) · **Requirements** (Confluence link target: `#14-manager-requirements-crosswalk`; link after page creation) · **Risks** (Confluence link target: `#15-limitations-production-readiness-and-follow-up`; link after page creation) · **References** (Confluence link target: `#16-source-index-diagram-register-and-revision-history`; link after page creation)

---

## 1. Why Phase 6 exists

### 1.1 The platform-health gap

A healthy Kubernetes StatefulSet and `Synced/Healthy` Argo CD Application do not prove that a GoldenGate Service Manager is reachable through its correct registered deployment, that Admin/Distribution/Receiver service routes work, or that an existing Extract/Replicat is not stale or ABENDED.

Phase 6 adds a shared, **passive** monitoring service that discovers GoldenGate process data from verified REST endpoints, stores bounded state in DynamoDB under a leased leader, presents an operator portal, and feeds deployment acceptance. It is deployed *after* the platform/runtime prerequisites and is part of the final automated workflow contract.

### 1.2 What is implemented versus what remains separate

| Capability | Phase 6 status | Boundary |
| --- | --- | --- |
| Shared monitor Deployment, private image and Helm/Argo CD deployment | **Implemented** | One monitoring service, not a sidecar in each runtime |
| Registry-driven discovery of all active runtimes | **Implemented** | Derived from actual runtime descriptors, not a manually maintained list |
| DynamoDB CONFIG / LEASE / deployment and process STATE | **Implemented** | No DynamoDB Scan and no CONFIG mutation in collector |
| Critical-service probes and registered-name route verification | **Implemented** | Read-only REST checks |
| Extract/Replicat/source discovery and bounded PMS enrichment | **Implemented in reviewed source** | Does not automatically create/start/stop processes |
| Web operator portal and status/process APIs | **Implemented** | Operational data view; no process-control actions |
| Independent monitor readiness and end-to-end deployment acceptance | **Implemented** | Validates deployment health and configured-process safety |
| CloudWatch custom metric definitions and controlled publisher | **Implemented; publication gated** | Do not infer live datapoints without CloudWatch evidence |
| CloudWatch dashboard/log groups | **Terraform-defined earlier** | Actual log/metric delivery must be checked separately |
| Email/SNS/on-call notification pipeline | **Not demonstrated** | Manager's `gg-alerter` is not automatically deployed |
| Runtime restart/failover/replication repair | **Not implemented by passive monitor** | DBA and separately approved operations own recovery |
| CDC transaction parity proof | **Separate validated test** | PostgreSQL→SQL Server synthetic DML accepted; Oracle→PostgreSQL remains pending |

---

## 2. Terminology and operating model

**Term reference**

- **Canonical** — One authoritative source of a setting or runtime identity; Active runtime list generated from `envs/dev/pipelines/` descriptor files
- **Passive monitor** — Observes/report health without changing the observed workload; Collector reads GoldenGate REST and writes monitor state, never controls replication
- **Leader / lease** — Temporary exclusive right for a monitor worker to update a deployment's state; DynamoDB `LEASE` item per deployment
- **Fencing** — Guard preventing a previously valid leader from writing after losing ownership; Conditional DynamoDB state writes tied to current lease
- **DynamoDB partition key** — First component of a stored item's identity; `pipeline` attribute uses the **runtime deployment ID**
- **Sort key / record type** — Second component identifying CONFIG, LEASE or a state record; `recordType=CONFIG`, `LEASE`, `STATE#_deployment`, or `STATE#<process>`
- **Stale** — Monitoring data too old to trust as a current observation; `staleAfterSeconds: 120` in DEV
- **PMS** — GoldenGate Performance Metrics Service data; Bounded `/services/v2/mpoints/processes` inventory and details
- **Critical service** — GoldenGate service whose reachability matters to runtime health; `adminsrvr`, `distsrvr`, `recvsrvr`
- **Liveness `/healthz`** — Verifies HTTP process is alive; Does **not** query DynamoDB
- **Readiness `/readyz`** — Verifies collector readiness and bounded DynamoDB `DescribeTable`; Required for pod readiness and Phase 6D
- **Discovery `EMPTY`** — No actual Extract/Replicat has yet been configured; Accepted in automated deployment-health gate
- **Discovery `OK`** — Valid process inventory retrieved; Each reported row checked for stale/ABENDED/malformed state
- **CloudWatch kill switch** — Hard global publication control; `CLOUDWATCH_PUBLISH_ENABLED` must be literal true
- **Per-runtime metrics gate** — Additional permission to publish a selected runtime's metrics; DynamoDB `CONFIG.metricsEnabled` must also be literal true
- **Strict final acceptance** — Evaluates required and legitimately skipped jobs against the actual resolved workflow mode; Phase 6F `phase6_final.py`


**Important naming:** In the DynamoDB table the partition-key attribute is called `pipeline`, but the monitor writes **one partition per runtime deployment ID**. The UI groups multiple deployments into two logical POC pipelines; these are different identity levels.

---

## 3. Six-job monitor and final acceptance workflow

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-aa-phase6-six-job-acceptance.png — Phase 6 six-job deployment and validation workflow]**

*Figure 1 — Phase 6A–6F. Deploy and Validate follow different branches, while final validation is always invoked to evaluate their required outcomes.*

### 3.1 Workflow ownership

The MAIN orchestrator invokes `.github/workflows/60-phase-monitor-final-acceptance.yaml` through `workflow_call`; it is not a standalone public push-triggered workflow. The separate `.github/workflows/50-sub-monitor.yaml` is the specialist monitor build/Helm reconciliation workflow, and can also be invoked directly with its own mode and authorization controls.

| Job | Name | Condition / responsibility |
| --- | --- | --- |
| **6A** | Monitor Ownership Preflight | Deploy + active runtimes; read-only `ABSENT/OWNED/BROKEN` classifier |
| **6B** | Synchronize GoldenGate Monitor | Deploy + active runtimes, 6A `ABSENT` or `OWNED`, no prohibited prerequisite failure; reconcile specialist monitor |
| **6C** | Validate GoldenGate Monitor Locally | Validate (non-deploy) + active runtimes; Python tests, canonical registry generation and Helm lint/render, no AWS/EKS |
| **6D** | Validate GoldenGate Monitor Healthy | Deploy + 6B success; strict two-pass structural and `/healthz`+`/readyz` test on one verified Ready pod |
| **6E** | End-to-End Runtime Acceptance | Deploy + 6D success + required Argo CD/platform/observability/all-runtime gates; bounded `/api/processes` polling |
| **6F** | Final Validation | **Always runs** and requires exactly the job results appropriate to Deploy/Validate, active/empty inventory and selected changes/removals |

### 3.2 Why skipped jobs need explicit treatment

GitHub Actions may skip optional jobs (for instance runtime removal when `has_deletions=false`). Earlier orchestration had a problem where that legitimate skip propagated to the monitor jobs through GitHub's implicit `success()` condition. The current monitor preflight, strict acceptance and end-to-end jobs use `always()` together with **explicit required-success guards**. This only prevents accidental skip propagation; it **does not** accept a truly failed prerequisite.

Phase 6F always runs and rejects a skipped **required** stage. It allows a non-failed skip for a stage that the resolved workflow mode legitimately does not require.

### 3.3 Change-aware behavior

- **Deploy + active runtimes:** 6A/6B/6D/6E must succeed; runtime acceptance and other required infrastructure gates must also have passed.
- **Validate + active runtimes:** 6C must succeed; real cloud mutation, monitor reconcile and live E2E checks are legitimately skipped.
- **Deploy with no active runtimes:** the runtime/monitor/E2E jobs may legitimately skip; actual failures/cancellations still block the final gate.
- **No selected changes:** selected-runtime rollout may skip but fleet runtime health and monitor acceptance remain required for Deploy with active runtimes.
- **Deletion matrix present:** controlled deletion result is required according to the Phase 5 lifecycle.
- **No deletion candidate:** a cleanly skipped Phase 5C is not a deployment failure.

### 3.4 Deployment of the monitor artifact

The specialist workflow installs dependencies and tests monitor code, derives the generated canonical registry, validates its Helm chart, checks the approved private base image and ECR, and publishes/reconciles the monitor chart through Argo CD. The monitor image is rebuilt only when relevant Docker build inputs or approved base-image digest change; **every** workflow still runs unit and Helm validation.

The base image must be an approved, exact **private ECR digest reference**, supplied through `vars.MONITOR_BASE_IMAGE`. There is **no public Docker Hub fallback**. Monitor Helm artifact versions are unique per workflow run/attempt; the chart target revision is reconciled every actual Deploy to carry changes in the runtime registry.

The whole-stack MAIN workflow previously demonstrated six-phase success, but record the exact specialist chart/image digest and corporate SHA before labeling an artifact release fully approved.

---

## 4. Shared monitor runtime and architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-ab-phase6-monitor-collector.png — Passive monitor and DynamoDB data-flow architecture]**

*Figure 2 — One service hosts passive collection and a read-only operator portal; writes are lease-fenced and monitoring state resides in DynamoDB.*

### 4.1 Workload layout and identity

**Component reference**

- **Helm chart** — `helm/goldengate-monitor`, chart source version `0.1.0`, appVersion `1.0.0`
- **Namespace** — `goldengate-monitoring`
- **Deployment / container** — `gg-monitor` / `gg-monitor`
- **Replica count** — `1` by default; RollingUpdate `maxUnavailable:0`, `maxSurge:1`
- **ServiceAccount** — `gg-monitor` with dedicated monitor IAM/IRSA
- **Kubernetes Service** — ClusterIP, HTTP **8080**
- **Ingress** — Shared internal ALB group, external HTTPS **443** to monitor backend HTTP **8080**
- **Registry mount** — Read-only `goldengate-monitor-canonical-config` ConfigMap at `/etc/gg-canonical`
- **Secret mount** — Read-only Secrets Store CSI mount at `/mnt/secrets-store`
- **Monitoring stale threshold** — **120 seconds**
- **UI refresh interval** — **30 seconds**
- **Pod security** — UID/GID **10001**, non-root, no privilege escalation, read-only root filesystem, no Linux capabilities, RuntimeDefault seccomp
- **NetworkPolicy** — Ingress-only template exists, **disabled by default** until actual cluster egress/network dependencies are approved
- **Resource requests/limits** — CPU 25m/200m; memory 64Mi/256Mi
- **Service liveness** — `GET /healthz`
- **Service readiness** — `GET /readyz`


The RollingUpdate strategy can temporarily create an extra pod during rollout, but the **DynamoDB lease model** prevents two collectors from acting as concurrent writers for the same deployment.

### 4.2 Source code boundaries

**File reference**

- **`monitoring/monitor/monitor.py`** — HTTP server, portal/API assembly, status normalization and collector-thread startup
- **`monitoring/monitor/collector.py`** — Leader lease/fencing, authenticated GoldenGate REST polling, process/PMS collection, DynamoDB state writing and gated metric publication
- **`monitoring/monitor/config.py`** — Strict loading of the generated runtime registry, destination URL derivation and logical pipeline grouping
- **`monitoring/monitor/health_rules.py`** — CONFIG defaults, lag/ABEND/stall rules, critical-service allowlist
- **`monitoring/monitor/ui.py`** — HTML portal presentation and safe, escaped output
- **`helm/goldengate-monitor/templates/`** — Namespace, Deployment, ServiceAccount, CSI, ConfigMap, ingress, NetworkPolicy
- **`envs/dev/goldengate-monitor/values.yaml`** — Actual DEV monitor overlay and shared ALB settings


### 4.3 Why the monitor is passive

The collector uses authenticated HTTPS GoldenGate REST **GET** operations and DynamoDB operations for **monitoring state only**. It does **not** call the Kubernetes API, issue GoldenGate process-start/restart commands, fence an Extract/Replicat, alter checkpoint positions, mutate the Terraform-owned CONFIG item, or change GoldenGate credential aliases. The portal is read-only: it does not include buttons to manipulate replication processes.

A CONFIG field such as `autoStartEnabled`, `failoverEnabled`, `autoRestartMaxRetries` or `trailRetentionHours` is **not proof** that this POC implements the corresponding automation. Those fields are policy metadata in the POC monitoring state.

---

## 5. DynamoDB state, lease and fencing

### 5.1 Source table and item schema

The monitor uses the Phase 2 Terraform-provisioned **`gg-eks-pipeline`** DynamoDB table. Its partition key is `pipeline` (String), its sort key is `recordType` (String), PAY_PER_REQUEST is configured, and TTL is enabled for applicable records.

| `recordType` | Who creates/updates it | Reader | Purpose |
| --- | --- | --- | --- |
| `CONFIG` | Terraform initial seed; approved operator workflow for later metrics gate changes | Collector and portal | Defaults/overrides, enablement and process-health rules |
| `LEASE` | Collector conditional update under IRSA | Collector and portal | Per-runtime leader holder and expiry |
| `STATE#_deployment` | Current lease holder, fenced update | Portal and E2E acceptance | Runtime UP/DOWN, freshness, registration, services, discovery/PMS |
| `STATE#<process>` | Current lease holder, fenced update | Portal and E2E acceptance | Individual discovered Extract/Replicat/source process state |

**No `Scan`** is used by the collector or portal. The portal uses keyed `GetItem` and `Query`; DynamoDB `CONFIG` is never overwritten by ordinary monitor polling.

### 5.2 What leader election protects

Each logical runtime gets a `LEASE` record identifying the active monitor writer. The monitor acquires/renews the lease with DynamoDB conditional operations. State updates are **fenced** so a previous leader cannot continue writing an apparently fresh state after its lease is lost.

The `LEASE` expiry, DynamoDB TTL grace and status `recordedAt` have different purposes. TTL deletion is not a synchronous process lease release, and a record's presence in DynamoDB alone is **not** proof of freshness.

### 5.3 Runtime state and freshness

The UI/API reads canonical `STATE#_deployment` only. If no such item exists, the deployment reports **`MISSING`** even if older legacy state or other process rows exist. In DEV, state older than **120 seconds** is stale and must not be shown as current. A deployment can be `UP` but stale, or have a live monitor lease while GoldenGate itself is down; these signals are deliberately separate.

The collector overwrites current tick state rather than carrying forward a previous successful PMS snapshot and making it look fresh. Failed/suboptimal PMS reads are reported as status codes, not silently converted to a healthy metric.

### 5.4 Initial policy defaults and ongoing ownership

`envs/dev/dynamodb.tf` initializes per-runtime CONFIG with `metricsEnabled=false`, `alertsEnabled=false`, `autoStartEnabled=false`, `failoverEnabled=false` and a baseline lag policy; Terraform uses `ignore_changes=[item]` after the initial seed to preserve approved operator tuning.

A monitor-run configuration edit must use the explicit governance workflow rather than changing Terraform state, manually updating DynamoDB without review, or pretending a dashboard control commits those settings.


---

## 6. GoldenGate REST discovery, critical services and PMS

### 6.1 Authenticated service reachability

Collector calls are made to each runtime's approved HTTPS management endpoint, default Admin port **8443**, with TLS validation and the runtime-specific administrator credentials mounted by Secrets Store CSI. Runtime hosts/SNI are derived from the canonical registry rather than copy-pasted into monitoring source files.

For the Service Manager registration check, the monitor GETs `/services/v2/deployments`, finds the **one** registered application deployment (excluding `ServiceManager` itself), then probes the required deployment-scoped routes. Registration is:
- **`OK`** only when one deployment exists and every required route answered HTTP 200.
- **`UNROUTED`** when a registered deployment exists but at least one route failed.
- **`MISSING` / `AMBIGUOUS`** when zero/multiple application deployments are discovered.
- **`UNAVAILABLE`** when the response is inaccessible/malformed.

Only `OK` passes Phase 6E acceptance. This is consistent with Phase 5's persisted registered-name resolver.

### 6.2 Exact process REST calls

The production collector uses the confirmed Admin REST collection endpoints:
- `GET /services/v2/extracts`
- `GET /services/v2/replicats`
- `GET /services/v2/sources`

It follows up named Extract/Replicat entries with bounded detail requests. Discovery yields normalized rows containing process name/type, status, lag, ABEND indicators and limited metrics/error code fields.

Unknown or malformed process identities are not invented as `STATE#unknown`; duplicate identities are bounded/deduplicated. Unsupported status normalizes to `UNKNOWN`, and an empty valid process inventory is an acceptable state **before DBA process setup**.

**Current gap:** The generic collector uses `/services/v2/targets` as a critical Receiver-service reachability probe, but **does not separately inventory Receiver Path names/status as process records**. This distinction matters when operators want to view the exact Receiver Path in the portal.

### 6.3 Critical service contract

The manager-compatible default service set is:
- `adminsrvr`
- `distsrvr`
- `recvsrvr`

Each runtime is probed for those services regardless of source/target role unless an approved `CONFIG.criticalServices` allowlisted subset is configured. Invalid or unrecognized overrides revert safely to the three-service default rather than allowing an arbitrary metric dimension.

A successful service probe **does not** prove a particular Extract, Replicat, Distribution Path or Receiver Path is configured and active.

### 6.4 PMS collection and safe bounds

The reviewed `collector.py` includes bounded production PMS collection over the authenticated Admin REST connection:
1. `GET /services/v2/mpoints/processes` exactly once.
2. Follow up to **20** unique validated `processName` entries.
3. Fetch only bounded `processPerformance` and `serviceHealth` detail endpoints for each followed process.
4. Enforce an overall **30-second** monotonic-clock collection budget, not one independent full timeout per process.
5. Write a bounded `pms` object under the **existing** `STATE#_deployment` record; it does not create another table or `STATE#` record type.

The code classifies `OK`, `PARTIAL`, `UNAVAILABLE`, `AUTH_FAILED`, `TLS_FAILED`, `ENDPOINT_UNAVAILABLE` and `INVALID_RESPONSE` appropriately. A PMS-only failure does not automatically mark the separate Admin REST runtime health `DOWN`.

**Source clarification:** One later section of `monitoring/monitor/README.md` still says production PMS polling is unimplemented. The reviewed current `collector.py` and the README's earlier **“Production PMS collection”** section document the implemented bounded collector. Treat that later sentence as stale documentation to correct under an approved repository PR; attach actual live PMS payload/evidence before asserting successful production data collection.

### 6.5 Endpoints that should not be substituted

The live-contracted monitoring implementation **does not poll** `/heartbeat` (reported 404 during investigation), `/services/v2/metrics` (also 404), unauthenticated direct port **9015**, speculative `/threadPerformance` or `/process` detail calls, or `/services/v2/monitoring/statusChanges` in the production PMS path. These can exist as operator-invoked diagnostic probes but are not part of the normal collector algorithm.

---

## 7. Operator portal, health status and process views

### 7.1 HTTP entry points

**Endpoint details**

- **`GET /`** — Read-only HTML dashboard grouped by logical pipeline; Canonical DynamoDB status/process records
- **`GET /api/status`** — JSON status grouped by logical pipeline; `GetItem`/`Query` only
- **`GET /api/processes`** — JSON deployments with process details; Canonical `STATE#` only; Phase 6E input
- **`GET /healthz`** — Process liveness; Does **not** contact DynamoDB
- **`GET /readyz`** — Collector readiness and bounded `DescribeTable`; Can return 503 when not ready


The portal is exposed by the shared internal ALB: client HTTPS 443 terminates at ALB; the monitor Service and pod speak **HTTP 8080**. This is an expected ingress boundary, not a reason to configure HTTP->HTTPS at the pod backend.

### 7.2 What engineers should see

The portal displays deployment identity, grouped pipeline/role, effective status, explicit freshness, current lease ownership, critical services, process-discovery status, and per-process type/status/lag/rule mode/age/ABEND counters. Raw GoldenGate REST error text, credentials, internal hostnames, ARN values and CA paths are not displayed; HTML values are escaped.

**Interpretation example:** `5s / thr 300s (alert)` describes observed lag and a configured threshold/mode. It does not necessarily mean an **active alert notification** was generated. A row showing `0s / thr 30s (alert)` similarly does **not** mean a fired alert, and could reflect an operator-adjusted CONFIG value rather than the Terraform seed.

### 7.3 Evidence and screenshots

The project has supplied monitor/CDC screenshots covering GoldenGate runtime/replication health and the monitor page. For publication, preserve their original timestamps and captions, and verify every visible value against the actual runtime/monitor state. The screenshot collection referenced as `20-goldengate-replication-running.png` through `28-goldengate-monitor-cdc.png` belongs primarily in the dedicated CDC validation page, with selected monitoring figures cross-referenced here.


---

## 8. CloudWatch metric contract and two-switch publication

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-ad-phase6-cloudwatch-gates.png — Monitor CloudWatch publication controls and gaps]**

*Figure 3 — Both the global deployment setting and each runtime's DynamoDB CONFIG setting must be literal true; publication is separate from alarm delivery.*

### 8.1 Actual custom metric names

The code constructs the following manager-compatible metrics in namespace **`GoldenGate/Pipelines`**:

| Scope and dimensions | Metrics | Meaning |
| --- | --- | --- |
| Deployment: `Deployment`, `DeploymentType` | `LagBreached`, `AbendFailure`, `DeploymentDown`, `HeartbeatAgeSeconds` | Per-runtime lag/error/down and lease-fenced publisher heartbeat |
| Critical service: plus `Service` | `CriticalServiceDown` | Per-service availability |
| Process: plus `Process` | `ExtractLagSeconds`, `ReplicatLagSeconds`, `AbendState`, `AbendEvent` | Discovered process state when configured |

`HeartbeatAgeSeconds=0` is emitted only after a successful current fenced deployment-state write; it is **not** evidence the GoldenGate process itself is healthy. Missing metric data must not be interpreted as a zero or green status. A future dead-man alarm would need an explicit missing-data policy.

### 8.2 Both independent publication gates

Metrics are emitted only if **both** conditions hold:

```text
CLOUDWATCH_PUBLISH_ENABLED is literal True
        AND
CONFIG.metricsEnabled is literal True
        |
        v
Build gated metric batch → put_metric_data to GoldenGate/Pipelines
```

The default chart sets `cloudwatch.publishEnabled=false`, and Terraform seeds each runtime's `CONFIG.metricsEnabled=false`. A string `"yes"`, integer `1` or an unrelated `alertsEnabled=true` does not satisfy these checks.

### 8.3 MAIN and specialist workflow behavior

The Phase 6B orchestrator calls `50-sub-monitor.yaml` with `enable_cloudwatch_publication=true` and `metrics_gate_expectation=any`. This signals the **desired deployed global hard switch** for that orchestrated run. It **does not automatically enable each runtime's `CONFIG.metricsEnabled` flag**. Therefore a successful Phase 6B does **not** prove metric datapoints were published.

The standalone specialist workflow defaults publication **false** and has a fail-closed live CONFIG preflight when an operator explicitly requests `true`, with separate initial-bootstrap/repair paths described in its source. Avoid misreading the older README line “the deployed Helm default is false” as proving what the final actual MAIN deployment parameter currently is. Confirm `CLOUDWATCH_PUBLISH_ENABLED` from the actual deployed pod and the exact workflow invocation.

### 8.4 Approved per-runtime activation

The repository includes `.github/workflows/80-ops-monitor-metrics-config.yaml`, a dedicated controlled workflow to change **one** runtime's `CONFIG.metricsEnabled` through its existing monitor pod IRSA. It supports:
- Dry-run by default (`apply_change=false`).
- Explicit desired literal Boolean and exact action confirmation for live updates.
- A precondition that the **global hard switch is already true** before enabling per-runtime publication.
- A conditional `UpdateItem` against the selected CONFIG row, not a whole-table scan or Terraform state edit.
- Post-change observation that the CONFIG value matches and alerting remains disabled, plus checks for known monitor/CloudWatch errors.

This operational workflow itself correctly states that enabling the CONFIG gate **does not prove the metric reached CloudWatch**. Capture actual CloudWatch metric datapoints with dimensions, timestamps and periods for final verification.

### 8.5 Current notification and historical state limits

The Phase 2 `gg-alerts` table and `gg-metrics-history` table exist as infrastructure. Their presence does **not** prove an active `gg-alerter`, SNS distribution, email/on-call notifications or a continuous metrics-history writer. The initial alert routing policy is disabled. No automatic GoldenGate repair or restart is performed.


---

## 9. Phase 6D/6E health and process acceptance

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-ac-phase6-health-classifier.png — Generic discovery-aware health acceptance]**

*Figure 4 — The monitor must show current, healthy runtime and lease data; an EMPTY configured-process inventory is valid before DBA setup, while unhealthy discovered processes fail acceptance.*

### 9.1 Phase 6D — validate the monitor itself

The strict monitor acceptance tool checks deployment/ReplicaSet/Pod structural ownership and exact expected image/chart configuration. It selects **one verified Ready pod** through that ownership chain, not a random first pod or any pod matching an unverified label. Against that same selected pod, it performs bounded in-pod calls to:
- `GET http://127.0.0.1:8080/healthz`
- `GET http://127.0.0.1:8080/readyz`

Both must return HTTP **200**. It then reruns strict acceptance using the observed statuses; `HEALTHY` is required. A failed Kubernetes API connection, malformed probe output or non-200 status is not coerced to success.

### 9.2 Phase 6E — check monitor-to-runtime health

The end-to-end job uses the **same verified monitor pod** from Phase 6D to capture `GET /api/processes`; it passes the captured JSON into the **offline/pure** `automation/orchestration/end_to_end_acceptance.py` classifier. It polls for convergence within a fixed positive bounded timeout/interval, allowing normal new-monitor `STARTING`/`MISSING` states time to become current.

Every enabled runtime in the global registry must appear **once and only once**; extra/stale/duplicate/malformed deployment rows are rejected.

For each active runtime, the classifier requires:
- `effectiveStatus="UP"`.
- `fresh=true` and sane nonnegative age.
- Current lease object with `fresh=true` and nonempty holder.
- At least one reported critical service and no unreachable critical services.
- Service Manager registration `status="OK"` with valid registered name and routes.
- Process-discovery schema is valid and no discovered row is stale, `ABENDED` or malformed.

### 9.3 The decisive manual-replication distinction

| Process discovery | Phase 6E acceptance | Reason |
| --- | --- | --- |
| Absent/null or **`EMPTY`**, with healthy deployment/lease/services | **Permitted** | Valid after automated runtime deployment but before DBA configures Extract/Replicat |
| **`OK`**, all reported processes structurally valid, nonstale and not ABENDED | **Permitted** | Configured process inventory is safe |
| `PARTIAL`, `UNAVAILABLE`, `INVALID_RESPONSE` or unknown status | **Blocked** | Monitoring cannot reliably prove process safety |
| Any stale, ABENDED or malformed process row | **Blocked** | Actual discovered fault is not suppressed |
| Missing/foreign runtime, stale lease or registration/critical service failure | **Blocked** | Runtime monitoring envelope is not healthy |

**Not required in Phase 6E:** specific process names like `EPG001` or `RMS001`, explicit Distribution Path names, expected checkpoint positions, target SQL row parity or an automated replication topology reconciliation. These are **deliberately outside** the generic acceptance contract.

### 9.4 What the successful POC CDC test separately demonstrates

The PostgreSQL→SQL Server POC was functionally tested through source-only **INSERT → UPDATE → DELETE** of synthetic record `id=1001`, with target SQL Server matching each stage and GoldenGate Extract/Replicat showing **1 insert, 1 update and 1 delete**, zero discards. Distribution reported **3 DML LCRs** (and six total LCRs, not six replicated business changes). The runtime path used GoldenGate Distribution and Receiver over WebSocket; the Receiver UI reports `WS` and independent TLS termination/verification remains a security check.

This is credible transaction-level evidence for one test case. It is distinct from a green Phase 6 monitoring gate and does not establish Oracle→PostgreSQL CDC, automatic failover, sustained throughput or recovery RPO/RTO.

---

## 10. Phase 6F mode-aware final validation

### 10.1 The final gate implementation

`automation/phases/phase6/phase6_final.py` is a **pure mode-aware result checker** invoked by the always-running Phase 6F. It consumes resolved `true`/`false` strings and the exact individual GitHub job result strings—not an inferred overall graph status. Missing, malformed or unsupported booleans fail closed.

The checker:
1. Requires Phase 1 `validate_model=success` before trusting its outputs.
2. Requires the shared-secrets validation in all relevant modes.
3. Requires selected runtime build/render if `has_changes=true`.
4. Requires approved runtime deletion if `has_deletions=true`.
5. In real Deploy, requires Terraform, Argo CD, platform and observability acceptance.
6. In Deploy with active runtimes, requires runtime fleet acceptance and **every** monitor/E2E job in the live chain.
7. In Validate with active runtimes, requires monitor dry-run validation and tolerates correctly skipped live deployment stages.
8. Rejects a required `skipped`, `failure` or `cancelled` result; allows a legitimate skip for inapplicable stages.
9. Reruns the canonical deployment-model validation after the rollout and writes a human-readable orchestration summary.

### 10.2 Acceptance means deployment readiness—not DBA replication sign-off

The final summary explicitly says database connections, Extract, trails, Distribution Path and Replicat are configured **manually by an operator/DBA after pipeline completion**, and the shared monitor observes whatever processes are subsequently configured. This is the precise, source-backed definition of the automated deployment's success.

Do not rename the acceptance result “CDC passed” unless a separate functional test record accompanies it.

---

## 11. Read-only operational verification

### 11.1 Preconditions

Use an approved operator workstation or CodeBuild/VDR access context with the correct workload AWS account and Kubernetes authorization. Verify that the inspected EKS cluster is `gg-poc-dev` in the approved DEV region. The examples below are **read-only** and intentionally avoid dumping secret values.

### 11.2 Kubernetes monitor health

```bash
kubectl get namespace goldengate-monitoring --show-labels
kubectl get deployment gg-monitor -n goldengate-monitoring
kubectl get pods -n goldengate-monitoring -o wide
kubectl get service gg-monitor -n goldengate-monitoring
kubectl get ingress -n goldengate-monitoring
kubectl get serviceaccount gg-monitor -n goldengate-monitoring
kubectl get applications.argoproj.io -n argocd
```

**Expected:** Deployment Ready, monitor pod Ready, correct monitoring namespace/IRSA identity, ClusterIP service on port 8080, approved internal ALB ingress and Argo CD Application `Synced/Healthy`.

### 11.3 Health and status endpoints

For an already authorized, verified **Ready** monitor pod, from an approved Kubernetes session:

```bash
# Replace only with the pod name you have verified is Ready and not terminating.
POD_NAME="<verified-ready-monitor-pod>"

kubectl exec -n goldengate-monitoring "$POD_NAME" -- \
  python3 -c 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:8080/healthz", timeout=3).status)'

kubectl exec -n goldengate-monitoring "$POD_NAME" -- \
  python3 -c 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:8080/readyz", timeout=5).status)'
```

**Expected:** HTTP `200` for both. `/healthz=200` alone does not mean the collector has a current lease or DynamoDB access. Use the approved portal or a sanitized `/api/processes` inspection for fleet freshness.

Avoid pasting full API JSON responses into public tickets; inventory rows can reveal internal deployment names and monitoring metadata. Record only approved redacted evidence.

### 11.4 Local repository-only validation

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-deployment-model.py --environment dev validate
python3 automation/goldengate-deployment-model.py --environment dev registry \
  --output /tmp/goldengate-deployments.yaml

python3 automation/phases/phase6/phase6_monitor.py --help
python3 automation/phases/phase6/phase6_final.py --help
```

The generated registry contains deployment metadata and host references; treat it as **internal configuration** and do not upload it to unrestricted documentation. These commands do not prove AWS live state.

### 11.5 Operator diagnostic contract probe

`monitoring/monitor/tools/gg_api_contract_probe.py` is a **manual-only** read-only structural probe to determine REST response shapes safely. It does not run inside the production collector and does not write DynamoDB or CloudWatch data. Never infer that an example host/deployment in README matches this POC. The current collector source is authoritative for which endpoints it actually calls.

---

## 12. Troubleshooting and safe recovery

| Symptom | First likely boundary | Safe action |
| --- | --- | --- |
| Phase 6A `BROKEN` | Monitor resource/Application ownership collision | Inspect labels, Application and owner refs; do not force adoption |
| 6B Helm/OCI publish fails | Private ECR chart, base image digest, IAM, chart package | Verify approved artifact/source and role; never fall back to public image |
| Pod Pending / CSI mount failure | Namespace, monitor IRSA, Secrets Store CSI, EKS/DNS | Inspect pod events and service account; don't commit plaintext credentials |
| `/healthz=200`, `/readyz=503` | Collector not ready or DynamoDB `DescribeTable` failure | Check DynamoDB/IAM/VPC endpoint and collector status |
| Monitor displays `MISSING` or stale state | Canonical `STATE#_deployment` not yet written/fresh; lease missing | Check leader acquisition, current lease and timestamps; no manual fake state |
| Lease holder flaps | Rollout/STS/conditional-write or competing monitor pods | Inspect lease transitions and logs; avoid clearing LEASE blindly |
| GoldenGate registration `UNROUTED` | NGINX deployment-scoped route or persistent name mismatch | Confirm Phase 5 resolver and registered deployment; don't rename persisted GG |
| Discovery `EMPTY` | No DBA processes configured | Expected before DBA setup; run separate CDC setup/acceptance |
| Discovery `PARTIAL` or `UNAVAILABLE` | Admin REST endpoints, credentials, TLS or response shape | Inspect sanitized collector summary and endpoint status; no insecure fallback |
| Process is `ABENDED` | Actual Extract/Replicat fault | Escalate DBA with GoldenGate reports; monitor won't auto-restart it |
| Critical service `DOWN` | adminsrvr/distsrvr/recvsrvr route unreachable | Check underlying GoldenGate service and platform/network; no suppression |
| PMS shows `PARTIAL` | Per-process detail failure or fixed 30s collection budget | Compare endpoint contracts and logs, not presumed runtime DOWN |
| Portal status shows healthy but CloudWatch empty | One/both metric gates false, no publisher or bad IAM/network | Check global and per-runtime switch separately and actual CloudWatch datapoints |
| Alarm email not received | Alert pipeline not implemented/activated/tested | Don't treat `gg-alerts` table as delivery evidence |
| 6E times out | Missing/stale runtime, no lease, registration issue or invalid process row | Inspect exact classifier reasons; don't bypass final gate |
| 6F fails because required job skipped | Incorrect mode/gate/job dependency | Compare resolved `effective_deploy`, active/change/deletion flags and individual results |
| Monitor dashboard lists stale runtime | Generated registry/outdated Argo CD application or removed deployment | Reconcile from approved folder-driven descriptors; no hand-edited registry |

### 12.1 Forbidden shortcuts

Do **not** reset EFS `/u02`, delete PVCs, clear checkpoints, reinitialize GoldenGate deployments, stop/start DBA processes from monitor troubleshooting, hand-write a fake DynamoDB `STATE#` record, broaden IAM to wildcard AWS resource access, or manually flip unreviewed CONFIG flags just to make the final gate green. These would compromise state safety or hide real incidents.

### 12.2 Recovery and rollback boundaries

An approved monitor chart/image rollback and global publication switch disablement can be executed through the existing specialist workflow. This does **not** restore historical process state, ensure metric backfill, reverse a source database transaction or change GoldenGate trail/checkpoint position. Fencing and lease renewal must be allowed to converge normally; controlled test records should be captured before claiming failover durability.

---

## 13. POC evidence and acceptance register

| Evidence ID | Capture | What it proves | Status |
| --- | --- | --- | --- |
| **P6-01** | MAIN #92 Phase 6A–6F job graph, selected environment and timestamp | Required Phase 6 job success under real deployment | Corporate run summary exists; child evidence pending |
| **P6-02** | Phase 6A ownership `ABSENT/OWNED` and 6B Argo CD sync | Safe monitor reconciliation | Implementation verified; log attachment pending |
| **P6-03** | Monitor Helm OCI artifact version, image digest, ECR scan/provenance | Approved private artifact | Image/source evidence pending |
| **P6-04** | `gg-monitor` pod, non-root security context, IRSA and ingress metadata | Deployed control-plane shape | Source-backed; live metadata screenshot pending |
| **P6-05** | Phase 6D selected Ready pod, `/healthz=200`, `/readyz=200` | Pod/process and DynamoDB readiness | Child job output pending |
| **P6-06** | DynamoDB CONFIG/LEASE/STATE row metadata for one deployment | Fresh fenced collector state | Sanitized operational screenshot pending |
| **P6-07** | Monitor dashboard showing four runtimes grouped into two pipelines | Canonical registry equality and usable portal | Prior screenshot provided; cross-reference after redaction |
| **P6-08** | Registration `OK`, critical service status and current process-discovery status | Read-only GoldenGate service monitoring | POC screenshots/collector evidence; exact child logs pending |
| **P6-09** | Phase 6E bounded poll and HEALTHY classifier output | Fleet/process safety (not CDC name conformance) | Job logs pending |
| **P6-10** | 6F mode-aware result summary | No required stage accidentally skipped | Corporate final summary available; attach exact job record |
| **P6-11** | Two metric gates and actual CloudWatch datapoints | Active metric delivery | **Not independently demonstrated** |
| **P6-12** | Actual SNS/on-call alert delivery and dead-man missing-data alarm | Operational notification | **Not demonstrated** |
| **P6-13** | PG→SQL Server synthetic insert/update/delete, Extract/Replicat/Distribution/Receiver | Functional CDC | **Verified separately**, screenshot set 20–28 |
| **P6-14** | Oracle→PostgreSQL replication DML/row parity | Second CDC pathway | **Not demonstrated** |
| **P6-15** | Node failure, standby lease, process fault, persistence restore, RPO/RTO tests | Operational resilience | **Pending controlled tests** |

**Confluence evidence handling:** crop/redact internal hostnames, IAM role/account identities, Kubernetes Secret fields, source/target DB account names where classified, and any customer-sensitive context. Cite dates, approval records, exact code/run SHA and what each screenshot genuinely establishes.

---

## 14. Manager requirements crosswalk

| Manager requirement | Actual Phase 6 contribution | As-built qualification |
| --- | --- | --- |
| GoldenGate estate monitoring | Shared passive REST collector + operator portal across active runtimes | Four deployed runtimes; discovered process safety |
| Deployment and service availability | Registration, adminsrvr/distsrvr/recvsrvr probes, freshness and leases | Generic required services; no active healing |
| Extract/Replicat health and lag | Named-process discovery, STATE rows, thresholds/ABEND, optional CloudWatch metrics | No exact desired process enforcement; Receiver Path process inventory gap |
| Metrics and dashboard | `GoldenGate/Pipelines` metric contract and Terraform dashboard | Publication is independently gated; verify live datapoints |
| Distributed collector safety | Per-runtime DynamoDB lease and conditional fenced STATE updates | Prevents stale leader writes; failover test evidence pending |
| Automation and acceptance | Six jobs with strict independent acceptance/final gate | MAIN six-phase success; child evidence needed |
| Alert notifications | Config and future alert table/infrastructure | **Not delivered or proven** via gg-alerter/SNS |
| Centralized application logs | Phase 4 Fluent Bit container logs and CloudWatch log groups | No GoldenGate `/u02` file logs by default |
| Database replication verification | Independent DBA functional tests | PG→MSSQL DML test verified; Oracle→PG remains |
| Recovery and operator runbooks | Mode-aware troubleshooting and non-destructive control boundaries | Not a substitute for DR/RPO/RTO or automatic recovery |
| Secure restricted network | IRSA, private internal ALB, CSI-mounted credentials, TLS-verified REST | Verify actual IAM/TLS/PKI approvals |
| Architecture handover | Source index, diagrams, glossary, evidence register and known gaps | Engineering draft pending formal bank review |

**Manager conceptual differences:** The manager's diagram includes `gg-alerter`, possible runtime sidecars and Kafka/DAA. The implemented monitor is one passive service with a read-only portal; container logging is a Phase 4 DaemonSet and telemetry collection is not itself an alert-delivery guarantee.

---

## 15. Limitations, production readiness and follow-up

| ID | Finding | Required next action |
| --- | --- | --- |
| **MON-01** | Receiver service is probed, but Receiver Path entries are not independently inventoried and rendered as process rows | Add approved Receiver Path REST discovery and schema/health tests |
| **MON-02** | Generic process acceptance allows EMPTY prior to DBA configuration | Define separate per-pipeline DBA/process-name/SQL parity production acceptance |
| **MON-03** | Alerting metadata and routing table exist, but active notifications are not proven | Implement, authorize and verify alerter/SNS/on-call delivery and missing-data alarms |
| **MON-04** | Two CloudWatch metric publication gates may leave metrics absent | Capture actual global env/per-runtime CONFIG and CloudWatch datapoints/alarms |
| **MON-05** | PMS 30s bounded collection is in source; README still contains stale “unimplemented” sentence | Correct README and capture real PMS observation results |
| **MON-06** | No confirmed node-failure/lease-leadership recovery, standby cutover or table PITR drill | Run controlled resilience and DynamoDB recovery tests |
| **MON-07** | Stale threshold 120s and 30s UI refresh are DEV defaults; publish period/rate may differ | Validate operational alert thresholds and dashboard interpretation |
| **SEC-01** | Approved IRSA/secret/PKI boundary exists but not a full signed-off security audit | Review actual deployed roles, TLS SNI/CA and Secret storage |
| **OPS-01** | No automatic Extract/Replicat repair and no protected operator runbook for it | DBA owns manual recovery/approval process |
| **OPS-02** | Monitoring CONFIG fields for autoStart/failover do not imply implementation | Do not publish unsupported self-healing claims |
| **CDC-02** | Oracle→PostgreSQL runtime pair deployed but DML verification incomplete | DBA configure and run controlled functional CDC test |
| **GOV-01** | MAIN Terraform governance override default needs approval/remediation | Follow earlier Phase 1–5 governance risk register |
| **DOC-01** | Corporate exact SHA/logs and manager image-source approval pending | Attach approved redacted original evidence and sign-off |

**Production readiness judgment:** A working DEV monitor and successful generic deployment-health chain are necessary milestones, not sufficient evidence of production resilience, active on-call alerting, validated failover/RPO/RTO, durable log ingestion, CMK/retention compliance or target data parity under real load.

---

## 16. Source index, diagram register and revision history

### 16.1 Diagram files

**Figure details**

- **1** — **`diagram-aa-phase6-six-job-acceptance.svg`** (Confluence link target: `assets/diagrams/diagram-aa-phase6-six-job-acceptance.svg`; link after page creation); Six-job lifecycle and mode-aware final gate
- **2** — **`diagram-ab-phase6-monitor-collector.svg`** (Confluence link target: `assets/diagrams/diagram-ab-phase6-monitor-collector.svg`; link after page creation); Passive collector, registry, lease/fencing and portal
- **3** — **`diagram-ad-phase6-cloudwatch-gates.svg`** (Confluence link target: `assets/diagrams/diagram-ad-phase6-cloudwatch-gates.svg`; link after page creation); Global and per-runtime CloudWatch publication gates
- **4** — **`diagram-ac-phase6-health-classifier.svg`** (Confluence link target: `assets/diagrams/diagram-ac-phase6-health-classifier.svg`; link after page creation); Generic process-discovery safety acceptance


All SVG files use the same white/navy/teal theme as previous pages. The diagrams represent **logical control and data flows**, not an approved low-level network topology.

### 16.2 Source reference index

**Source reference**

- **`.github/workflows/60-phase-monitor-final-acceptance.yaml`** — Phase 6A–6F wrapper, selection, gating and exact results
- **`.github/workflows/50-sub-monitor.yaml`** — Specialist monitor CI validation, private image/chart delivery, Argo CD reconcile and CloudWatch switch handling
- **`.github/workflows/80-ops-monitor-metrics-config.yaml`** — Approved single-runtime CONFIG.metricsEnabled dry-run/apply update
- **`automation/phases/phase6/phase6_monitor.py`** — Phase 6 ownership/validation and bounded in-pod monitor/E2E checks
- **`automation/phases/phase6/phase6_final.py`** — Mode-aware final job-result contract
- **`automation/orchestration/monitor_state.py`, `monitor_acceptance.py`** — Monitor ownership and strict readiness classifiers
- **`automation/orchestration/end_to_end_acceptance.py`** — Pure global fleet/process safety classifier
- **`monitoring/monitor/monitor.py`** — Read-only HTML portal and HTTP health/process/status APIs
- **`monitoring/monitor/collector.py`** — DynamoDB lease/fencing, GoldenGate REST discovery, PMS, state and metrics
- **`monitoring/monitor/config.py`, `health_rules.py`, `ui.py`** — Registry/identity, safe policy evaluation and UI presentation
- **`monitoring/monitor/tools/gg_api_contract_probe.py`** — Manual read-only REST contract inspection
- **`helm/goldengate-monitor/Chart.yaml`, `values.yaml`, `templates/`** — Shared monitor Deployment/IRSA/CSI/ConfigMap/Ingress/NetworkPolicy resources
- **`envs/dev/goldengate-monitor/values.yaml`** — Actual DEV monitor values
- **`envs/dev/dynamodb.tf`, `cloudwatch_dashboard.tf`** — Monitor state/alert/history table scaffolding and dashboard
- **`envs/dev/environment.yaml`, `automation/goldengate-deployment-model.py`** — Authoritative AWS environment and active runtime registry
- **`automation/phases/phase6/tests/`, `monitoring/monitor/tests/`** — Unit/contract test sources; actual CI outputs to attach


### 16.3 Adjacent pages

- **00 — Architecture and Implementation Overview** (Confluence link target: `00-overview.md`; link after page creation)
- **01 — Detailed Solution Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **02 — Phase 1 Deployment Model** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation)
- **03 — Phase 2 AWS Infrastructure** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation)
- **04 — Phase 3 Argo CD and GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation)
- **05 — Phase 4 Platform, Security & Observability** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation)
- **06 — Phase 5 GoldenGate Runtime Deployment** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation)
- **08 — PostgreSQL → SQL Server CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation) 
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 


### 16.4 Change log

| Version | Date | Change summary | Review state |
| --- | --- | --- | --- |
| **1.0** | 06-Nov-2026 | Complete Phase 6 monitoring guide; source-backed passive monitor and six-job final acceptance; lease/fencing, REST/PMS, two-step CloudWatch gates, four embedded diagrams, glossary, runbooks and manager crosswalk | Engineering draft, approval pending |

**Required reviewers:** DevSecOps/GitHub Actions owner, AWS/EKS platform team, GoldenGate DBA, CloudWatch/on-call team, InfoSec/PKI, architecture owner and project sponsor.

---

*This is source-backed documentation of the reviewed DEV implementation. Do not publish untested monitoring capabilities as implemented or treat the automated end-to-end deployment gate as proof of SQL-level change replication.*


