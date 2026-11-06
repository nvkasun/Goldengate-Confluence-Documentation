# 03 — Phase 2: AWS Infrastructure & Prerequisites

> **Oracle GoldenGate on Amazon EKS — Implementation Deep Dive**  
> *Application-owned Terraform resources, shared infrastructure dependencies, cross-account roles, persistent EFS, protected secrets, DynamoDB, CloudWatch and corporate deployment governance*

**Document details**

- **Document ID** — GG-EKS-POC-PH2-001
- **Version / baseline** — 1.1 — 05 November 2026
- **Status** — **Engineering draft; AWS/platform, DBA, security and architecture sign-off pending**
- **Environment** — DEV POC, `eu-west-1`, private EKS `gg-poc-dev`
- **Parent documents** — [00 — Solution Overview](00-overview.md) · [01 — Detailed Architecture](01-executive-architecture.md) · [02 — Phase 1 Deployment Model](02-phase1-deployment-model.md)
- **Implementation source** — [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main`; deployed revision to confirm
- **POC reference** — Manager's GoldenGate EKS POC document, current-state/target architecture diagrams and reconstructed reference ZIP
- **Corporate acceptance reference** — Successful six-phase MAIN workflow run #92, 05-Nov-2026 — individual Terraform apply plan/resources and approval evidence to attach
- **Owner / classification** — **[TO CONFIRM — ADCB authorized technical owner, reviewers, classification and retention policy]**


**Cloud Factory source qualification:** The `Infra-repo/` folder in the reviewed implementation source repository is a **reconstruction/reference**, not the approved corporate infrastructure repository. Its `Infra-repo/envs/dev/eks.tf` explicitly documents a missing ACM certificate input; do not present reconstructed node groups, RDS instances or networking as the exact live corporate Terraform or as an independently validated plan/apply. Verify against the authorized Cloud Factory repository and AWS state.

**As-built versus proposal.** The manager's POC calls for an EKS platform with networking, container registry, IAM, persistent storage, secrets, logging and repeatable IaC. **The current application Terraform does not itself create EKS, VPC, subnets, Transit Gateway, Direct Connect, OIDC provider or the internal ALB.** It consumes and verifies the relevant landing-zone infrastructure and provisions the application-owned AWS prerequisites. The manager's third diagram is a proposed multi-account topology, not proof that every pictured integration or alerting function is deployed and tested.

**Classification:** Source-backed = present in reviewed implementation; validated = supported by supplied corporate workflow/runtime/database evidence; pending = not yet independently evidenced; proposed = manager design or future option. This page intentionally excludes live secret contents, account IDs, OIDC issuer IDs, internal route/CIDR details, credential exports and unapproved screenshots.

**Reading guide:** [Start here](../README.md) · [Evidence and original screenshots](EVIDENCE_REGISTER.md) · [Publication standard](PUBLICATION_GUIDE.md). Architecture diagrams explain the design; only genuine approved screenshots prove an actual test or deployed state.

## Terminology — What does “canonical” mean?

In this implementation, **canonical** means the **single authoritative source of a configuration value or runtime identity**. Other components must read from, validate against, or derive their settings from that authoritative source, rather than maintaining separate, potentially inconsistent copies.

For example, **`envs/dev/environment.yaml` is the canonical environment configuration**. It specifies shared information such as `aws.region`, `eks.clusterName`, the EKS OIDC issuer and the intended IAM role names. Terraform consumes these through `envs/dev/environment.tf`; GitHub Actions and Python tooling use `automation/goldengate-environment.py` to derive the same settings. If the authoritative value changes, its dependent configuration and generated policies must be validated again.

Likewise, **the folder `envs/dev/pipelines/<pipeline>/<runtime>/values.yaml` is the authoritative descriptor for that individual runtime**, and the runtime folder name is its canonical identity. This eliminates conflicting hardcoded lists of GoldenGate runtimes across Terraform, Helm and workflows.

| Term used in this page | Plain-English meaning | Concrete implementation example |
| --- | --- | --- |
| **Canonical environment** | One approved source for shared environment settings | `envs/dev/environment.yaml` |
| **Canonical runtime identity** | One consistent name for a GoldenGate deployment across automation | Runtime folder name such as `gg-postgresql-repltest-001` |
| **Canonical resolver / parser** | A tool that reads and validates authoritative configuration | `automation/goldengate-environment.py` |
| **Canonical region** | The AWS region derived from the environment file, not typed separately into each workflow | `aws.region: eu-west-1` |

**Important distinction:** Canonical does **not** mean every setting is in one file. Shared environment settings have one authoritative file, while each runtime has its own authoritative descriptor. It also does **not** imply the file is always correct: live AWS/EKS preflight verifies that declared identities match the real environment.

---

## Contents

1. [Purpose and Phase 2 acceptance boundary](#1-purpose-and-phase-2-acceptance-boundary)
2. [Account and resource ownership model](#2-account-and-resource-ownership-model)
3. [Deployment workflow and Terraform execution](#3-deployment-workflow-and-terraform-execution)
4. [Canonical configuration and Terraform state](#4-canonical-configuration-and-terraform-state)
5. [Network and EKS dependencies](#5-network-and-eks-dependencies)
6. [IAM, OIDC and IRSA](#6-iam-oidc-and-irsa)
7. [ECR and image/Helm artifact prerequisites](#7-ecr-and-imagehelm-artifact-prerequisites)
8. [Persistent Amazon EFS](#8-persistent-amazon-efs)
9. [AWS Secrets Manager and PKI](#9-aws-secrets-manager-and-pki)
10. [DynamoDB monitoring-state tables](#10-dynamodb-monitoring-state-tables)
11. [CloudWatch resource foundations](#11-cloudwatch-resource-foundations)
12. [Security, governance and deployment safety](#12-security-governance-and-deployment-safety)
13. [Operational validation and evidence](#13-operational-validation-and-evidence)
14. [Troubleshooting and safe rollback boundaries](#14-troubleshooting-and-safe-rollback-boundaries)
15. [Manager requirements traceability](#15-manager-requirements-traceability)
16. [Open risks, diagrams and source references](#16-open-risks-diagrams-and-source-references)

---

## 1. Purpose and Phase 2 acceptance boundary

Phase 2 prepares the AWS **application prerequisites** for subsequent Argo CD, GoldenGate runtime and monitoring workloads. It is not a fresh enterprise landing-zone build. It follows Phase 1's canonical descriptor, environment and state-preservation checks; then performs its own repeatable checks before invoking the corporate Terraform reusable workflow.

### 1.1 Objectives

- Consume a **single validated DEV environment contract**, including region, cluster identity and cross-account context.
- Verify required existing EKS/OIDC ownership before managing any application resource.
- Create or reconcile approved **IAM roles**, **protected secrets**, **dedicated managed EFS filesystems**, **DynamoDB tables and seed records**, **CloudWatch log groups**, **Container Insights performance log destination** and **fleet CloudWatch dashboard** as declared in the Terraform root.
- Apply organization tagging and module conventions from corporate Terraform modules.
- Protect existing GoldenGate state and prevent accidental secret/resource replacement or unsupported EFS decommission.
- Use the corporate approved reusable Terraform workflow rather than a custom `terraform apply` shell script.
- Produce sufficient evidence that the environment is ready for Phase 3 through Phase 6.

### 1.2 Distinct acceptance levels

| Level | Meaning | Current evidence |
| --- | --- | --- |
| Code implemented | Resource declaration exists in `envs/dev` Terraform or a workflow references it | Verified from implementation source repository |
| Terraform apply successful | Corporate Terraform workflow completed for selected environment | MAIN run #92 succeeded; resource-by-resource plan/apply logs still to attach |
| Live resource verified | Resource exists in correct workload account with expected ownership/encryption/access | Requires approved AWS console/API evidence for each critical resource |
| End-to-end capability validated | Consumer reads/writes the resource and acceptance criteria pass | Some functionality proven through active runtimes and monitor; alarm delivery, backup/restore and full metrics verification still pending |

**Do not infer a working SNS notification or automatic failover from the existence of a DynamoDB table, CloudWatch dashboard or Terraform configuration.**

---

## 2. Account and resource ownership model

![Phase 2 resource ownership: existing landing zone versus application Terraform](https://drive.google.com/thumbnail?id=13P84TJLlm1T_E8rex8eIV4cfQyaAQsw2&sz=w1700)

*Figure 1 — Approved conceptual ownership separation. GoldenGate Terraform uses an existing EKS/network foundation rather than recreating it. EFS CSI access points, OCI repositories and Kubernetes workloads have distinct ownership.*

### 2.1 Responsibility boundaries

| Area | Owner/management plane | Treatment in this POC |
| --- | --- | --- |
| Central enterprise network | Landing-zone/network team | Direct Connect, TGW/route domains, private DNS, shared firewall/egress policies are external dependencies; exact topology needs network approval |
| Private EKS / OIDC | Cloud Factory foundation / platform infrastructure | Existing `gg-poc-dev` cluster and IAM OIDC provider are discovered by Terraform data sources and verified against canonical environment |
| Node groups, VPC, subnets | Platform/landing-zone | Not created by this app Terraform root |
| Internal ALB | AWS Load Balancer Controller / Kubernetes Ingress lifecycle | Configuration and actual ALB reconciliation belong to later app/ingress phases; not a `aws_lb` Phase 2 resource |
| Engineering-account ECR | Approved artifact supply/build workflows and registry policy | Image and chart registry identity consumed through environment; OCI chart creation/import not performed by `envs/dev` Terraform |
| Application IAM roles | Phase 2 Terraform | Cross-account deploy role, runtime and monitor IRSA, OCI token-sync role, Fluent Bit and CloudWatch agent roles |
| Runtime EFS filesystem / mount targets | Phase 2 Terraform for `managed` mode | One dedicated managed filesystem per eligible runtime; shared EFS SG is looked up, not created here |
| CSI access points and PVCs | EFS CSI driver / workload Helm | Created/mounted via Kubernetes storage layer, not `envs/dev/efs.tf` |
| Admin/TLS secret resource identities | Phase 2 protected Secrets Manager Terraform modules | Source/target admin and wildcard TLS secret objects; payload supply/rotation separately governed |
| Monitor state tables | Phase 2 Terraform | Three DynamoDB tables, disabled/initial policy seed items, distinct live writer ownership |
| CloudWatch prerequisites | Phase 2 Terraform | Log groups, Container Insights performance group, fleet dashboard; log shipping/agent application install in later phases |

### 2.2 Architectural consequence

The manager's target drawing shows a complete AWS path from enterprise network through EKS to observability. This page **does not pretend that the application repository owns all those boxes**. Cross-account architecture must be documented as a combination of inherited landing-zone services, Phase 2 application Terraform and later Kubernetes/GitOps resources.

**[NETWORK DIAGRAM PLACEHOLDER — approved central account, VPC, subnet, DX/TGW, DNS/private ALB route, EFS SG and VPC endpoint ownership. Use network-team-approved image rather than inventing exact routes.]**

---

## 3. Deployment workflow and Terraform execution

![Phase 2 validation, EFS guard and corporate Terraform apply](https://drive.google.com/thumbnail?id=1edYYl_zRSFikS2y5JkwjBS5GH_mYt6fc&sz=w1700)

*Figure 2 — Reusable workflow entry, two independently checked Phase 2A gates and corporate Phase 2B Terraform apply.*

### 3.1 MAIN-to-Phase-2 entry condition

The main workflow job is named **`Phase 2 | AWS Application Prerequisites`** and has the internal job ID `terraform_sync_once`.

It invokes `.github/workflows/10-sub-iam-secrets.yaml` only after **Phase 1 succeeds and `effective_deploy=true`**. The reusable workflow receives the selected environment, centrally validated governance inputs and exceptional EFS replacement scope. A Validate-only MAIN action does not run Terraform.

The Phase 2 sub-workflow can also be manually dispatched on its own. Therefore, it implements its **own validation and managed-EFS inventory gate**, rather than assuming every caller previously passed MAIN Phase 1.

### 3.2 Exact reusable workflow structure

| Job | Implementation | Mode / outcome |
| --- | --- | --- |
| **Phase 2A — Validate AWS Application Prerequisites** | `validate_environment_config` | Local runner checks: Python/PyYAML, canonical environment, generated IAM policy drift, canonical region, governance input, job outputs and summary; no Terraform |
| **Phase 2A — Verify AWS-side managed-EFS inventory** | `verify_managed_efs_inventory` | AWS role/identity and live read-only EFS inventory check, reusing Phase 1's canonical comparator; required for both direct and MAIN entry |
| **Phase 2B — Corporate Terraform Apply** | `apply` | Delegates to `AbuDhabiCommercialBank/adcb-reusable-workflows/.github/workflows/aws-terraform-apply.yaml@main`; runs only when both Phase 2A jobs succeed |

The Phase 2A Python service layer is `automation/phases/phase2/phase2_prerequisites.py`. It does not reimplement environment parsing, IAM generation or the EFS comparison logic; it calls the existing canonical tools and records non-secret runner-local control state.

### 3.3 Job output contract

`validate_environment_config` publishes:
- `aws_region` — derived exclusively from `envs/<environment>/environment.yaml`.
- `terraform_governance_override` — strict validated boolean value.
- `terraform_governance_override_reason` — required if override=true, empty when override=false.

The sub-workflow maps these to the **actual supported corporate reusable workflow input names** `region`, `override_noncompliance` and `override_reason`; it does **not** invent a custom alternate approval mechanism. `terraform_version` defaults to `1.7.2` in the sub-workflow, while the Terraform root itself requires `>=1.5.0`.

### 3.4 Governance nuance: MAIN versus standalone

The **Phase 2 standalone** `workflow_dispatch` currently defaults `terraform_governance_override: false` and an empty reason. But the **MAIN** workflow currently defaults its separate break-glass override input to `true`. Phase 2 independently validates received values, yet it is not safe to claim every MAIN invocation is non-override by default. This discrepancy remains tracked as **GOV-01** and requires an approved implementation correction.

### 3.5 Corporate run evidence

**[SCREENSHOT PLACEHOLDER — MAIN #92 Phase 2 success, corporate Terraform job log, plan/apply summary, approval/exception, environment, Terraform state backend identity (redacted).]**

A green MAIN workflow is supportive integration evidence. It is **not** a substitute for inspecting the Terraform plan's exact resource actions and ensuring that protected existing state/secret objects were not replaced.

---

## 4. Canonical configuration and Terraform state

### 4.1 One source of environment identity

The environment source is `envs/dev/environment.yaml`, read in Terraform by `envs/dev/environment.tf` through `yamldecode(file(...))` and by Python via `automation/goldengate-environment.py`. Do not independently paste EKS region, account, OIDC, role or certificate identifiers into child modules.

**Configuration classs explained**

- **Region, workload/build account** — AWS provider, target role expectations and module identity
- **Cluster name, ARN, OIDC issuer** — EKS data-source check and generated IRSA trust policies
- **Namespace/service-account roles** — IAM trust/permission policies and later Kubernetes workloads
- **Shared DNS, ALB group, ACM certificate** — Used by workflow/Helm layers; not separate ALB construction in Terraform
- **KMS and Secrets Manager references** — Approved secret identities and relevant permission policy contracts
- **Shared EFS SG description** — Read-only lookup of existing infrastructure security group
- **Governance/business tags** — Applied to app-owned modules/resources according to corporate tagging schema


### 4.2 Terraform root and backend

`envs/dev/main.tf` declares:
- AWS provider version **`5.91.0`**.
- Terraform **`required_version >=1.5.0`**.
- An **`s3` backend** with empty inline backend configuration, implying its actual bucket/key/lock settings are supplied by the corporate workflow/environment.
- Provider region derived from the canonical environment locals.

**Important:** We must not invent the state bucket, key prefix, state lock configuration or backend encryption and access controls. Attach the approved corporate reusable workflow/backend configuration as evidence. Never run an independent local apply against a guessed state backend.

### 4.3 Existing EKS/OIDC data-source checks

`envs/dev/environment.tf` uses **`data.aws_eks_cluster.target`** and **`data.aws_iam_openid_connect_provider.target`**, then a `terraform_data.gg_environment_contract` precondition to check:
- EKS cluster exists and is **ACTIVE**.
- Live cluster name/ARN matches the canonical environment.
- OIDC issuer format and exact live issuer match the canonical value.
- Discovered OIDC provider URL matches the derived host/path.

This prevents stale IAM trust policies after EKS replacement using the same cluster name but a new OIDC issuer. The root **does not create or modify** the EKS cluster/OIDC provider.

### 4.4 Environment/IAM drift remediation

If the platform recreates the EKS cluster, the platform and application teams must reconcile the new live OIDC issuer, canonical `environment.yaml` and deterministically generated IAM policy JSON through change control **before Terraform apply**. The safe checks are:

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check
```

These are repository validations, not substitutes for the live EKS data-source plan checks.

---

## 5. Network and EKS dependencies

### 5.1 Approved connectivity classes

| Connection | Required dependency | Owner / validation |
| --- | --- | --- |
| Approved operator → Argo CD / GoldenGate / monitor | Enterprise VDR/private access, DNS, internal ALB HTTPS ingress | Network/platform and Phase 3–6 application teams |
| EKS node → Engineering ECR | Cross-account repository permissions and approved private networking/endpoints | Platform + Engineering artifact team |
| GoldenGate runtime → PostgreSQL / SQL Server / Oracle endpoints | Private database port routes, firewall and DNS | Network + DBA; PostgreSQL→SQL Server path functionally verified |
| EKS node/pod → EFS | Mount target reachability, shared EFS SG, NFS/TLS | Cloud Platform + EFS CSI |
| CSI → Secrets Manager/KMS | IAM/IRSA and AWS API endpoint reachability | Security/platform |
| Fluent Bit/monitor → CloudWatch and DynamoDB | Role permissions and AWS API network reachability | Platform/operations |
| GitHub CodeBuild runner → workload AWS APIs / EKS | Assumed cross-account role and EKS access | Corporate runner/platform |

The manager's diagram includes Direct Connect, Transit Gateway, firewall, cross-account DNS and central network. **Those elements are architecture context, not Terraform resources created here**. Actual subnet IDs, routed CIDRs, VPC endpoint ownership, DNS forwarding, DNS zone associations and on-prem firewall rule IDs require confirmation from the authoritative platform/network repositories.

### 5.2 Cluster and node groups

The manager's success criteria include a successful EKS cluster, managed node groups, networking and access controls. This Phase 2 page can confirm the application **consumes** an existing private EKS cluster; it cannot claim to have created the control plane or managed node groups. Their node group sizing, instance types, availability-zone placement, autoscaling limits and cluster add-on versions require separately verified platform evidence.

### 5.3 Ingress ownership

The internal ALB appears after Kubernetes Ingress reconciliation. Argo CD provides the bootstrap/standalone ingress anchor; subsequent GoldenGate/monitor applications join an approved shared ALB group where configured. No independent `aws_lb` or `aws_lb_listener` resource was identified in this application root. That distinction matters when troubleshooting Terraform changes versus load-balancer-controller failures.

**[SCREENSHOT PLACEHOLDER — private EKS name/status, node groups and OIDC, central routing approval, service endpoints, EFS SG and ALB target health. Do not expose network secrets.]**

---

## 6. IAM, OIDC and IRSA

![IAM roles and GoldenGate service integration](https://drive.google.com/thumbnail?id=1HteocSS7C5ngncmy5wGGCmgxrHQYevCI&sz=w1700)

*Figure 3 — IAM role modules are separated by privilege boundary, with their downstream consumers in later application phases. Arrows are permission relationships, not proof of live API transactions.*

### 6.1 Terraform IAM role inventory

`envs/dev/iam.tf` declares six corporate IAM role module instances using approved module `aws-tf-module-iam-role` at `v2.0.0`.

| Role/module logical name | Consumer | Intended permissions |
| --- | --- | --- |
| `goldengate_eks_deploy_role_dev` | Corporate GitHub Actions / CodeBuild runner | Cross-account EKS and appropriate deployment prerequisite operations |
| `goldengate_secrets_read_role_dev` | Shared `gg-runtime-sa` on GoldenGate pods | Read approved Secrets Manager values, KMS decrypt; **no monitor DynamoDB/CloudWatch grants** |
| `goldengate_monitor_read_role_dev` | `gg-monitor` service account | Approved secrets, DynamoDB read/write, `GoldenGate/Pipelines` metrics |
| `goldengate_argocd_ecr_read_role_dev` | Argo CD ECR-token-refresh CronJob | Read private ECR Helm OCI chart repository credentials |
| `goldengate_platform_logging_role_dev` | `gg-fluent-bit` | Restricted CloudWatch Logs write to pre-created runtime/monitor log groups |
| `goldengate_cloudwatch_metrics_role_dev` | CloudWatch agent / observability | Container Insights metrics publication and approved performance-log destination |

The implementation keeps role policy folders under `envs/dev/policies/` with a canonical generator in `automation/goldengate-environment.py`. Generation is deterministic and `--check` detects drift. IRSA OIDC trust conditions are derived from the exact current cluster issuer and intended service-account subject(s); the monitor, platform logging and CloudWatch agent must not share the GoldenGate runtime's broader identity.

### 6.2 Separation-of-duties rationale

GoldenGate runtime application code should not write monitor state, CloudWatch alarms or infrastructure. The monitor should not reconfigure an Extract/Replicat. The image-pull and chart-auth paths must not become an excuse to grant broad IAM rights to runtime pods. KMS decrypt privilege is limited to the corresponding approved secret paths and customer-managed-key policy requirements, where applicable.

### 6.3 Required security evidence

**[SCREENSHOT PLACEHOLDER — role names/subject bindings (redacted), IAM policy review, EKS OIDC association, `gg-runtime-sa`/monitor/Fluent Bit/agent role annotations and successful permitted/denied access checks.]**

Do not assert a completed IAM penetration test or least-privilege certification merely because module files are present.

---

## 7. ECR and image/Helm artifact prerequisites

### 7.1 Engineering account registry

The application environment contract identifies the approved **Engineering/account registry**. GoldenGate engine images are imported from the authorized Oracle Container Registry through the separate `91-ops-ecr-image-sync.yaml` operational workflow and made available in private ECR. Charts are packaged as OCI artifacts and published/consumed through the deployment/GitOps workflows. The ECR repositories and their cross-account policies belong to the broader Engineering artifact supply chain—not a resource creation block in the Phase 2 application Terraform root.

### 7.2 Distinct access mechanisms

| Consumer | Artifact | Mechanism |
| --- | --- | --- |
| Vendor image sync workflow | Oracle GoldenGate container image | Approved import/push to Engineering ECR |
| EKS worker/node image pull | GoldenGate and platform container images | ECR repository and node/cluster pull permissions |
| Argo CD OCI token refresh | Versioned Helm OCI charts | Dedicated IRSA role, token refresh and repository Secret lifecycle |
| GitHub Actions deployment | Resolved OCI chart/image references | Canonical runtime metadata and workflow-controlled publication |

The build and artifact pages must retain **image digest, version, scan evidence, licensing and source provenance**. An existing ECR repository alone does not prove that a given image was scanned or approved.

### 7.3 Configuration contract

Runtime descriptors declare an environment-neutral `runtime.image.repositoryName` and version tag; the complete image registry path is derived from the canonical environment. Do not hardcode repository URI/account number in individual runtime values. GoldenGate images verified in current runtime descriptors use tag `23.26.3.0.6`; an additional DAA/Kafka example in the manager diagram is **not a validated deployed POC runtime**.

---

## 8. Persistent Amazon EFS

### 8.1 Managed EFS scope

`envs/dev/efs.tf` uses the corporate `aws-tf-module-efs` module `v1.0.0` with one module instance **per expected managed-mode runtime**. It sets `performance_mode = generalPurpose` and passes `throughput_mode = enhanced`; module code maps that approved input to the underlying AWS throughput behavior. The module owns the **filesystem and mount targets**, not EFS CSI access points.

The SG is a **read-only lookup** by canonical description. The deployment model creates deterministic `<environment>-<runtime>-efs` creation tokens and tags each filesystem for `ManagedBy`, `GoldenGateDeploymentId`, `GoldenGateStorage=u02`, and environment.

### 8.2 EFS runtime data contract

| Layer | Owner | Effect |
| --- | --- | --- |
| Managed EFS filesystem + mount targets | Terraform Phase 2 | Durable storage resource for one runtime |
| Shared EFS network SG | Existing platform infrastructure | NFS 2049 reachability; read-only Terraform lookup |
| EFS CSI access points | EFS CSI/Kubernetes | Mount identity/path for runtime PVC |
| StorageClass/PVC | Runtime Helm/Phase 5 | `/u02` mounted in container; `Retain` storage policy where configured |
| `/u03` scratch | Pod `emptyDir` | Ephemeral; cannot preserve CDC state |

The EFS lifecycle is **separate from whether a runtime is enabled**. A disabled descriptor remains part of the managed-EFS expected inventory. The `goldengate_managed_efs_decommission_ids` set is empty and a Terraform precondition explicitly rejects nonempty decommission attempts until a separately approved safe process exists.

### 8.3 Defense in depth

- Phase 1 protects deletion and storage-mode changes and checks live ownership.
- Phase 2's standalone workflow **repeats the live EFS inventory gate** so directly invoking Phase 2 does not bypass it.
- Terraform EFS module scopes existing filesystem identity to the deterministic token/tags and rejects unsafe decommission shape.
- Replacement and access-point cleanup require special one-time authorization and preconditions; they are **not normal operation**.

**Important:** `Retain` and an intact EFS filesystem are not a backup. Trail/checkpoint restoration after corruption, accidental deletion, replatforming or node loss remains a separate formal test.

### 8.4 EFS evidence

**[SCREENSHOT PLACEHOLDER — per-runtime EFS filesystem inventory, ownership tags, EFS mount targets/AZs, SG association, CSI access points/PVC, mount readiness, TLS and authorized backup/restore configuration.]**

Do not disclose filesystem IDs unless approved for the internal appendix.

---

## 9. AWS Secrets Manager and PKI

### 9.1 Provisioned secret resource classes

`envs/dev/secret.tf` uses corporate module `aws-tf-module-secrets-manager` `v2.0.2` in **`safety_mode = protected`** for:

1. **Shared TLS certificate secret** for the GoldenGate internal wildcard certificate/key/CA chain.
2. **Source administrator secret** for source runtime GoldenGate administration.
3. **Target administrator secret** for target runtime GoldenGate administration.

The files identify resource names and metadata; they do not populate approved secret payloads. KMS/secret-specific controls must be verified through the module and AWS configuration before production acceptance.

### 9.2 Secret state migration warning

The checked `secret.tf` contains an explicit warning: **Terraform module labels were renamed. Running apply before reconciling prior state address mappings can destroy/recreate existing live Secrets Manager objects**. This is a critical platform safeguard. The approved infrastructure owner must reconcile the Terraform state using the correct corporate-controlled import/state-move procedure and review plan output for replacement actions. Do **not** blindly execute `terraform apply` or `state rm` as a documentation exercise.

The module currently uses `recovery_window_in_days = 0` together with protected mode. Review the effective corporate module's behavior, secret deletion policy and regulatory recovery requirements; do not assume the protection mode alone establishes a tested recovery window.

### 9.3 Runtime consumption and CA trust

The secret identities feed later Secrets Store CSI `SecretProviderClass` mounts. Runtime identity and CA registration are handled in Phase 5; approved `ADCB_ROOTCA` and `ADCB_SUBCA01` trustpoints were demonstrated across four GoldenGate runtimes.

**Distinct boundary:** Phase 2 establishes the secret resource and access prerequisite; Phase 5 proves truststore import. PostgreSQL database server verification is a separate active credential-alias configuration, not automatically proven by installing a CA bundle or registering GoldenGate management CAs.

**[SCREENSHOT PLACEHOLDER — protected secret resource metadata and tags only, CSI role policy, bank PKI certificate metadata without private key, state migration review and rotation/restore policy.]**

---

## 10. DynamoDB monitoring-state tables

### 10.1 Terraform-managed table inventory

`envs/dev/dynamodb.tf` calls the corporate `aws-tf-module-dynamodb` `v1.2.0` three times:

| Table | Key schema / mode | Actual role and readiness |
| --- | --- | --- |
| **`gg-eks-pipeline`** | Partition `pipeline` (S), sort `recordType` (S); PAY_PER_REQUEST, TTL enabled | Active monitor CONFIG/LEASE/STATE substrate; seeded CONFIG rows disabled by default |
| **`gg-alerts`** | Partition `alert_id` (S); PAY_PER_REQUEST, TTL disabled | Routing policy placeholder; GLOBAL seed currently `enabled=false`; no proof of running `gg-alerter` |
| **`gg-metrics-history`** | Partition `deployment_name` (S), sort `timestamp` (N); PAY_PER_REQUEST, TTL enabled | Prepared future metrics-history store; no seed/writer implemented in current POC |

The current file passes `custom_kms_key_arn = null` for **all three tables**. That means this root does **not** configure a dedicated customer-managed DynamoDB key through these module calls. AWS at-rest encryption may still exist via AWS-managed/default behavior; the actual configuration and banking CMK requirement must be checked. The existence of a `kms.monitorDynamoDbKeyArn` field elsewhere in canonical config does **not** mean `dynamodb.tf` passes that key to the module.

### 10.2 Initial CONFIG policy and ownership

Each enabled runtime gets a Terraform-owned `CONFIG` item with initial controls; the monitor later manages live LEASE and STATE records. The seeded CONFIG includes:

| Field | Seed value / meaning |
| --- | --- |
| `alertsEnabled` | `false` |
| `metricsEnabled` | `false` |
| `credSyncEnabled` | `false` |
| `autoStartEnabled` | `false` |
| `autoRestartMaxRetries` | `0` |
| `trailRetentionHours` | `48` (configuration field, **not proof of enforced trail cleanup**) |
| `checkIntervalSeconds` | `60` |
| `startupGraceSeconds` | `300` |
| Default lag threshold mode | `alert` with `lagThresholdSeconds=300` |
| `failoverEnabled` | `false` |

`aws_dynamodb_table_item.pipeline_config` uses `lifecycle { ignore_changes = [item] }` to preserve operator tuning after initial creation; it is incorrect to assume every Terraform run overwrites live CONFIG toggles. The monitor portal may show a different configured threshold (for example 30 seconds) after manual tuning; do not infer that Terraform's 300-second seed is the current live threshold.

### 10.3 Monitoring versus alerting responsibilities

The passive monitor reads GoldenGate services/processes and persists/reads its configured state. A DynamoDB table named `gg-alerts` is **not itself an alert processor** and does not prove email/SNS events. Similarly, future history storage does not establish a current 100-day audit writer. The manager's conceptual `gg-alerter` routing system is **not validated as deployed**.

**[SCREENSHOT PLACEHOLDER — three table names/key schemas, sanitized CONFIG defaults, monitor LEASE/STATE health, encryption/backup/PITR settings, evidence that notifications remain disabled or of later activated tests.]**

---

## 11. CloudWatch resource foundations

### 11.1 Log groups and their owners

`envs/dev/cloudwatch_logs.tf` declares:
- A **GoldenGate runtime container log** group.
- A **shared monitor container log** group.

`envs/dev/cloudwatch_observability.tf` adds a pre-created **Container Insights performance log** group. These are application Terraform prerequisites for later Fluent Bit and CloudWatch agent installation. The platform logging role intentionally does **not** have `logs:CreateLogGroup`; groups must exist ahead of log shipping.

### 11.2 Retention and encryption

Both runtime and monitor log groups default to **30 days** via `goldengate_log_retention_days`; the Container Insights performance group also defaults to **30 days** via `goldengate_container_insights_retention_days`. Their current Terraform declarations specify **no `kms_key_id`**. Do not claim CMK encryption or unlimited audit retention. Confirm actual log-group KMS and retention configuration against ADCB policy, and obtain approval/remediation where required.

### 11.3 Fleet CloudWatch dashboard

`envs/dev/cloudwatch_dashboard.tf` defines a `GoldenGate/Pipelines` fleet overview with canonical inventory-based deployment labels and widgets for `DeploymentDown`, `LagBreached`, `AbendFailure`, `HeartbeatAgeSeconds` and critical-service state, plus Logs Insights queries. A dashboard declaration is **not proof that the custom monitor is publishing datapoints**.

The same dashboard file includes text claiming Extract/Replicat processes are not configured yet; this is **stale relative to the completed 05-Nov CDC tests**. The document records the real replication proof, but the stale widget text requires a separate approved implementation PR.

### 11.4 Layered observability is intentional

- **Phase 2:** IAM, CloudWatch log destinations and dashboard definition.
- **Phase 4:** Fluent Bit DaemonSet, CloudWatch Observability chart.
- **Phase 6:** passive monitor and optional gated custom GoldenGate metrics.
- **Future work:** active alert route delivery, receiver process inventory, lag mode classification, full log ingestion/metric verification, GoldenGate `/u02` application file-log forwarding.

**[SCREENSHOT PLACEHOLDER — CloudWatch log group list/retention, dashboard overview, real Logs Insights messages and custom metric datapoints, agent permissions. Mark actual active/inactive widgets accurately.]**

---

## 12. Security, governance and deployment safety

### 12.1 Guardrail matrix

| Guard | Mechanism | Prevents |
| --- | --- | --- |
| Wrong environment/region | Canonical environment parser and region output | Cross-region accidental Terraform operations |
| Stale EKS/OIDC | Live data sources and preconditions | Applying IRSA policies for the wrong cluster identity |
| Unauthorized IAM drift | Deterministic IAM policy render/check | Hidden privilege changes in generated JSON |
| Missing/foreign EFS | Phase 1 and Phase 2 managed-EFS inventory guards | Unsafe replacement, duplicate identity and orphan drift |
| Runtime deletion ≠ storage deletion | Managed EFS decommission prohibition | Losing retained `/u02` process/trail state |
| Secret state-address drift | Explicit warning in `secret.tf` and corporate state review | Destroy/recreate of protected live secrets |
| Terraform governance | Input validation and corporate reusable workflow | Silent override without reason; **default issue still open** |
| No accidental local backend | S3 backend externally provided by corporate workflow | Using guessed Terraform state or unreviewed apply |
| Least-privilege service identities | Dedicated IAM/IRSA roles and policy folders | Broad runtime/monitor/logging role reuse |
| Disabled alert/automation seeds | DynamoDB CONFIG booleans false by default | Interpreting planned automation as operational |

### 12.2 Current governance mismatch

**GOV-01 remains a review priority:** MAIN workflow defaults `terraform_governance_override=true`, while the standalone Phase 2 sub-workflow defaults false. The corporate MAIN deployment run #92 included the override flag. The page **does not treat the override as a recommended default**. Fixing it is a separate, approved code change; it was not modified during documentation creation.

### 12.3 Sensitive operations prohibited as undocumented “repairs”

Do not destroy or reinitialize EFS, delete CSI access points, remove managed IAM roles/secret addresses from Terraform state, recreate protected secrets, change the S3 backend or alter published Helm/GoldenGate runtime state just to make Phase 2 pass. State changes and migrations need an approved plan, backups where relevant and explicit ownership.

### 12.4 Requirements that cannot be proven by Terraform declarations alone

Actual VPC private endpoint behavior, EFS backup policy, DynamoDB PITR, KMS compliance, image scanning, CloudWatch ingestion, SNS email delivery, license compliance and full organization policy approvals require AWS-state and/or corporate workflow evidence. The manager proposal sets the targets; code alone does not prove every target is achieved.

---

## 13. Operational validation and evidence

### 13.1 Safe repository checks

The following commands are **read-only validation** against a reviewed repository checkout and do not start a Terraform apply:

```bash
python3 automation/goldengate-environment.py --environment dev validate
python3 automation/goldengate-environment.py --environment dev render-iam-policies --check
python3 automation/goldengate-deployment-model.py --environment dev validate
python3 automation/goldengate-deployment-model.py --environment dev managed-efs-inventory
```

These commands confirm the expected model and output, **not** that EFS/Secrets/CloudWatch resources exist in AWS. For cloud confirmation, use the approved GitHub Phase 2 workflow and restricted role-based console/approved read-only inspection.

### 13.2 Acceptance checklist

| Item | Expected evidence | Current assessment |
| --- | --- | --- |
| Correct workload/environment | Canonical environment, AWS account/region, EKS/OIDC matched | Implemented; detailed corporate evidence pending |
| Phase 2A repository contract | Python/schema/IAM/region/governance summary passes | Implemented; MAIN run supports orchestration pass |
| EFS inventory pre-apply gate | Explicit second Phase 2A pass, correct runtime identities | Implemented; isolated evidence pending |
| Corporate Terraform execution | Approved reusable workflow log, change plan and run reference | MAIN #92 successful; attach detailed plan |
| IAM role modules | Six intended identities/IRSA trust policies in target account | Declared; approved IAM audit pending |
| Secrets Manager objects | TLS/source/target protected objects retained; no destructive replacement | Declared; live state/secret rotation audit pending |
| EFS per-runtime persistence | File systems/tags/mounts, PVC access and retained `/u02` | Deployed runtimes support presence; formal recovery test pending |
| DynamoDB application tables | Three tables, keys, CONFIG seed and live monitor state | Declared; monitor operational proof; detailed AWS evidence pending |
| CloudWatch Logs | Runtime/monitor/performance groups, retention/encryption policy | Declared; ingestion and bank CMK policy verification pending |
| Fleet dashboard | Dashboard exists and actual metrics have appropriate datapoints | Terraform-defined; current publishing evidence pending |
| Cross-account ECR access | Runtime image pulls and OCI chart token sync | Successful runtime deployments; scan/provenance proof pending |
| No unapproved EKS/VPC creation | Terraform plan shows data sources, not cluster/network creation | Source-backed; corporate plan review pending |

### 13.3 Evidence capture register

**[P2-01]** Corporate Phase 2A `validate_environment_config` summary and derived AWS region.  
**[P2-02]** `verify_managed_efs_inventory` pass and expected/actual sanitized EFS identity.  
**[P2-03]** Phase 2B reusable Terraform apply status, change approvals, exact corporate commit and plan actions (no secrets).  
**[P2-04]** EKS cluster/OIDC data-source validation; resource ownership map for VPC/EKS/ALB.  
**[P2-05]** IAM/IRSA six-role inventory, correct Kubernetes subjects, redacted access policy audit.  
**[P2-06]** EFS per-runtime filesystem, mount targets, tags, CSI access points and PVC states.  
**[P2-07]** Protected TLS/source/target secret metadata, state-address safety and policy-reviewed recovery settings.  
**[P2-08]** Three DynamoDB tables, monitor CONFIG/LEASE/STATE and seeded alert-disabled configuration.  
**[P2-09]** CloudWatch runtime/monitor/performance groups, 30-day defaults and actual KMS compliance decision.  
**[P2-10]** Dashboard existence, relevant process metric datapoints and later alert routing test.  
**[P2-11]** Approved private ECR artifact list with version/digest, image scan and cross-account permission evidence.

Attach originals only to approved bank-controlled locations. Publish redacted images in Confluence where classification requires.

---

## 14. Troubleshooting and safe rollback boundaries

| Symptom | First checks | Safe next action |
| --- | --- | --- |
| Terraform fails to find EKS/OIDC | `environment.yaml`, data-source identity, current cluster issuer | Reconcile canonical contract and regenerate IAM policies under PR; no new cluster creation |
| Runner cannot assume workload role | Runner identity, trust policy, session permissions | Repair approved IAM trust; do not paste/commit access keys |
| EFS SG lookup fails | Shared SG description/network owner | Verify existing SG ownership and discoverability; don't create duplicate SG ad hoc |
| Managed EFS inventory fails | Tag/token mismatch, orphan, duplicate runtime ID | Reconcile live AWS + canonical descriptor + Terraform state; **do not delete state** |
| Terraform proposes replacement of EFS | Changed creation token or resource address | Stop apply and investigate, require explicitly approved storage migration |
| Terraform proposes protected secret recreation | Module label changed or state mapping drift | Stop, review module address migration/import with owner; never force |
| DynamoDB table/config problem | Table key schema, permissions, monitor state ownership | Inspect schema and Terraform/monitor contract; don't manually wipe LEASE/STATE |
| Logs absent despite log group | Fluent Bit phase, pod selection, IRSA, network path | Validate Phase 4 DaemonSet and CloudWatch API; Phase 2 only creates prerequisites |
| CloudWatch metrics dashboard empty | Metric publishing disabled/seeded false or no process datapoints | Check current monitor CONFIG and Phase 6 publisher; missing data is not healthy zero |
| ECR image or chart inaccessible | Engineering repo policy, node pull role, Argo OCI token sync | Distinguish image pull from chart repository auth |
| Override used unexpectedly | MAIN default=true and propagated input | Treat as governance finding; correct through approved workflow change |

### 14.1 What “rollback” means here

Phase 2 Terraform resources include secrets, durable EFS and monitor state tables. A normal `terraform destroy` is **not** a safe application rollback. Subsequent application-level rollback should preserve the underlying secrets, GoldenGate `/u02`, DynamoDB operational state and the approved Terraform backend. Formal restore/recovery processes must be designed and exercised before production acceptance.

---

## 15. Manager requirements traceability

The manager's POC report requests EKS infrastructure, namespace/access design, private networking, image strategy, secrets management, logging, metrics, backup/rollback and functional CDC. The Phase 2 implementation responds to the **application prerequisite** portion of those requirements.

| Manager requirement | Phase 2 contribution | Proven vs pending |
| --- | --- | --- |
| EKS cluster, node groups, VPC, network | Consumes live platform EKS/OIDC and existing shared network dependencies | Existing environment consumed; creation/sizing owned elsewhere |
| Image governance / ECR | IAM/registry cross-account prerequisite model | ECR artifact import and scanning not a Phase 2 root resource; supply chain evidence pending |
| IAM, RBAC/service accounts | Six IAM roles and IRSA trust under Terraform; Kubernetes accounts later | Source-backed; end-to-end least-privilege review pending |
| Private DB access | Approved network/application identity dependencies | PostgreSQL→SQL Server functional CDC proven; detailed route sign-off pending |
| GoldenGate persistent state | One managed EFS per eligible runtime and protection guards | EFS deployed in POC pattern; backup/failover rehearsal pending |
| Secrets / TLS / certificates | Protected Secrets Manager objects and role grants | Later CA trustpoint registration validated; active alias TLS hardening pending |
| Centralized logs and dashboards | Log groups, CloudWatch dashboard, agent/Fluent Bit IAM | Defined; real ingestion/metric proof should be attached |
| Alert notifications | `gg-alerts` table and disabled GLOBAL seed | Not an implemented delivery system; pending |
| Operational monitoring | `gg-eks-pipeline` config/state substrate | Passive monitor visible; Receiver Path inventory enhancement pending |
| Recovery and rollback | State-preserving Terraform safety and explicit no-decommission | Formal restore/rollback test pending |
| Handover and production readiness | Resource ownership, audit evidence, risks and operator runbook | This document draft; stakeholder sign-off pending |

### 15.1 Deviations from reference diagrams

The manager's network diagram is a **design context**: central network, Engineering account and workload account remain useful architectural boundaries, but are not entirely provisioned by this Terraform root. The manager's pod drawing includes a utility sidecar and Fluent Bit sidecars; the real runtime chart uses one GoldenGate main container with initialization, and a shared Fluent Bit DaemonSet in the platform. A conceptual `gg-alerter`, Kafka/DAA pathway, or SNS event line is not treated as deployed solely because it appears in the reference artwork.

---

## 16. Open risks, diagrams and source references

### 16.1 Priority risks / follow-ups

| ID | Finding | Required decision |
| --- | --- | --- |
| **GOV-01** | MAIN override defaults true; Phase 2 standalone override defaults false | Corporate repo comparison; make normal path false-by-default through approved PR |
| **SEC-04** | Secrets module state address renaming can cause protected object replacement | Approved Terraform state reconciliation; retain live secrets |
| **SEC-05** | `recovery_window_in_days=0` in protected secret module calls | Confirm effective deletion protection, compliance and tested recovery |
| **ENC-01** | DynamoDB modules pass `custom_kms_key_arn=null`; log groups lack `kms_key_id` | Security sign-off on effective at-rest encryption vs bank CMK requirement |
| **OBS-01** | CloudWatch dashboard defined, some widget text stale and metric publication gated | Update text/queries and validate actual metrics under approved code change |
| **ALERT-01** | `gg-alerts` and history table exist, but notifications/history writer not proven | Implement separate alerter/history flow and capture end-to-end proof |
| **EFS-01** | Formal EFS backup/restore, AP and node failover behavior not validated | Approved non-destructive recovery test plan |
| **ART-01** | ECR image scan, provenance, licensing and digest evidence missing from document | Add corporate artifacts and approvals |
| **NET-01** | Network/cluster resource creation lies outside the application repo | Attach platform ownership and network-reviewed diagram |
| **TF-01** | Corporate backend details and complete resource plan not attached | Record approved backend, state lock, plan/apply evidence |
| **DOC-01** | Reviewers, actual Confluence page IDs and classifications not assigned | Obtain approved publication metadata and attachments |

### 16.2 Diagram register

| Diagram | Repository image | Description |
| --- | --- | --- |
| Figure 1 | [`diagram-m-phase2-resource-ownership.svg`](assets/diagrams/diagram-m-phase2-resource-ownership.svg) | Inherited AWS landing-zone versus application-owned Terraform resources |
| Figure 2 | [`diagram-n-phase2-terraform-control.svg`](assets/diagrams/diagram-n-phase2-terraform-control.svg) | MAIN/standalone entry, two Phase 2A validations, corporate Terraform apply |
| Figure 3 | [`diagram-o-phase2-iam-data.svg`](assets/diagrams/diagram-o-phase2-iam-data.svg) | Six IAM/IRSA roles and AWS service dependencies |

All diagrams are repository-hosted SVG images displayed inline in Markdown. They use the established professional white, dark navy and muted teal theme, and can be exported to Confluence-safe PNG after architecture review.

### 16.3 Implementation source index

**Source files explained**

- **`.github/workflows/00-main-goldengate-orchestrator.yaml`** — Phase 2 entry/dependencies and governance input forwarding
- **`.github/workflows/10-sub-iam-secrets.yaml`** — Phase 2A checks and Phase 2B corporate reusable Terraform apply
- **`automation/phases/phase2/phase2_prerequisites.py`** — Phase 2 environment/IAM/region/governance and second EFS gate
- **`automation/goldengate-environment.py`** — Canonical environment parsing and IAM render/check
- **`envs/dev/environment.yaml`, `envs/dev/environment.tf`** — Canonical environment and Terraform live EKS/OIDC data sources
- **`envs/dev/main.tf`** — Provider version, S3 state backend, Terraform version contract
- **`envs/dev/iam.tf`, `envs/dev/policies/`** — Six corporate IAM role modules and generated policy documents
- **`envs/dev/efs.tf`, `envs/dev/goldengate_inventory.tf`** — Managed EFS, deterministic runtime identities and no-decommission contract
- **`envs/dev/secret.tf`** — Protected TLS/source/target admin Secrets Manager objects
- **`envs/dev/dynamodb.tf`** — `gg-eks-pipeline`, `gg-alerts`, `gg-metrics-history`, seed items
- **`envs/dev/cloudwatch_logs.tf`** — Runtime and monitor CloudWatch Logs groups
- **`envs/dev/cloudwatch_observability.tf`** — Container Insights performance log group
- **`envs/dev/cloudwatch_dashboard.tf`** — Canonical registry-driven GoldenGate CloudWatch overview


### 16.4 Related pages

- [00 — Oracle GoldenGate on EKS Main Overview](00-overview.md)
- [01 — Detailed Solution Architecture](01-executive-architecture.md)
- [02 — Phase 1 Deployment Model & Validation](02-phase1-deployment-model.md)
- [04 — Phase 3 Argo CD & GitOps](04-phase3-argocd-gitops.md) 
- [05 — Phase 4 Platform, Security & Observability](05-phase4-platform-observability.md) 
- [06 — Phase 5 GoldenGate Runtime Deployment](06-phase5-runtime-deployment.md) 
- [07 — Phase 6 Monitoring & Final Acceptance](07-phase6-monitor-acceptance.md) 
- [08 — PostgreSQL to SQL Server CDC Validation](08-pg-to-mssql-replication.md) 
- [09 — Operations, Troubleshooting & Recovery](09-operations-troubleshooting-recovery.md) 
- [10 — POC Results & Production Readiness](10-poc-results-production-readiness.md) 

**[CONFLUENCE PAGE-LINK PLACEHOLDER]** Replace relative Markdown links with approved internal Confluence links after publication.

### 16.5 Change log and review requirements

| Version | Date | Change summary | Review |
| --- | --- | --- | --- |
| 1.0 | 05-Nov-2026 | Comprehensive Phase 2 Terraform/prerequisites baseline; three architecture diagrams; accurate AWS account/resource ownership; IAM, EFS, ECR, secrets, DynamoDB and CloudWatch implementation; governance/validation/requirements crosswalk | Engineering draft, pending bank architecture/security/operations approval |
| 1.1 | 05-Nov-2026 | Added plain-English definition of canonical configuration and runtime identity, examples, terminology table and live-state qualification | Engineering clarification, pending bank review |

**Required reviewers:** cloud infrastructure/Terraform owner, EKS/landing-zone team, network/shared services, InfoSec/PKI, GoldenGate DBA, monitoring/operations and project technical owner.

---

*This page is source-controlled documentation of the reviewed implementation. A new Terraform commit, approved corporate workflow change, new EFS/DynamoDB/CloudWatch behavior or completed recovery/alert test requires updating the baseline SHA, diagram and acceptance matrix before final publication.*


*Publication QA (06-Nov-2026): Improved reader navigation and replaced selected reference tables with concise explanatory lists. Technical runtime acceptance and bank approvals remain governed by the cited source and evidence records.*
