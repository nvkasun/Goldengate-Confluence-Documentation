# 08 — PostgreSQL → Microsoft SQL Server CDC Validation

> **Oracle GoldenGate on Amazon EKS | Functional test record and engineering guide**  
> Source-only INSERT, UPDATE and DELETE; Extract and Replicat statistics; WebSocket transport observations; explicit limits of the POC result.

**Document details**

- **Document ID** — GG-EKS-POC-CDC-001
- **Version** — 1.0 — 06-Nov-2026
- **Status** — **Functional POC passed for a synthetic scenario; original screenshot attachments and formal DBA sign-off pending**
- **Test date** — **05-Nov-2026**
- **Pipeline** — `repltest-pg-to-mssql-001`
- **Environment** — AWS `eu-west-1`, EKS `gg-poc-dev`, GoldenGate `23.26.3.0.6`
- **Implementation reference** — [AbuDhabiCommercialBank/goldengate-eks-app](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app), corporate `main` (the deployed revision is recorded by its workflow run)
- **Manager reference** — Supplied GoldenGate EKS POC document; existing 19c reference diagram; proposed GoldenGate pod/AWS account architecture
- **Related pages** — **Overview** (Confluence link target: `00-overview.md`; link after page creation) · **Phase 5 runtime** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation) · **Phase 6 monitoring** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation)


**Evidence integrity.** This page documents the previously performed and reviewed POC test, **not a new live database execution performed while writing documentation**. The manager's supplied conceptual pod diagram shows **Oracle → PostgreSQL** with proposed sidecars; it is **not the actual PostgreSQL → SQL Server test topology**. The original CDC test screenshots numbered 20–28 were discussed during testing but are not currently stored as images in this GitHub documentation repository. Their locations are specified below without inventing image links or substituting generated pictures for evidence.

**Reading guide:** **Start here** (Confluence link target: `../README.md`; link after page creation) · **Publication requirements** (Confluence link target: `PUBLICATION_GUIDE.md`; link after page creation) · **Evidence register and original screenshot checklist** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). Use actual approved environment screenshots where they establish live behavior, not generated illustrations.

**Evidence correction (06-Nov-2026):** The actual GoldenGate Receiver statistics image `image(20261105-171713).png` reports **Transfer Protocol: WS**, while source Distribution statistics are separately shown in `image(20261105-171443).png`. Port 443 alone does not prove WSS/TLS end-to-end. Treat the observed transport as **WebSocket (WS in the Receiver UI)** and require network/PKI verification of TLS termination and certificate validation. Original screenshots are held in the current project files, but **not yet committed or approved for GitHub/Confluence publication**.

## Contents

1. **Objective and acceptance** (Confluence link target: `#1-objective-and-acceptance`; link after page creation)
2. **Terminology** (Confluence link target: `#2-terminology`; link after page creation)
3. **As-tested architecture** (Confluence link target: `#3-as-tested-architecture`; link after page creation)
4. **Runtime and database prerequisites** (Confluence link target: `#4-runtime-and-database-prerequisites`; link after page creation)
5. **Source and target test schema** (Confluence link target: `#5-source-and-target-test-schema`; link after page creation)
6. **GoldenGate process configuration** (Confluence link target: `#6-goldengate-process-configuration`; link after page creation)
7. **Controlled CDC test procedure** (Confluence link target: `#7-controlled-cdc-test-procedure`; link after page creation)
8. **Recorded results and process statistics** (Confluence link target: `#8-recorded-results-and-process-statistics`; link after page creation)
9. **Screenshot and evidence register** (Confluence link target: `#9-recorded-test-evidence`; link after page creation)
10. **Layered acceptance** (Confluence link target: `#10-layered-acceptance`; link after page creation)
11. **Troubleshooting and recovery safety** (Confluence link target: `#11-troubleshooting-and-recovery-safety`; link after page creation)
12. **Manager requirements crosswalk** (Confluence link target: `#12-manager-requirements-crosswalk`; link after page creation)
13. **Risks and production readiness** (Confluence link target: `#13-risks-and-production-readiness`; link after page creation)
14. **Source reference and revision** (Confluence link target: `#14-source-reference-and-revision`; link after page creation)

---

## 1. Objective and acceptance

**Change Data Capture (CDC)** captures changes committed in a source database and applies them to another database without manually repeating those changes at the target. This POC demonstrates **heterogeneous replication** from RDS PostgreSQL to RDS Microsoft SQL Server with independent Oracle GoldenGate Microservices runtimes on EKS.

The manager's POC success criteria include functional Extract/trail/Distribution/Receiver/Replicat testing; comparing source/target rows, transactions and lag; and testing security, restart recovery, rollback and throughput. **This chapter provides one controlled functional transaction proof** and clearly identifies the separate criteria that have not been demonstrated.

| Acceptance | Recorded finding | Decision |
| --- | --- | --- |
| Extract, Distribution, Receiver and Replicat running | All shown Running during successful DML test | **PASS** |
| Source INSERT results in identical target row | Synthetic ID 1001 / NEW / 1500.00 appeared at target | **PASS** |
| Source UPDATE appears without target-side DML | Target became COMPLETED / 2750.50; timestamp preserved | **PASS** |
| Source DELETE removes target row | Source and target COUNT for ID 1001 returned 0 | **PASS** |
| Extract and Replicat capture/apply counts | One INSERT, one UPDATE, one DELETE per process; no reported discards | **PASS** |
| WebSocket trail transport path | Distribution/Receiver Running, total and table LCR counters observed | **Observed** |
| Sustained throughput, lag SLA and recovery | No representative load, RPO/RTO or node-drain test | **Pending** |
| Oracle → PostgreSQL CDC | Separate runtime pair exists but no DML parity test | **Not demonstrated** |

The test used **synthetic values**, complying with the manager's direction not to use customer data.

---

## 2. Terminology

**Term reference**

- **CDC** — Copies source data changes to a target; PostgreSQL → SQL Server
- **Heterogeneous** — Two different database engines; PostgreSQL and SQL Server
- **Extract** — Reads source changes and writes a GoldenGate trail; `EPG001`
- **Publication** — PostgreSQL tables offered for logical decoding; `gg_poc_cdc_pub`
- **Replication slot** — Source-side retained WAL read position; Actual name needs DBA screenshot
- **Local trail** — Files for captured GoldenGate changes; `pa`
- **Distribution Path** — Transmits trail records to target; `DP_PG_MSSQL_001`
- **WebSocket** — WebSockets over TLS; Distribution → Receiver transport
- **Receiver Path** — Receives records and writes remote trail; `DP_PG_MSSQL_001`
- **Remote trail** — Target-side GoldenGate change files; `ra`
- **Replicat** — Applies target DML; `RMS001`
- **LCR** — Logical Change Record counted by GoldenGate; Three table-level DML LCRs
- **Checkpoint** — Recorded replay/apply position; `gg_poc.gg_checkpoint`
- **Canonical** — Single authoritative definition of a value/identity; The runtime folder name in `envs/dev/pipelines`
- **Functional parity** — The target row matches source after each change; ID 1001 test


**Do not confuse:** logical pipeline ID `repltest-pg-to-mssql-001`, Kubernetes runtime IDs `gg-postgresql-repltest-001`/`gg-mssql-repltest-001` and user-configured GoldenGate process names `EPG001`/`RMS001`. The GitOps runtime deployment **does not automatically create DBA-owned Extract, Replicat, publication, path or checkpoint definitions**.

---

## 3. As-tested architecture

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-ae-pg-mssql-cdc-as-tested.png — Actual PostgreSQL to SQL Server GoldenGate CDC flow]**

*Figure 1 — Source database → Extract EPG001 → trail pa → Distribution DP_PG_MSSQL_001 over WebSocket → target Receiver → trail ra → Replicat RMS001 → SQL Server. This is an explanatory technical diagram, not a screenshot of the real UI.*

### 3.1 Transaction flow

| Stage | Tested component | Action |
| --- | --- | --- |
| 1 | PostgreSQL `defaultdb.gg_poc.replication_test` | Source-only INSERT/UPDATE/DELETE |
| 2 | PostgreSQL logical decoding/publication `gg_poc_cdc_pub` | Exposes committed source changes |
| 3 | GoldenGate source `gg-postgresql-repltest-001` | `EPG001` captures into local trail `pa` |
| 4 | Distribution Path `DP_PG_MSSQL_001` | Streams change records using WebSocket |
| 5 | GoldenGate target `gg-mssql-repltest-001` | Receiver Path writes remote trail `ra` |
| 6 | Replicat `RMS001` | Applies mapped records to SQL Server |
| 7 | SQL Server `goldengate_poc.gg_poc.replication_test` | Independent target-side SELECT proves parity |

**Cloud Factory source caveat:** The `Infra-repo/envs/dev/rds_mssql_repltest.tf` and corresponding PostgreSQL module in the reviewed implementation source are **reconstructed reference files**, not an authenticated copy of the corporate applied infrastructure code. Their specified engine, instance class and ports describe the proposed/reconstructed DEV design; verify actual RDS configuration from approved Cloud Factory source and AWS console before relying on these values operationally.

**Critical port distinction:** PostgreSQL source service, RDS SQL Server's native **TCP 5002** (per Cloud Factory DEV Terraform), GoldenGate Distribution **9013**, Receiver **9014**, internal management HTTPS **8443**, and ALB HTTPS **443** are **different protocols/purposes**. Do not label Receiver 9014 as the SQL Server database listener.

### 3.2 Actual runtime descriptors

| Runtime property | PostgreSQL source | MSSQL target |
| --- | --- | --- |
| Folder | `gg-postgresql-repltest-001` | `gg-mssql-repltest-001` |
| Descriptor `deployment.role` | `source` | `target` |
| GoldenGate image repository | `ogg-postgresql` | `ogg-sqlserver` |
| Container name | `ogg-postgresql` | `ogg-sqlserver` |
| Image tag | `23.26.3.0.6` | `23.26.3.0.6` |
| Replicas | 1 | 1 |
| HTTPS service | 8443 | 8443 |
| Distribution / Receiver | Distribution 9013 | Receiver 9014 |
| Metrics | 9015 | 9015 |
| Persistent directory | Managed EFS `/u02`, PVC protected | Managed EFS `/u02`, PVC protected |
| Scratch | `/u03` ephemeral | `/u03` ephemeral |
| Identity and certificates | Shared `gg-runtime-sa`, AWS CSI Secrets Manager | Shared `gg-runtime-sa`, AWS CSI Secrets Manager |
| Ingress | Shared internal ALB | Shared internal ALB |

The runtime descriptors are source-backed: `envs/dev/pipelines/repltest-pg-to-mssql-001/gg-postgresql-repltest-001/values.yaml` and the parallel MSSQL descriptor. Configuration of Extract/Replicat/path objects remains manual via GoldenGate UI.

### 3.3 Platform infrastructure context

The reconstructed Cloud Factory reference `Infra-repo/envs/dev/rds_mssql_repltest.tf` declares RDS SQL Server Standard Edition `sqlserver-se`, identifier `gg-repltest-mssql`, instance class `db.m5.large`, gp3 20 GiB, custom database port 5002, Single-AZ and `backup_retention_period=0` for DEV. It **provisions an instance only**; it does not create the application test schema, the DBA user or GoldenGate replication objects. These settings do not constitute a production RDS HA/restore recommendation.

The supplied manager diagrams show existing **Oracle GoldenGate 19c Classic** Oracle→Oracle PROD/DR and a conceptual **Oracle→PostgreSQL** pod; they are referenced for overall POC requirements, not presented as evidence of this PostgreSQL→SQL Server test.

---

## 4. Runtime and database prerequisites

Before carrying out a **future authorized DEV** reproduction, verify:

- Both Phase 5 GoldenGate StatefulSets ready, CSI mounts working and EFS `/u02` PVCs bound; Phase 6 monitor in its expected state.
- A DBA has configured the source PostgreSQL database/publication/logical slot and source Extract `EPG001`; target checkpoint table, Receiver and Replicat `RMS001`.
- Local trail `pa` and remote trail `ra` are accessible and not overwritten.
- Distribution and Receiver Path `DP_PG_MSSQL_001` have the correct WebSocket path, with TLS termination and certificate validation independently verified.
- Source/target databases, ports, private routes, GoldenGate credentials and table mapping are approved by DBA/security.
- Test ID is not present on either side; record a baseline. Process counter snapshots are taken **before** issuing any new DML.
- Only synthetic/customer-free POC data is used.

**TLS qualification:** The PostgreSQL source runtime mounts a SHA-256-pinned Amazon RDS `eu-west-1` CA bundle, but that alone **does not prove the active GoldenGate database credential alias enforced `sslmode=verify-full`**. Previously tested credentials used encrypted connections without full server certificate verification. Confirm the actual active alias and hostname validation separately before marking database TLS hardening complete.

---

## 5. Source and target test schema

### 5.1 Database/table mapping

**Source reference**

- **PostgreSQL database `defaultdb`, schema `gg_poc`, table `replication_test`** — SQL Server database `goldengate_poc`, schema `gg_poc`, table `replication_test`


| Column | PostgreSQL type | SQL Server type |
| --- | --- | --- |
| `id` | `INTEGER` | `INT` |
| `customer_name` | `VARCHAR(100)` | `VARCHAR(100)` |
| `transaction_ref` | `VARCHAR(50)` | `VARCHAR(50)` |
| `amount` | `NUMERIC(15,2)` | `DECIMAL(15,2)` |
| `status` | `VARCHAR(20)` | `VARCHAR(20)` |
| `created_at` | `TIMESTAMP(3)` | `DATETIME2(3)` |

The test compares the six listed columns. No assertion is made about wider DDL compatibility, every SQL datatype, or automatic schema transformation.

### 5.2 Read-only baseline queries

PostgreSQL — connect to `defaultdb`:

```sql
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test
WHERE id = 1001;

SELECT COUNT(*) AS test_row_count
FROM gg_poc.replication_test
WHERE id = 1001;
```

SQL Server — connect to `goldengate_poc`:

```sql
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test
WHERE id = 1001;

SELECT COUNT(*) AS test_row_count
FROM gg_poc.replication_test
WHERE id = 1001;
```

In the prior POC, the relevant test ID had a zero-row baseline. Capture fresh pre-run counts rather than assuming this record is still absent in a later environment.

---

## 6. GoldenGate process configuration

| Object | Actual name | Evidence requirement |
| --- | --- | --- |
| Source Extract | `EPG001` | Running + stats + source mapping |
| PostgreSQL publication | `gg_poc_cdc_pub` | Publication table membership |
| PostgreSQL logical slot | **[Exact slot name to capture]** | Slot state and correct WAL position |
| Source local trail | `pa` | Correct trail and persisted EFS path |
| Distribution Path | `DP_PG_MSSQL_001` | Running, WebSocket, LCR stats |
| Target Receiver Path | `DP_PG_MSSQL_001` | Running, receiver, remote trail |
| Target remote trail | `ra` | Correct Replicat input |
| Target Replicat | `RMS001` | Running + stats + mapping |
| SQL Server checkpoint table | `gg_poc.gg_checkpoint` | Approved target checkpoint / restart position |

The GoldenGate Microservices web UI was used to configure process objects manually. A successful EKS/Argo deployment is **not** proof that any of these processes is configured.

### 6.1 Earlier setup versus final tested state

An earlier screenshot set showed Distribution and Receiver **Running**, trail `ra` present at approximately 0 MB, but Extract `EPG001` and Replicat `RMS001` **Stopped**. At that point only the transport path existed; CDC had **not** yet been demonstrated.

The subsequent successful DML test recorded Extract and Replicat **Running** and matching source→target changes. The distinction must remain in the documentation and screenshot captions.

### 6.2 GoldenGate configuration details still requiring approved attachment

The actual PostgreSQL slot name, GoldenGate Extract/Replicat parameter contents, database credential alias names, complete MAP/TARGET mapping, exact trail sequence/checkpoint positions and full encrypted endpoint URLs are **not supplied by the reviewed infrastructure descriptor files**. They must be captured from approved DBA exports; do not invent them.

---

## 7. Controlled CDC test procedure

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-af-cdc-dml-acceptance-sequence.png — Source-only DML and target observations]**

*Figure 2 — Each change was issued once at the PostgreSQL source. The SQL Server target was queried, not manually edited.*

**Caution — mutating SQL:** The commands in this section reproduce the *synthetic DEV test method*. **Do not execute them against production or a shared database without DBA authorization and a confirmed safe test ID.** They document an already-performed 05-Nov-2026 test; writing this page has not rerun it.

### 7.1 Step A — Source INSERT

PostgreSQL source, database `defaultdb`:

```sql
INSERT INTO gg_poc.replication_test
    (id, customer_name, transaction_ref, amount, status, created_at)
VALUES
    (1001, 'GG_POC_TEST_001', 'GG-CDC-INSERT-001',
     1500.00, 'NEW', CURRENT_TIMESTAMP);

SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id = 1001;
```

Read **target only** (no INSERT on SQL Server):

```sql
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id = 1001;
```

**Observed PASS:** target displayed ID `1001`, customer `GG_POC_TEST_001`, reference `GG-CDC-INSERT-001`, amount `1500.00`, status `NEW`. The source `created_at` value generated by `CURRENT_TIMESTAMP` matched the target. **Exact timestamp must be copied from the original screenshot, not guessed.**

### 7.2 Step B — Source UPDATE

PostgreSQL source:

```sql
UPDATE gg_poc.replication_test
SET amount = 2750.50,
    status = 'COMPLETED'
WHERE id = 1001;

SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id = 1001;
```

SQL Server read:

```sql
SELECT id, customer_name, transaction_ref, amount, status, created_at
FROM gg_poc.replication_test WHERE id = 1001;
```

**Observed PASS:** target matched `amount=2750.50`, `status=COMPLETED`; customer/reference and original `created_at` remained unchanged. No manual target-side UPDATE was performed.

### 7.3 Step C — Source DELETE

PostgreSQL source:

```sql
DELETE FROM gg_poc.replication_test WHERE id = 1001;
SELECT COUNT(*) AS source_remaining
FROM gg_poc.replication_test WHERE id = 1001;
```

SQL Server target read:

```sql
SELECT COUNT(*) AS target_remaining
FROM gg_poc.replication_test WHERE id = 1001;
```

**Observed PASS:** PostgreSQL count **0**; SQL Server count **0**. This is meaningful as DELETE proof because the INSERT and UPDATE target observations were already recorded.

### 7.4 Validation procedure for subsequent tests

Choose a new synthetic ID; record source and target zero-row baseline; capture before/after process and trail counters; perform one source mutation at a time; observe target actual convergence (do not rely only on an arbitrary sleep); record both SQL results and timestamps; check Extract/Replicat DML deltas; preserve redacted screenshots and signed evidence.

---

## 8. Recorded results and process statistics

### 8.1 Source/target parity summary

| Stage | PostgreSQL | SQL Server | Result |
| --- | --- | --- | --- |
| Baseline | ID1001 absent | ID1001 absent | PASS |
| INSERT | NEW, 1500.00 | NEW, 1500.00 | **PASS** |
| UPDATE | COMPLETED, 2750.50 | COMPLETED, 2750.50 | **PASS** |
| `created_at` | Original source timestamp | Same timestamp after replication and UPDATE | **PASS**, screenshot timestamp pending |
| DELETE | `COUNT(*)=0` | `COUNT(*)=0` | **PASS** |

### 8.2 Extract EPG001

The reviewed Extract screenshot was recorded as **Running** and showed table `gg_poc.replication_test` with **INSERT 1, UPDATE 1, DELETE 1, discards 0**. This verifies source capture for the synthetic operations, but **not target parity without the target query**.

### 8.3 Distribution DP_PG_MSSQL_001

The reviewed Distribution screenshot was recorded as **Running**, with **LCR read 6, sent 6, filtered 0**, and **table-level LCR read/sent 3/3**, **DDL sent 0**.

**Interpretation:** Three table-level DML records correspond to the actual INSERT/UPDATE/DELETE test. Do **not** report “six business DML operations” because total 6 LCRs is a different counter and its additional composition was not documented.

### 8.4 Receiver path and trail ra

The previously discussed Receiver screenshot was described as **Running**, using UI-reported WebSocket (WS) with target remote trail `ra`. At its captured snapshot, Receiver counters were recorded as **18.37 MB received**, **2.12 MB sent**, **356.577K messages received** and **1.78 KB written**. These are **cumulative transport snapshot counters**, *not* three-row CDC payload sizes. Confirm exact display units and timestamps from the screenshot before formal publication.

### 8.5 Replicat RMS001

Recorded final Replicat status **Running**; target apply statistics **INSERT 1, UPDATE 1, DELETE 1**, zero discards/conflicts. The target checkpoint table was `gg_poc.gg_checkpoint`. Exact checkpoint position and process report evidence are awaiting original screenshot/DBA export.

### 8.6 Lag interpretation

A path displaying **0s lag at one observation** cannot substantiate a production lag SLA, p95/p99 latency, representative throughput or a multi-AZ failure recovery claim. The test did not capture the controlled-load time series needed for those metrics.

---

## 9. Recorded test evidence

The PostgreSQL-to-SQL Server proof combines independent SQL observations with GoldenGate-native statistics. The Extract (`EPG001`) and Replicat (`RMS001`) each reported one INSERT, one UPDATE and one DELETE in the recorded synthetic test, with no reported discards. The Distribution path reported three table-level DML LCRs and six total LCRs; the latter count must not be mistaken for six business transactions.

The original capture files available for the engineering evidence review include `image(20261105-171148).png` (Extract), `image(20261105-171136).png` (Replicat), `image(20261105-171443).png` (Distribution), `image(20261105-171713).png` (Receiver) and `image(20261105-171954).png` (monitor). They have not been embedded here as public images. The Receiver screenshot labels its transport protocol `WS`; transport encryption must be verified separately.

Detailed original screenshot names, observations and approval requirements are recorded in the **evidence register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation). The documented SQL outcomes and process observations are the evidence basis for the functional result; no screenshot availability or security approval is assumed by this page.

### 9.1 Manager diagram comparison

Three manager-uploaded reference diagrams were reviewed: **Oracle GG19c Classic on-prem PROD/DR**, a **proposed Oracle→PostgreSQL GoldenGate pod/sidecar design**, and the **multi-account AWS target**. None is a real PostgreSQL→SQL Server INSERT/UPDATE/DELETE screenshot. They inform POC architecture requirements but are not substituted for the missing CDC evidence images.

---

## 10. Layered acceptance

**[APPROVED CONFLUENCE DIAGRAM ATTACHMENT PENDING: diagram-ag-cdc-evidence-layering.png — CDC proof versus deployment and production evidence]**

*Figure 3 — Successful source/target DML parity is stronger than mere Kubernetes health, but narrower than production availability, resilience or capacity certification.*

| Layer | What evidence demonstrates | Assessment |
| --- | --- | --- |
| Infrastructure | EKS, EFS, CSI, private ECR, Argo CD, GoldenGate runtime pods | Deployed; see Phases 1–5 |
| Live process/transport | EPG001, Distribution, Receiver, RMS001 Running | **Observed** |
| Data parity | Source-only INSERT/UPDATE/DELETE and matching SQL Server reads | **PASS** |
| Process capture/apply statistics | 1/1/1 both sides; discards/conflicts 0 | **PASS** |
| E2E monitor | Canonical runtime inventory, health/lease/process discovery | Phase 6 implementation; Receiver Path inventory gap |
| Notification delivery | CloudWatch metrics/alarm/SNS | **Not independently demonstrated** |
| Resilience | Pod restart, EFS restore, failover, checkpoint replay | **Not demonstrated by CDC test** |
| Load performance | Sustained transaction rate, latency percentiles, lag SLA | **Not demonstrated** |
| Second CDC path | Oracle→PostgreSQL | **Not validated** |

**Conclusion:** **POC functional PostgreSQL→SQL Server CDC passed for the recorded synthetic ID1001 INSERT/UPDATE/DELETE test**. It does **not** constitute a blanket “zero data loss” guarantee across faults, production cutover approval, enterprise DR acceptance or performance certification.

---

## 11. Troubleshooting and recovery safety

| Symptom | Likely cause or location | Safe first check |
| --- | --- | --- |
| Source changed; target empty | Extract, publication, slot, trail, WebSocket, Receiver, Replicat, DB permissions | Compare current running state and time-aligned counter/checkpoint deltas |
| Extract EPG001 ABENDED | PostgreSQL logical decoding, access, WAL/slot retention | DBA reviews Extract report and source logical slot |
| Local pa missing | EFS mount, Extract trail path or permission | Confirm existing PVC/EFS and Extract diagnostics; do not reset EFS |
| Distribution not Running | WebSocket transport and TLS termination, route/ingress, Distribution configuration | Inspect approved path/certificates and network |
| Receiver not Running | Target Receiver route, permissions or target trail | Use Receiver UI and preserved trail; no PVC deletion |
| Remote ra exists but target unchanged | RMS001 stopped/ABENDED, mapping, checkpoint, target privilege | DBA reads Replicat report and checkpoint |
| UPDATE wrong or rejected | Mapping, data type precision, constraint, target trigger | Compare all row fields and Replicat discard/error report |
| DELETE not reflected | Replicat mapping/key or stalled apply | Investigate without target-side manual DELETE |
| UI statistics appear inconsistent | Cumulative totals vs table-level DML vs different capture windows | Record before/after same-window counters |
| Monitor green but processes missing | Phase 6 permits EMPTY discovery before DBA setup | Validate DBA process config and actual SQL test independently |
| No Receiver Path displayed in monitor | Receiver service probed, named Receiver paths not separately inventoried | Use GoldenGate Receiver UI, track Phase 6 enhancement |
| Lag shows 0s but data late | Snapshot lag is not target visibility metric | Measure committed source-to-target timestamps and sustained lag |

**Do not use destructive shortcuts**: no PostgreSQL slot drop, trail wipe, Replicat checkpoint reset, delete/recreate PVC, EFS reinitialization, broad IAM change, TLS `verify=False` or manual target DML to make a validation pass. GoldenGate process repositioning and restore are DBA-owned, change-controlled actions. Helm rollback is not data rollback.

---

## 12. Manager requirements crosswalk

| Manager's POC criterion | CDC evidence | Status |
| --- | --- | --- |
| Run containerized GoldenGate on EKS | Two 23.26.3.0.6 runtimes on EKS, persisted EFS | Implemented |
| Validate Extract/trail/Distribution/Receiver/Replicat | Named topology, Running states, path and process counters | **PASS in controlled test** |
| Validate source-to-target rows/transactions | Source-only INSERT/UPDATE/DELETE, independent target queries | **PASS** |
| Use no customer data | Synthetic customer `GG_POC_TEST_001`, ID1001 | **PASS** |
| Validate DB connections and secure network | Native DB routes, WebSocket, private ALB, CSI | Connectivity supported; DB alias strict cert validation pending |
| Measure lag and acceptable latency | Snapshot path lag and transport counters | Insufficient SLA benchmark |
| Verify logs, dashboards and notifications | Phase 4/6 infrastructure and passive monitor | Notification delivery pending |
| Test pod restart, node drain and EFS resilience | EFS/PVC preservation design exists | Recovery drill pending |
| Validate backup/restore and rollback | Safe operational boundaries documented | Test pending |
| Produce go/no-go recommendation | This functional test supports the POC | Production sign-off not yet granted |

The manager's document explicitly requires **controlled test data, row/transaction comparison, restart/resilience, performance and security acceptance**. These remain separate gates; never conflate partial fulfillment with completed production acceptance.

---

## 13. Risks and production readiness

| ID | Finding | Required work |
| --- | --- | --- |
| CDC-01 | One row, one table, three DML types only | Test many rows, concurrency, transaction order, Unicode/NULL/precision and schema changes |
| CDC-02 | Oracle→PostgreSQL runtime exists but lacks CDC proof | Separate DBA-configured DML test |
| PERF-01 | No sustained throughput/lag latency benchmark | Define SLA and collect time series under representative load |
| HA-01 | No node-drain, replay, recovery or RPO/RTO proof | Approved non-destructive recovery drills |
| MON-01 | Receiver Path not a separately monitored named process | Extend passive discovery or retain manual Receiver UI control |
| SEC-01 | Active PostgreSQL alias strict hostname/certificate verification not proven | Verify `sslmode=verify-full` + approved RDS CA |
| DB-01 | DEV SQL Server is Single-AZ with Terraform backup retention 0 | DB production HA/backup control review |
| DOC-01 | Screenshot files 20–28 and full timestamp/checkpoint evidence not attached | Upload original sanitized evidence and obtain DBA sign-off |
| ALERT-01 | CloudWatch publishing separately gated; notifications not proven | End-to-end metric/alert/SNS acceptance |
| GOV-01 | MAIN Terraform governance override issue tracked in earlier phases | Approved workflow correction |

**Production readiness:** **not established** by this functional test. It is a strong, specific **POC capability demonstration**, not a production capacity/recovery certification.

---

## 14. Source reference and revision

### 14.1 Embedded architecture diagrams

| Figure | Repo asset | Meaning |
| --- | --- | --- |
| 1 | **`diagram-ae-pg-mssql-cdc-as-tested.svg`** (Confluence link target: `assets/diagrams/diagram-ae-pg-mssql-cdc-as-tested.svg`; link after page creation) | Actual logical PostgreSQL → SQL Server change path |
| 2 | **`diagram-af-cdc-dml-acceptance-sequence.svg`** (Confluence link target: `assets/diagrams/diagram-af-cdc-dml-acceptance-sequence.svg`; link after page creation) | INSERT → UPDATE → DELETE and observed target states |
| 3 | **`diagram-ag-cdc-evidence-layering.svg`** (Confluence link target: `assets/diagrams/diagram-ag-cdc-evidence-layering.svg`; link after page creation) | Platform versus functional versus production acceptance |

These are actual repository-hosted SVG illustrations, not test-result screenshots. They use the documentation set's white/navy/teal theme and are reviewable for Confluence publication.

### 14.2 Implementation sources

**Source file reference**

- **`envs/dev/pipelines/repltest-pg-to-mssql-001/gg-postgresql-repltest-001/values.yaml`** — Source image, EFS, CSI, service ports and ingress
- **`envs/dev/pipelines/repltest-pg-to-mssql-001/gg-mssql-repltest-001/values.yaml`** — Target image, Receiver port, EFS, CSI and ingress
- **`Infra-repo/envs/dev/rds_mssql_repltest.tf`** — SQL Server DEV instance infrastructure, port and ownership
- **`helm/goldengate/`** — GoldenGate runtime Kubernetes templates
- **`.github/workflows/50-phase-goldengate-runtimes.yaml`** — Runtime reconciliation (not DBA process creation)
- **`monitoring/monitor/collector.py`** — Passive process monitoring and Receiver Path inventory limitation
- **`automation/orchestration/end_to_end_acceptance.py`** — Generic health acceptance; EMPTY discovery permitted
- **Supplied `GoldenGate_EKS_POC_Extracted_Document.docx` and three manager diagrams** — POC validation scope and reference architecture
- **Prior CDC test discussions / screenshots 20–28** — DML and GoldenGate process-statistic observations; originals pending upload


### 14.3 Related pages

- **00 — Overview** (Confluence link target: `00-overview.md`; link after page creation)
- **01 — Executive & Detailed Architecture** (Confluence link target: `01-executive-architecture.md`; link after page creation)
- **02 — Deployment Model** (Confluence link target: `02-phase1-deployment-model.md`; link after page creation)
- **03 — AWS Prerequisites** (Confluence link target: `03-phase2-aws-prerequisites.md`; link after page creation)
- **04 — Argo CD & GitOps** (Confluence link target: `04-phase3-argocd-gitops.md`; link after page creation)
- **05 — Platform and Observability** (Confluence link target: `05-phase4-platform-observability.md`; link after page creation)
- **06 — Runtime Deployment** (Confluence link target: `06-phase5-runtime-deployment.md`; link after page creation)
- **07 — Monitor and Final Acceptance** (Confluence link target: `07-phase6-monitor-acceptance.md`; link after page creation)
- **09 — Operations, Troubleshooting & Recovery** (Confluence link target: `09-operations-troubleshooting-recovery.md`; link after page creation) 
- **10 — POC Results & Production Readiness** (Confluence link target: `10-poc-results-production-readiness.md`; link after page creation) 

### 14.4 Revision and approval

| Version | Date | Change | Approval |
| --- | --- | --- | --- |
| **1.0** | 06-Nov-2026 | Complete source-backed CDC test documentation with SQL statements, 3 diagrams, row and process statistics, screenshot register, runbook and acceptance boundary | Engineering draft, DBA/security approval and original evidence pending |


---

*This page documents an already performed synthetic POC validation; it is not authorization to execute DML, manipulate GoldenGate processes, drop logical slots, delete trails, replay checkpoints or perform a production cutover.*


