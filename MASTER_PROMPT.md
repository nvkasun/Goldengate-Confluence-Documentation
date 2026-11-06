# MASTER PROMPT — Oracle GoldenGate on AWS EKS Confluence Documentation

**Version:** 1.0 | **Baseline date:** 2026-11-05  
**Documentation repository:** `Internal GoldenGate Confluence Documentation` (PRIVATE)  
**Implementation reference:** `AbuDhabiCommercialBank/goldengate-eks-app` (source code; not the documentation repository)  
**Delivery target:** ADCB Confluence, structured parent page + child pages  
**Status:** Documentation planning approved; writing and review to proceed one page at a time.

---

## 1. Mission and working instructions

You are supporting a production-aligned **Oracle GoldenGate on Amazon EKS proof of concept**. Create an exceptional, technically precise, maintainable, bank-appropriate Confluence knowledge base covering **what was actually implemented, why it was designed that way, how it is deployed and operated, and what is demonstrably validated**. It must satisfy engineering, architecture, security, operations, DBA, and management audiences.

**Do not** merely reproduce the manager's reference implementation or 10-page POC proposal. Those are requirements/design-context references; the current implementation repository and live evidence are authoritative for the as-built design. Manager-provided reconstructed code is read-only reference material, never copied into our deliverable. Distinguish **proposed architecture** from **actual deployed architecture**.

The documentation must:
- Provide a persuasive yet factual executive overview, modern enterprise architecture diagrams, phased technical implementation, service/data/control flows, security controls, deployment guides, operations runbooks, evidence and acceptance matrices.
- Explain all six MAIN GitHub Actions phases and their constituent sub-workflows and Python components; refer to exact verified source paths and specific behaviors.
- Treat **completed/verified**, **implemented but not independently verified**, **planned/not implemented**, and **out of scope** as different categories; never call a code definition or proposed AWS diagram a working deployment without evidence.
- Be Confluence-native: readable headings, clean tables, internal links, modest status badges, source-code references, screenshots with meaningful captions, expandable detailed configuration, and a change log.
- Keep confidential data out: no private keys, passwords, tokens, sensitive account IDs, unrestricted IAM policy text, internal network secrets, or unapproved screenshots. Follow bank classification and publishing policies.
- Write **one page or a manageable coherent section at a time**, review it against current repository code and verified screenshots, then commit the source page under this private documentation repository. Never indiscriminately write/overwrite every page at once.
- Respect that ChatGPT's linked GitHub app may read/write this private documentation repo; do not commit changes without the user's request and appropriate confirmation of file paths/content. The implementation repo is a reference only, not a mutation target for this documentation task.
- Re-check implementation HEAD and relevant changes whenever documentation is revised; record the code commit/branch reviewed. Do not assume the reviewed code matches the revision actually deployed by a corporate workflow without run evidence.
- Maintain an evidence index and an open-issues ledger, with owner and date where known. Don't fabricate test results or resource metrics.

## 2. Purpose, context and manager expectations

**Main page title:** **Oracle GoldenGate on AWS EKS — Architecture, Automation & Implementation**  
**Subtitle:** Enterprise GoldenGate Modernization | AWS EKS Proof of Concept | ADCB

Existing/current-state reference diagram: Oracle GoldenGate **19c Classic** in on-prem ADCB INJIZAT PROD and ADCB DOZ DR, Oracle-to-Oracle replication, active/passive and ACFS-backed pattern. This is a **reference current-state** diagram, not an assertion that our POC replaced PROD.

Manager's POC requirements (uploaded `GoldenGate_EKS_POC_Extracted_Document.docx`) include:
- EKS cluster, node groups, networking and access.
- GoldenGate container image strategy, scanning and private ECR.
- GitHub Actions CI/CD and GitOps/Helm deployment.
- EFS persistence for trails, checkpoints and configuration.
- IAM/RBAC/IRSA, Secrets Manager and TLS.
- Centralized logs, metrics, monitoring and alerts.
- Working replication flows and comparison of source/target data.
- Recovery, failover, backup, rollback, operational runbooks and production-readiness assessment.
- **Synthetic POC data only; no customer or production data.**

Manager's diagram #2 (Oracle→Postgres demonstration) shows an **illustrative conceptual topology**, including utility and Fluent Bit *sidecars*. Our current real POC design **does not** use those runtime sidecars. Current architecture instead has:
- one GoldenGate main container per runtime; existing approved init mechanics as configured;
- shared platform **Fluent Bit DaemonSet** collecting selected container stdout/stderr logs;
- separate passive `gg-monitor` service, DynamoDB state and CloudWatch integration.
Explain this difference rather than silently duplicating outdated concepts.

Manager's diagram #3 is a target **proposal**; reconstruct an **as-built** diagram from actual repository and verified live state, clearly distinguishing Engineering/build account, central network services, workload EKS account, and on-premises connectivity.

## 3. Verified POC snapshot (2026-11-05)

**AWS Region:** eu-west-1; **EKS:** private `gg-poc-dev`; runtime namespace `goldengate-dev`. Exact resource IDs/network mappings belong in controlled technical appendices only if approved.

The six-phase corporate GitHub Actions MAIN workflow **run #92** completed successfully on 2026-11-05 with `action=deploy`, **environment-wide** selection and a governance override shown in its run title. The six phases appeared green in the supplied screenshot. Record one remaining annotation warning and note that the override was explicitly used; do not present override as a default or recommended normal operation. The screenshots alone do not prove every CloudWatch delivery path or recoverability acceptance test.

**Four active runtime descriptors** in `envs/dev/pipelines/`:
1. `repltest-pg-to-mssql-001`: `gg-postgresql-repltest-001` (source) → `gg-mssql-repltest-001` (target).
2. `repltest-ora-to-pg-002`: `gg-oracle-repltest-002` (source) → `gg-postgresql-repltest-002` (target).
These are live runtime deployments, **not** proof that both database replication pipelines are functionally validated.

GoldenGate runtime images: 23.26.3.0.6 for PostgreSQL/SQL Server/Oracle runtimes as previously reported; image repository/tag and digest must be sourced from current canonical values and successful workflow evidence. Separate DAA image/version may have a different tag. Imported Oracle images reside in the approved Engineering-account private ECR, with cross-account access and private pull controls. Validate current versions before documenting exact digests.

GoldenGate state:
- `/u02` persistent on EFS; must never be casually deleted, reset or replaced. `/u03` is ephemeral where applicable.
- Argo CD and Helm reconcile the runtime infrastructure; actual database replication configuration was performed manually through GoldenGate Administration for the POC.
- Canonical folder-driven runtime discovery, MAIN approvals, Validate/Deploy separation, and fail-closed ownership/storage guards are essential architectural decisions.
- Service Manager registration may differ from descriptor runtime ID on retained `/u02`; startup identity hooks resolve the registered name rather than rename the persisted deployment.

**Automated CA trustpoint registration** is integrated into Phase 5B. reviewed implementation; corporate deployed revision to confirm. The CA chain is delivered through AWS Secrets Manager → Secrets Store CSI → runtime mount; the bank-controlled managed secret is the approved POC trust source. No mandatory GitHub SHA pin variable. Registration validates CA chain, performs idempotent `truststore` import via GoldenGate REST API, verifies fingerprints against mounted certificates, fails closed on existing mismatches, respects TLS, and runs dynamically per applicable Deploy runtime. Both ADCB Root and Sub CA entries appeared in all four GoldenGate Service Manager UIs after the successful environment-wide workflow.

**Functionally verified CDC — PostgreSQL → SQL Server:**
- Source PostgreSQL DB `defaultdb`, schema `gg_poc`, table `replication_test`.
- Target SQL Server DB `goldengate_poc`, schema `gg_poc`, table `replication_test`.
- Source Extract `EPG001`, credential alias `PG_SOURCE_POC`, trail prefix `pa`.
- PostgreSQL publication `gg_poc_cdc_pub` added after Extract initially Abended due to `OGG-30582`; Extract params include `TRANLOGOPTIONS STREAMINGOPTIONS (publication_names="gg_poc_cdc_pub";)`. Existing logical slot preserved; no recreation/reset.
- Source Distribution Path and target Receiver Path `DP_PG_MSSQL_001`, over WSS; target remote trail prefix `ra`.
- Target Replicat `RMS001`, credential alias `MSSQL_DEST_POC`, checkpoint table `gg_poc.gg_checkpoint`.
- Extract and Replicat were running after the publication fix and manual startup.
- Synthetic row ID **1001**: PostgreSQL INSERT (`amount=1500.00`, `status=NEW`) appeared automatically on SQL Server; PostgreSQL UPDATE (`amount=2750.50`, `status=COMPLETED`) appeared on SQL Server; PostgreSQL DELETE yielded zero matching rows on both databases.
- GoldenGate `EPG001` and `RMS001` statistics each showed **1 INSERT, 1 UPDATE, 1 DELETE** with zero discards; Replicat also zero conflicts/ignores.
- Distribution statistics showed 3 table-level DML LCRs and 6 total LCRs sent (not six business transactions).
- Receiver path network statistics showed WSS transport, nonzero incoming bytes/messages and file writes to `ra`.
- Custom monitoring portal discovered source Extract/Distribution and target Replicat as RUNNING, source/target runtime UP/Fresh, critical services reachable. The monitor's lag display showed a zero-second lag with alert styling: **investigate/describe as unresolved UI/threshold semantics**, don't claim fully correct lag alert behavior.
- No claim that full node-reschedule recovery, backups/restore, throughput SLAs or alert delivery have been tested.

**Monitoring limitations/gaps:**
- `monitoring/monitor/collector.py` discovers `/services/v2/extracts`, `/services/v2/replicats`, `/services/v2/sources`; it currently does not incorporate Receiver Path inventory from `/services/v2/targets` as a separate process table row. It probes `targets` for receiver service reachability. Separate enhancement required.
- Custom monitoring portal has working passive process discovery. Alerts/notifications and some CloudWatch metrics activation remain staged or pending verification.
- Platform Fluent Bit DaemonSet tails **container stdout/stderr** for approved runtime and monitor namespaces and forwards to CloudWatch log groups; it does **not** presently tail `/u02` GoldenGate application file logs. Do not describe such file-log forwarding as implemented.
- CloudWatch Observability chart (upstream) is a separate EKS/container metrics layer; GoldenGate monitor's CloudWatch metrics gates are separate, with opt-in per-deployment config and global publication switch. Metrics definitions/dashboard Terraform do not alone prove publication or alarm delivery.
- DynamoDB `gg-eks-pipeline` used for monitor leader/state/config; `gg-metrics-history` reserved for future work. Alert config is seeded disabled; no proven end-to-end notification flow.

## 4. Main Confluence landing page — exact proposed structure

**Title:** Oracle GoldenGate on AWS EKS — Architecture, Automation & Implementation  
**Intro banner:** ADCB AWS EKS modernization POC, purpose and scope.  
**Metadata:** Document version, author/team, review status, last verified, source commit, environment, data classification.

Create these sections:
1. **Executive Summary** — why the POC, high-level result, non-production nature.
2. **POC Success Snapshot** — separate validated outcomes and outstanding acceptance.
3. **Background / Current-State Architecture** — GoldenGate 19c Classic reference and challenges.
4. **Target / As-Built Architecture** — trust boundaries, network ingress, EKS runtimes, ECR, EFS, IAM, CloudWatch, DynamoDB, Argo CD; annotate conceptual versus deployed.
5. **How the Solution Works** — build/pull/deploy/data plane/control plane/observability flows, with short illustrated summaries.
6. **Six-Phase Deployment Lifecycle** — each phase description plus link to technical page.
7. **Security, Networking and Governance** — VDR/private access, TLS, CSI secrets, IRSA, approval gates, RBAC, EFS protections.
8. **Logging, Monitoring and Metrics** — Fluent Bit vs Container Insights vs passive monitor, dashboards and alerts status.
9. **Replication Validation** — PostgreSQL→SQL Server pipeline with real evidence, link to CDC child page.
10. **Operational Readiness and Open Items** — known limitations, risk register and planned follow-up.
11. **Document Navigation** — links to each child page, evidence register, repo and change log.

The landing page must be concise enough to be navigable, but technical enough to explain the architecture. Keep detailed command-by-command work in child pages. Include short annotated diagrams and visual reference links, not full-page unstructured logs.

### Three architecture diagrams for the landing page
A. **Current GoldenGate 19c Classic PROD/DR** — use the manager's historical diagram with attribution as reference, or a faithful redrawn version. Do not imply the POC migrated the existing PROD workloads.
B. **As-built GoldenGate EKS ecosystem** — on-prem data sources / private network → ALB/Wildcard TLS → EKS runtimes; Engineering ECR and approved images; EFS storage; GitHub Actions → Argo CD/Helm; CSI/Secrets Manager; Fluent Bit/CloudWatch; monitor/DynamoDB; exact arrows and security boundaries grounded in code.
C. **Verified PostgreSQL-to-SQL Server data path** — Source DB → Extract `EPG001` → encrypted local trail `pa` on EFS → Distribution Path over WSS → Receiver → remote trail `ra` on EFS → Replicat `RMS001` → target SQL Server. Clearly label manual replication configuration distinct from CI/CD runtime deployment.

## 5. Confluence page tree (main page + ten child pages)

**Main:** Oracle GoldenGate on AWS EKS — Architecture, Automation & Implementation

**01 — Executive Overview & Architecture**
- Business need, GoldenGate 19c context, POC scope and exclusions, stakeholders.
- Architecture diagrams, design principles, target-state tradeoffs.
- Architecture decision log and relationship to manager's original POC design.

**02 — Phase 1: Deployment Model & Validation**
- `envs/dev/environment.yaml` canonical non-secret environment contract.
- `envs/dev/pipelines/<pipeline>/<runtime>/values.yaml` discovery / four current runtimes / future onboarding.
- MAIN workflow inputs and Validate/Deploy, environment-wide vs single deployment.
- Approval topology, governance override / justification; EFS deletion/storage-transition guards.
- Source: `.github/workflows/00-main-goldengate-orchestrator.yaml`, `automation/goldengate-deployment-model.py`, `automation/goldengate-environment.py`, `automation/phases/phase1/`.

**03 — Phase 2: AWS Infrastructure & Prerequisites**
- Account/network responsibilities, EKS, ECR, RDS POC endpoints, connectivity and endpoint restrictions.
- Terraform-owned IAM roles/IRSA/least privilege, EFS managed/existing mode and preservation, DynamoDB, CloudWatch resources, Secrets Manager.
- Infrastructure source: `Infra-repo/envs/dev/` and `envs/dev/*.tf`; identify split ownership, don't call all resources deployed by a single module without checking.
- Reproducibility, prerequisites, controlled network diagram, validation evidence.

**04 — Phase 3: Argo CD & GitOps**
- Argo CD installation and ownership safety, private ECR Helm OCI charts and token refresh.
- ApplicationSets, runtime chart reconciliation, drift/health and approval constraints.
- Source: `.github/workflows/30-phase-argocd-orchestration.yaml`, `automation/phases/phase3/`, `helm/argocd/`, `envs/dev/argocd/values.yaml`.
- Clarify split of GitHub Actions orchestration versus Argo CD runtime convergence; no automatic replication process creation.

**05 — Phase 4: Platform, Security & Observability**
- Platform Helm chart, runtime namespaces/service accounts, CSI trust/Secrets Manager, ingress TLS/certificates.
- Fluent Bit DaemonSet stdout/stderr routing and limitations.
- Upstream CloudWatch Observability chart for platform/container metrics; Terraform log groups and dashboards.
- Source: `.github/workflows/40-phase-platform-observability-shared-secrets.yaml`, `helm/goldengate-platform/`, `envs/dev/cloudwatch*.tf`.
- Explicitly separate implemented from verified logs/metrics; document IRSA and permissions without credential values.

**06 — Phase 5: GoldenGate Runtime Deployment**
- Image provenance (Oracle Container Registry → approved Engineering ECR), versioning/tag/digest workflow `91-ops-ecr-image-sync.yaml`.
- Per-runtime folder-driven values and Helm OCI chart publishing.
- StatefulSets, pod/container identity, PVC/EFS `/u02` lifecycle, `/u03` ephemeral, GoldenGate registration resolution.
- Secure ingress, DB trust, administrative credentials / Secrets Manager.
- Phase 5B automated CA truststore import with existing approved ADCB Secret chain, idempotence and safety. No GitHub SHA pin needed.
- Source: `.github/workflows/50-phase-goldengate-runtimes.yaml`, `automation/phases/phase5/`, `helm/goldengate/`, `envs/dev/pipelines/`.
- CA registration evidence across four runtimes, run #92.

**07 — Phase 6: Monitoring & Final Acceptance**
- Passive `gg-monitor`, HTTP health/readiness, dynamic registry, polling cadence, process discovery, TLS and credential handling.
- DynamoDB leases/state/config and freshness, monitor user interface, acceptance contract.
- CloudWatch metrics switches, per-runtime opt-in, custom metric definitions / dashboards, alerting roadmap.
- Source: `.github/workflows/60-phase-monitor-final-acceptance.yaml`, `.github/workflows/50-sub-monitor.yaml`, `monitoring/monitor/`, `helm/goldengate-monitor/`, `envs/dev/goldengate-monitor/values.yaml`, `envs/dev/dynamodb.tf`.
- Receiver Path discovery gap and lag-alert classification issue noted as outstanding; no false claim of live alarms.

**08 — PostgreSQL → SQL Server Replication POC**
- DB definitions, synthetic data governance, DBeaver evidence, PostgreSQL publication/logical replication prerequisites.
- Exact Extract/Replicat/Distribution/Receiver configuration, trail encryption, transport WSS and checkpoints.
- Troubleshooting history: `OGG-30582` fixed with `gg_poc_cdc_pub` and `TRANLOGOPTIONS STREAMINGOPTIONS`.
- Detailed CDC test plan and observed result for INSERT, UPDATE, DELETE.
- Evidence: source/target before and after records; GG Extract/Replicat counts; Distribution/Receiver path stats; monitor.
- No claim Oracle→Postgres replication tested merely because second pipeline runtimes are deployed.
- Future test matrix: transactions, error/restart/recovery, latency, large-volume throughput and consistency.

**09 — Operations, Troubleshooting & Recovery**
- Operations runbooks for GitHub Actions, Argo CD, pod health, GoldenGate UI, Extract/Replicat, publication/slot, trails/checkpoints, TLS, CA rotation, EFS.
- Safe first-response diagnosis, non-destructive practices, approval checkpoints.
- Backup/restore, pod/node reschedule recovery, rollback plan and validation status (pending where unproven).
- Record noteworthy resolved incidents: image import, registries, startup registration mismatch, PostgreSQL publication, CA registration, monitor logging.
- Incident and decision timeline, links to associated code/test evidence.

**10 — POC Results & Production Readiness**
- Requirement-to-evidence acceptance matrix against manager proposal.
- Proven vs not proven; risks, dependencies, security review, licensing, scale/latency thresholds.
- Alerting roadmap, Receiver Path collection, zero-lag alert classification, backup/restart/failover/performance test plan.
- Production-readiness gaps, proposed owners, decision criteria, go/no-go only when supported.
- Phased expansion to other engines and environments.

## 6. Evidence naming and screenshot inventory

Existing before-implementation evidence: screenshots `01`–`19`, with `19-goldengate-distribution-path-successfully-working.png` as last pre-CDC operational step.

Actual validated screenshot convention:
- `20-goldengate-replication-running.png`: Extract + Distribution + Receiver + Replicat (verify all RUNNING).
- `21-cdc-insert-proof.png`: source INSERT execution; same row ID 1001 in PostgreSQL and SQL Server.
- `22-cdc-update-proof.png`: source UPDATE and matched SQL Server values.
- `23-cdc-delete-proof.png`: source DELETE 1 row; zero remaining ID 1001 on both DBs.
- `24-goldengate-extract-cdc-statistics.png`: `EPG001` 1/1/1.
- `25-goldengate-distribution-statistics.png`: `DP_PG_MSSQL_001` LCR/DML stats.
- `26-goldengate-receiver-statistics.png`: WSS, received bytes/messages, file I/O, target trail `ra`.
- `27-goldengate-replicat-cdc-statistics.png`: `RMS001` 1/1/1, no conflicts/discards.
- `28-goldengate-monitor-cdc.png`: source and target runtimes UP/Fresh, discovered running processes.

Keep all source screenshots unchanged; do not fabricate or alter evidence. If Confluence attachments need redaction, preserve a controlled original and record redacted copies accurately. Annotate timestamps/time zone, environment, procedure and test case. Use caption + expected vs actual acceptance and cross-reference from pages.

## 7. Documentation quality and maintenance rules

Each child page follows:
1. Purpose, scope, assumptions and prerequisites.
2. Component architecture and control/data flow.
3. Implementation decisions and how each component works.
4. Repository paths, relevant module/file ownership, configuration contracts.
5. How to deploy/operate/validate safely.
6. Verified evidence, test cases and acceptance outcome.
7. Security and operational considerations.
8. Limitations, troubleshooting, rollback and links to related pages.
9. Version, owner, reviewed code commit, evidence date and change log.

Design standard: professional banking architecture documentation; clean white/neutral backgrounds, navy/grey accent if needed, consistent heading levels, restrained use of colored status panels. Avoid giant unfocused code dumps; detailed commands belong in code blocks or expandable sections. Include exact meaningful names only when necessary and approved.

Documentation repository suggested tree:
```text
README.md
MASTER_PROMPT.md
docs/
  00-overview.md
  01-executive-architecture.md
  02-phase1-deployment-model.md
  03-phase2-aws-prerequisites.md
  04-phase3-argocd-gitops.md
  05-phase4-platform-observability.md
  06-phase5-runtime-deployment.md
  07-phase6-monitor-acceptance.md
  08-pg-to-mssql-replication.md
  09-operations-troubleshooting-recovery.md
  10-poc-results-production-readiness.md
evidence/
  EVIDENCE_INDEX.md
decisions/
  ARCHITECTURE_DECISIONS.md
tracking/
  OPEN_ITEMS.md
  REQUIREMENTS_TRACEABILITY.md
```
Store actual evidence media only when explicitly authorized; do not automatically copy potentially sensitive bank screenshots into GitHub even if private. Link to approved Confluence attachments or approved evidence storage otherwise.

### Required tracked open items (do not accidentally mark done)
- Full production-grade alerts/notification routing & end-to-end testing.
- Receiver Path discovery within passive monitor as distinct process.
- Zero-second lag displayed with alert style; classification needs investigation.
- Explicit proof of CloudWatch log ingestion/metric publication, where not yet captured.
- `/u02` file-log forwarding not currently included in Fluent Bit DaemonSet design.
- Recovery after restart/reschedule, EFS persistence validation, backup/restore, rollback rehearsals.
- Performance/load/latency/security acceptance and other target database pipeline validation.
- Formal readiness assessment, operating ownership, and migration decision.

## 8. Writing sequence and first concrete deliverable

Proceed in a controlled sequence:
1. **First deliverable:** `docs/00-overview.md` — complete, polished parent Confluence page with architectural narrative, diagram specifications, concise phase summaries, verified milestones, caveats and child-page navigation.
2. `docs/01-executive-architecture.md`: deeper architecture and decision record.
3. `docs/02...` through `docs/04...`: Phases 1–3.
4. `docs/05...` through `docs/07...`: Phases 4–6.
5. `docs/08-pg-to-mssql-replication.md`: exact CDC evidence and runbook.
6. `docs/09...` and `docs/10...`: operations, gaps and readiness.
7. Update `evidence/EVIDENCE_INDEX.md`, `tracking/OPEN_ITEMS.md`, and change log alongside each page, without making unsupported claims.

**When asked to start:** read current implementation files and this prompt, then produce the full first page in Confluence-ready Markdown in chat or as a dedicated documentation repo file as requested. Ensure it is unique, accurate and maintainable. Never confuse a manager-proposed feature with an implemented one. Never lose the verified November 5 CDC/CA-registration milestones.

---
**Master prompt created to preserve the agreed documentation blueprint and latest implementation/validation context.**
