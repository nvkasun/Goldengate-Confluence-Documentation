# Rovo → corporate Confluence migration and link-conversion specification

> **Status:** migration preparation; corporate Confluence destination URLs and approved attachment locations have not yet been supplied. Do not publish by blindly copying GitHub links. This guide is not itself proof of Confluence publication.

## Objective and boundaries

Migrate the content of `README.md` and all 11 numbered `docs/*.md` chapters into a restricted, approved corporate Confluence space using Rovo. Retain complete technical text, commands, tables, figures, explicit evidence status, production **NO-GO** decision, and operational caveats. Also migrate the evidence register and publication support pages as appropriate. **Never** present a conceptual diagram as a test screenshot. Neither the reference Oracle GoldenGate 19c PROD/DR system nor production data were migrated in the DEV POC.

### Link audit (2026-11-30, `main`)

- **16 Markdown files** inspected: `README.md`, 11 numbered chapters, four publication/evidence support files.
- **0 explicit personal GitHub URLs** containing `github.com/nvkasun` in the Markdown source. **339 relative Markdown links** can nevertheless resolve back to this personal repository when rendered by GitHub or copied without conversion.
- **132 local in-page Markdown links** (`#...`): remap to the destination Confluence page heading or anchor.
- **14 references** to the verified *corporate implementation* GitHub URL `https://github.com/AbuDhabiCommercialBank/goldengate-eks-app`: **retain these**, subject to normal corporate access policy. They are not the personal documentation-repository URL.
- **128 Google Drive URL occurrences** (thumbnail / diagram-source / folder references); they are external hosting dependencies and should be replaced by approved **Confluence page attachments**, keeping the original diagram captions and corresponding provenance records.
- **Localhost URLs** (for example `127.0.0.1:8080/healthz`) are command examples, not personal links: **retain verbatim**.

## Corporate values to obtain before final conversion

| Input | What is needed | Why |
| --- | --- | --- |
| Corporate Confluence space | Exact `https://<corporate-site>/wiki/spaces/<SPACEKEY>` URL or approved site + space key | Defines publication location |
| Parent page | Canonical corporate Confluence page URL or page ID for **Oracle GoldenGate on AWS EKS — Proof of Concept** | Parent of all chapters |
| Final per-page URLs | URLs or IDs for the 11 chapters and four support pages; generated **after the pages exist** | Replaces all cross-chapter Markdown links without guessing slugs |
| Image attachments | Corporate Confluence attachments (or approved internal asset URLs) for every diagram, mapped from `docs/IMAGE_HOSTING_MAP.md` and `docs/assets/diagrams/` | Replaces personal/external Google Drive-hosted images |
| Evidence attachments | Approved, reviewed, redacted screenshot attachments tied to `docs/EVIDENCE_REGISTER.md` | Preserves actual evidence versus conceptual illustrations |
| Repository of record for docs (optional) | Approved corporate documentation repository URL, **if one exists** | Use only for intentionally retained **source-code/editable SVG provenance** links; otherwise use Confluence page/attachments |
| Approval / information classification | Publishing owner and governance requirements | Corporate review, not an inferred approval |

**Do not guess or synthesize corporate URLs.** In particular, a corporate GitHub implementation repository is **not** a substitute for a future corporate Confluence documentation page.

## Source-file → Confluence page map

Publish the parent first, then children under it. Use the final page URL returned by Confluence, not a guessed slug.

| GitHub Markdown source | Target Confluence page title |
| --- | --- |
| `README.md` | Oracle GoldenGate on AWS EKS — Proof of Concept (parent / documentation home) |
| `docs/00-overview.md` | 00 — Solution Overview |
| `docs/01-executive-architecture.md` | 01 — Detailed Architecture |
| `docs/02-phase1-deployment-model.md` | 02 — Phase 1: Deployment Model and Validation |
| `docs/03-phase2-aws-prerequisites.md` | 03 — Phase 2: AWS Infrastructure and Prerequisites |
| `docs/04-phase3-argocd-gitops.md` | 04 — Phase 3: Argo CD and GitOps |
| `docs/05-phase4-platform-observability.md` | 05 — Phase 4: Platform, Security and Observability |
| `docs/06-phase5-runtime-deployment.md` | 06 — Phase 5: GoldenGate Runtime Deployment |
| `docs/07-phase6-monitor-acceptance.md` | 07 — Phase 6: Monitoring and Final Acceptance |
| `docs/08-pg-to-mssql-replication.md` | 08 — PostgreSQL to SQL Server CDC Validation |
| `docs/09-operations-troubleshooting-recovery.md` | 09 — Operations, Troubleshooting and Recovery |
| `docs/10-poc-results-production-readiness.md` | 10 — POC Results and Production Readiness |
| `docs/EVIDENCE_REGISTER.md` | Evidence Register |
| `docs/PUBLICATION_GUIDE.md` | Publication Guide |
| `docs/IMAGE_HOSTING_MAP.md` | Diagram and Image Attachment Register |
| `docs/FINAL_PUBLICATION_QA_2026-11-06.md` | Final Publication QA (2026-11-06) |

## Link-conversion rules

1. **Markdown links to chapter files**: replace `[label](02-phase1-deployment-model.md)`, `[label](docs/02-phase1-deployment-model.md)`, and equivalent relative paths with native Confluence links to the corresponding **created page**. Keep label wording unless minor formatting is necessary. Do **not** preserve GitHub-resolved personal repository URLs.
2. **Links to `README.md` / `../README.md`**: link to the Confluence parent page.
3. **Links to supporting `*.md` files**: link to their corresponding Confluence support pages.
4. **Links to `assets/diagrams/*.svg` or `docs/assets/diagrams/`**: attach approved files to Confluence or point to an approved internal diagram register/attachments, not the personal GitHub path.
5. **Google Drive `thumbnail?id=...` image references**: retain caption and position; upload approved equivalent to Confluence; replace image with Confluence attachment. When no approved image/attachment exists, leave an explicit **image pending** marker for the editor and list the source mapping separately. Never invent an image or silently remove the figure.
6. **Existing GitHub corporate application repository**: preserve `https://github.com/AbuDhabiCommercialBank/goldengate-eks-app` as an implementation-source link.
7. **Local heading links**: convert anchors to working headings on the **same Confluence page**; validate targets.
8. **URLs within code, curl examples, API outputs, and local service addresses**: leave unchanged. They are operational examples, not migration navigation links.
9. **Never publish a placeholder as a live corporate destination**. Unresolved links must be reported in a migration checklist.
10. After creating each page, update links that depend on other pages' newly minted Confluence page IDs. Run a second-pass link audit after all pages are created.

## Rovo operating instructions (copy/paste)

> You are migrating an existing engineering handover, not generating a summary. Read each exact Markdown source fully and create one native corporate Confluence page per source according to this mapping. First confirm complete read access. Publish only to the specified restricted corporate space, with the agreed parent page. Preserve all original technical content, code, tables, evidence caveats, security warnings, diagrams/captions and production-readiness classification. Do not replace missing source content with invented text. Create pages before creating cross-page links so every `.md` navigation link becomes an internal link to the actual Confluence page URL or ID. Never leave a link pointing to `github.com/nvkasun` or to a relative `.md` path. Keep the approved `AbuDhabiCommercialBank/goldengate-eks-app` implementation reference unchanged. Replace externally hosted diagram images only with approved Confluence attachments; report all missing attachments. For each source, output its resulting page URL, headings/sections checked, diagrams/attachments checked, cross-page links checked, and any migration blockers. Prepare drafts for review and do not claim production approval.

## Required post-import checks

- Every source file is represented by exactly one Confluence page, with no dropped sections, code blocks, lists, tables, or warnings.
- All inter-page navigation points into **corporate Confluence** and each heading-anchor resolves as intended.
- No Confluence page contains a link back to `github.com/nvkasun` or `raw.githubusercontent.com/nvkasun`, including link targets produced by copy/paste.
- Corporate application repository source links are intentionally retained and access-tested by authorized reviewers.
- Figures and captions correspond to the originals and **approved** attachments render for target-space readers, not merely the author.
- The original evidence classification and production **NO-GO** remain unchanged.
- Publication guide, evidence register, and formal bank review status remain visible and accurate.
- Record the actual corporate URL for each resulting page in an approved internal registry; do **not** put restricted corporate URLs into this public GitHub repository without authorization.

## Why this is a separate migration specification

The public GitHub repository must remain readable with its relative links intact. Replacing source Markdown links with unprovided private corporate Confluence URLs would both break GitHub navigation and potentially publish confidential addresses. Make destination-link changes **inside Confluence**, where page IDs and permissions are authoritative.
