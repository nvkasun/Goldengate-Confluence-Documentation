# Confluence diagram attachment manifest

**Publishing destination:** Existing approved corporate overview page is the parent; chapters 01–10 are child pages in the existing Exploration 3.0.0 folder. **Do not add private Confluence URL or page IDs to this public repository.**

**Source of mapping:** [Original image hosting map](docs/IMAGE_HOSTING_MAP.md). **Status:** all attachments pending classification, approval, transfer and verification. PNG preview copies are currently hosted on external Google Drive, and editable SVG originals exist in `docs/assets/diagrams/`.

## Import process

1. The authorized owner reviews each diagram for appropriate bank classification/redaction and determines whether approved PNG and optionally SVG files may be transferred.
2. Obtain the approved PNG images through permitted corporate transfer; an external image URL alone is **not** an approved attachment. Keep the same base filename shown in the table.
3. Attach approved images to the corresponding Confluence parent or child page; reuse a centrally managed approved attachment only if Confluence permissions and rendering work for all target readers.
4. Replace each original Google Drive thumbnail embedded in the Confluence page with the matching native Confluence image attachment. Retain the original surrounding figure caption, placement and evidence qualification.
5. Resolve linked native SVG references to authorized Confluence attachments (if approved) or a corporate internal diagram-register page. A missing original is a **pending attachment**, not a reason to delete a link.
6. Open every published page as an intended reader, validate image permission, dimensions and readability, and record an approved reviewer. Do not infer approval from image accessibility.

## Attachment manifest — 40 diagram assets

The source-location column contains embedded PNG *image occurrences* within the 12 navigation/content documents, not links from the image register. The original external file-ID mapping remains in the existing `docs/IMAGE_HOSTING_MAP.md` to support approved transfer.

| Original editable SVG | Expected reviewed PNG attachment | Embedded source location(s) | Confluence attachment status |
| --- | --- | --- | --- |
| `diagram-a-current-state.svg` | `diagram-a-current-state.png` | `docs/00-overview.md:76`, `docs/01-executive-architecture.md:89` | Pending approval and attachment |
| `diagram-a9-operations-triage.svg` | `diagram-a9-operations-triage.png` | `docs/09-operations-troubleshooting-recovery.md:119` | Pending approval and attachment |
| `diagram-aa-phase6-six-job-acceptance.svg` | `diagram-aa-phase6-six-job-acceptance.png` | `docs/07-phase6-monitor-acceptance.md:84` | Pending approval and attachment |
| `diagram-ab-phase6-monitor-collector.svg` | `diagram-ab-phase6-monitor-collector.png` | `docs/07-phase6-monitor-acceptance.md:128` | Pending approval and attachment |
| `diagram-ac-phase6-health-classifier.svg` | `diagram-ac-phase6-health-classifier.png` | `docs/07-phase6-monitor-acceptance.md:357` | Pending approval and attachment |
| `diagram-ad-phase6-cloudwatch-gates.svg` | `diagram-ad-phase6-cloudwatch-gates.png` | `docs/07-phase6-monitor-acceptance.md:300` | Pending approval and attachment |
| `diagram-ae-pg-mssql-cdc-as-tested.svg` | `diagram-ae-pg-mssql-cdc-as-tested.png` | `docs/08-pg-to-mssql-replication.md:92` | Pending approval and attachment |
| `diagram-af-cdc-dml-acceptance-sequence.svg` | `diagram-af-cdc-dml-acceptance-sequence.png` | `docs/08-pg-to-mssql-replication.md:236` | Pending approval and attachment |
| `diagram-ag-cdc-evidence-layering.svg` | `diagram-ag-cdc-evidence-layering.png` | `docs/08-pg-to-mssql-replication.md:366` | Pending approval and attachment |
| `diagram-b-aws-eks-as-built.svg` | `diagram-b-aws-eks-as-built.png` | `docs/00-overview.md:99`, `docs/01-executive-architecture.md:142` | Pending approval and attachment |
| `diagram-b9-state-safety.svg` | `diagram-b9-state-safety.png` | `docs/09-operations-troubleshooting-recovery.md:285` | Pending approval and attachment |
| `diagram-c-postgresql-mssql-cdc.svg` | `diagram-c-postgresql-mssql-cdc.png` | `README.md:35`, `docs/00-overview.md:172`, `docs/01-executive-architecture.md:382` | Pending approval and attachment |
| `diagram-c9-recovery-decision.svg` | `diagram-c9-recovery-decision.png` | `docs/09-operations-troubleshooting-recovery.md:507` | Pending approval and attachment |
| `diagram-d-artifact-delivery.svg` | `diagram-d-artifact-delivery.png` | `docs/00-overview.md:157`, `docs/01-executive-architecture.md:316` | Pending approval and attachment |
| `diagram-d9-operational-observability.svg` | `diagram-d9-operational-observability.png` | `docs/09-operations-troubleshooting-recovery.md:426` | Pending approval and attachment |
| `diagram-e-security-observability.svg` | `diagram-e-security-observability.png` | `docs/00-overview.md:208`, `docs/01-executive-architecture.md:424` | Pending approval and attachment |
| `diagram-e10-poc-evidence-ladder.svg` | `diagram-e10-poc-evidence-ladder.png` | `docs/10-poc-results-production-readiness.md:117` | Pending approval and attachment |
| `diagram-f-six-phase-main.svg` | `diagram-f-six-phase-main.png` | `README.md:15`, `docs/00-overview.md:256` | Pending approval and attachment |
| `diagram-f10-readiness-decision.svg` | `diagram-f10-readiness-decision.png` | `docs/10-poc-results-production-readiness.md:232` | Pending approval and attachment |
| `diagram-g-account-boundaries.svg` | `diagram-g-account-boundaries.png` | `docs/01-executive-architecture.md:172` | Pending approval and attachment |
| `diagram-g10-remediation-workstreams.svg` | `diagram-g10-remediation-workstreams.png` | `docs/10-poc-results-production-readiness.md:364` | Pending approval and attachment |
| `diagram-h-runtime-persistence.svg` | `diagram-h-runtime-persistence.png` | `docs/01-executive-architecture.md:217` | Pending approval and attachment |
| `diagram-i-control-trust-telemetry.svg` | `diagram-i-control-trust-telemetry.png` | `docs/01-executive-architecture.md:327` | Pending approval and attachment |
| `diagram-j-phase1-validation-flow.svg` | `diagram-j-phase1-validation-flow.png` | `docs/02-phase1-deployment-model.md:58` | Pending approval and attachment |
| `diagram-k-runtime-discovery.svg` | `diagram-k-runtime-discovery.png` | `docs/02-phase1-deployment-model.md:148` | Pending approval and attachment |
| `diagram-l-phase1-efs-safety.svg` | `diagram-l-phase1-efs-safety.png` | `docs/02-phase1-deployment-model.md:292` | Pending approval and attachment |
| `diagram-m-phase2-resource-ownership.svg` | `diagram-m-phase2-resource-ownership.png` | `docs/03-phase2-aws-prerequisites.md:95` | Pending approval and attachment |
| `diagram-n-phase2-terraform-control.svg` | `diagram-n-phase2-terraform-control.png` | `docs/03-phase2-aws-prerequisites.md:124` | Pending approval and attachment |
| `diagram-o-phase2-iam-data.svg` | `diagram-o-phase2-iam-data.png` | `docs/03-phase2-aws-prerequisites.md:245` | Pending approval and attachment |
| `diagram-p-phase3-control-flow.svg` | `diagram-p-phase3-control-flow.png` | `docs/04-phase3-argocd-gitops.md:82` | Pending approval and attachment |
| `diagram-q-phase3-oci-private-ecr.svg` | `diagram-q-phase3-oci-private-ecr.png` | `docs/04-phase3-argocd-gitops.md:271` | Pending approval and attachment |
| `diagram-r-phase3-alb-and-drift.svg` | `diagram-r-phase3-alb-and-drift.png` | `docs/04-phase3-argocd-gitops.md:319` | Pending approval and attachment |
| `diagram-s-phase4-seven-job-dag.svg` | `diagram-s-phase4-seven-job-dag.png` | `docs/05-phase4-platform-observability.md:87` | Pending approval and attachment |
| `diagram-t-phase4-fluent-bit-logs.svg` | `diagram-t-phase4-fluent-bit-logs.png` | `docs/05-phase4-platform-observability.md:183` | Pending approval and attachment |
| `diagram-u-phase4-otel-metrics.svg` | `diagram-u-phase4-otel-metrics.png` | `docs/05-phase4-platform-observability.md:261` | Pending approval and attachment |
| `diagram-v-phase4-secrets-identity.svg` | `diagram-v-phase4-secrets-identity.png` | `docs/05-phase4-platform-observability.md:336` | Pending approval and attachment |
| `diagram-w-phase5-runtime-lifecycle.svg` | `diagram-w-phase5-runtime-lifecycle.png` | `docs/06-phase5-runtime-deployment.md:93` | Pending approval and attachment |
| `diagram-x-phase5-statefulset-anatomy.svg` | `diagram-x-phase5-statefulset-anatomy.png` | `docs/06-phase5-runtime-deployment.md:210` | Pending approval and attachment |
| `diagram-y-phase5-efs-preservation.svg` | `diagram-y-phase5-efs-preservation.png` | `docs/06-phase5-runtime-deployment.md:265` | Pending approval and attachment |
| `diagram-z-phase5-ca-identity.svg` | `diagram-z-phase5-ca-identity.png` | `docs/06-phase5-runtime-deployment.md:396` | Pending approval and attachment |

## Separate operational evidence

Architecture diagrams are **not** actual test screenshots. The real evidence list, pending approvals and accepted proof boundaries are in [Evidence Register](docs/EVIDENCE_REGISTER.md). Never create or substitute synthetic screenshots for a real test. Preserve the documented production **NO-GO** and original validation limitations.
