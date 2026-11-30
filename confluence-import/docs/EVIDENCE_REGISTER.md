# Evidence register and screenshot placement

**Purpose:** This is the evidence attachment plan for the GoldenGate EKS POC documentation set. It lists **genuine artifacts still needed for formal publication** and the chapter in which each belongs. It is not a statement that these artifacts have already been captured or approved.

**Baseline:** 06-Nov-2026 · **Project:** GoldenGate EKS DEV POC · **Owner/classification:** [to be assigned] · **Approval:** pending.

## What evidence currently establishes

The previously reviewed POC records support a reported six-phase successful corporate MAIN workflow **#92** on 05-Nov-2026 and a PostgreSQL→SQL Server synthetic **INSERT → UPDATE → DELETE** functional test. Extract `EPG001` and Replicat `RMS001` reported **1/1/1** test DML with no reported discards, and the SQL Server row matched before final removal. The four EKS GoldenGate runtime declarations and the monitoring implementation are present in the reviewed code. **Do not extend these observations to recovery, load, automatic failover or production alert delivery.**

The implementation source repository `AbuDhabiCommercialBank/goldengate-eks-app` is not the corporate deployment source-of-truth. The `Infra-repo/` directory is a reconstructed reference, not a verified corporate Terraform source.

## Genuine screenshots to attach

Use the real screenshot and recorded context. **No screenshot should be generated or substituted to simulate a test outcome.**

### 1. GitHub Actions and AWS deployment evidence

- **E01 — MAIN run #92:** Approved workflow URL, exact source SHA, environment/input selection, protected approval, six phase statuses. Attach to **Chapter 00** (Confluence link target: `00-overview.md`; link after page creation), **Chapter 02** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation) and **Chapter 10** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation). **Status: pending original attachment.**
- **E02 — Phase 2 corporate Terraform:** Plan/apply result, AWS account and backend reference redacted, IAM/EFS/Secrets Manager/DynamoDB/log resources, documented governance override. Attach to **Chapter 03** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation). **Status: pending.**
- **E03 — Argo CD control plane:** Approved Argo CD Application, token refresh CronJob, ECR OCI authentication and internal ingress health. Attach to **Chapter 04** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation). **Status: pending.**
- **E04 — Shared platform/logging/metrics:** Platform/Observability Apps, Fluent Bit DaemonSet, **real CloudWatch runtime and monitor log events after the filter fix**, OTel metrics. Attach to **Chapter 05** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation). **Status: pending.**
- **E05 — Runtime footprint and certificates:** All four GoldenGate StatefulSets, parent ApplicationSets/child Applications, original PVC/PV/CSI/EFS mappings, `ADCB_ROOTCA`/`ADCB_SUBCA01` trustpoint fingerprints. Attach to **Chapter 06** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation). **Status: original approved images/metadata pending.**
- **E06 — Passive monitor and gates:** Current `/readyz`, lease and runtime STATE freshness, portal and process-discovery view, actual `GoldenGate/Pipelines` metrics if published. Attach to **Chapter 07** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation). **Status: selected earlier screen observations exist; accepted attachments pending.**

### 2. SQL and GoldenGate CDC test image set

The original **20–28** screenshot group was described in earlier testing. Exact original filenames should be confirmed by the owner before embedding.

- **CDC-20 — final RUNNING state:** Extract, Distribution, Receiver, Replicat after test.
- **CDC-21 — INSERT:** source and target ID1001, amount `1500.00`, status `NEW`.
- **CDC-22 — UPDATE:** both systems amount `2750.50`, status `COMPLETED`, unchanged source timestamp.
- **CDC-23 — DELETE:** both systems count `0` for the test ID after previously showing INSERT and UPDATE.
- **CDC-24 — Extract:** `EPG001` Running, **1 INSERT / 1 UPDATE / 1 DELETE**, no reported discards.
- **CDC-25 — Distribution:** `DP_PG_MSSQL_001` Running, **6 total LCR read/sent** and **3 table-level DML LCR read/sent**, filtered 0.
- **CDC-26 — Receiver:** Path Running, WSS, remote trail `ra`, cumulative receiver metrics (not per-test payload size).
- **CDC-27 — Replicat:** `RMS001` Running, **1 INSERT / 1 UPDATE / 1 DELETE**, zero reported discards/conflicts.
- **CDC-28 — monitor:** Actual runtime/process status and timestamps; do **not** label it proof of Receiver Path inventory when that is not implemented.

Primary publication location: **Chapter 08 — CDC Validation** (Confluence link target: `08-pg-to-mssql-replication.md`; link after page creation). Selected excerpts can be cross-linked from Chapters 00, 07 and 10. **Status: originals not presently verified in this documentation GitHub repository; bank-approved attachment required.**

### 3. Negative tests and recovery/security evidence

- **R01 — pod restart and node drain:** Before/after original PVC UID, CSI access point, GoldenGate registration, trails and target SQL parity. **Not demonstrated.**
- **R02 — EFS/GoldenGate restore:** Approved backup ID, restoration, Replicat checkpoint/trail consistency, duplicate/gap checks, measured RPO/RTO. **Not demonstrated.**
- **R03 — failed Extract/Replicat recovery:** DBA-signed fault/replay/target validation. **Not demonstrated.**
- **R04 — throughput and lag:** Representative load profile, window, percentile distribution and bank SLA. **Not demonstrated.**
- **S01 — image/PKI/IAM audit:** Approved image scan/SBOM/license, root CA fingerprint attestation, active PostgreSQL alias hostname verification and role/RBAC review. **Evidence pending.**
- **O01 — alerts:** Actual CloudWatch datapoints, alarm state transition, delivery to SNS/on-call and acknowledgment. **Not demonstrated.**
- **G01 — change governance:** Review/closure of MAIN Terraform override default and protected approval history. **Open.**

## Evidence attachment template

For every attached image, report or approval record, capture:

- **Identifier and title:** e.g. `CDC-24 — Extract DML statistics`.
- **Source system/environment:** GoldenGate Admin UI, RDS SQL client, corporate workflow, CloudWatch, etc.
- **Observed timestamp and timezone:** [real value], not the document authoring date.
- **Owner/capturer:** [approved person or team], separate from the document editor.
- **Code, image and test baseline:** [actual corporate SHA/GoldenGate version/test ID].
- **Actual result:** what can be read from the artifact without inference.
- **Known limits:** cumulative counters, earlier failed/stopped state, insufficient load, missing notifications.
- **Classification/redaction:** bank approval and location of restricted original.
- **Reviewer/approval:** [decision and ticket/CRQ link].

## Publication ownership

The document editor can prepare explanations and cite sources, but **cannot approve missing technical evidence**. Platform/network owners validate the EKS/AWS topology. GoldenGate/DBAs validate process parameters, checkpoints, replication integrity and recovery. InfoSec/PKI validates sensitive security material and trust. Observability operations validate actual log/metric/alarm delivery. The corporate change owner signs off any production decision.

For writing and formatting rules, use the **Publication guide** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation).

---

**Register status:** draft. Update entries from **pending** to **accepted** only after verifying an actual original artifact and recording the approver.

## Screenshot source-file mapping discovered in final review

The original screenshot files are available in the project working files, but have not been uploaded to the documentation repository. Confirmed captures are:

- Extract EPG001 statistics: `image(20261105-171148).png`.
- Replicat RMS001 statistics: `image(20261105-171136).png`.
- Distribution statistics: `image(20261105-171443).png`.
- Receiver statistics: `image(20261105-171713).png` (protocol shown as `WS`).
- Monitoring dashboard: `image(20261105-171954).png`.
- PostgreSQL DELETE statement: `image(20261105-170509).png`.
- SQL Server final count zero: `image(20261105-170533).png`.

These are actual POC captures; they require screenshot-by-screenshot review, redaction and authorized publication before embedding. The Receiver's WS field alone does not prove end-to-end TLS.
