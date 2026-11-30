# Rovo → corporate Confluence migration and link-conversion specification

> **Status:** Rovo import preparation for an **existing Confluence overview page**, with approved child-page creation and corporate diagram attachments pending. Do not publish by blindly copying GitHub links.

## Objective and boundaries

Use the already-created Confluence overview page as the **existing parent**; reconcile its content against `docs/00-overview.md` rather than creating a duplicate. Create child pages for the remaining ten numbered chapters (`docs/01-*.md` through `docs/10-*.md`). Treat `README.md` as a navigation/context source, not as a second parent page. Retain complete technical text, commands, tables, figures, explicit evidence status, production **NO-GO** decision, and operational caveats. Also migrate the evidence register and publication support pages as appropriate. **Never** present a conceptual diagram as a test screenshot. Neither the reference Oracle GoldenGate 19c PROD/DR system nor production data were migrated in the DEV POC.

### Link audit (2026-11-30, `main`)

- **16 Markdown files** inspected: `README.md`, 11 numbered chapters, four publication/evidence support files.
- **0 explicit personal GitHub URLs** containing `github.com/nvkasun` in the Markdown source. **339 relative Markdown links** were originally present and resolved to the personal repository on GitHub. They are now **non-clickable labels** in the staging source, with complete original targets retained in `ROVO_LINK_TARGET_REGISTER.md`.
- **132 original local in-page Markdown links** (`#...`) are now non-clickable labels; restore them from `ROVO_LINK_TARGET_REGISTER.md` when importing into Confluence.
- **14 references** to the verified *corporate implementation* GitHub URL `https://github.com/AbuDhabiCommercialBank/goldengate-eks-app`: **retain these**, subject to normal corporate access policy. They are not the personal documentation-repository URL.
- **128 Google Drive URL occurrences** (thumbnail / diagram-source / folder references); they are external hosting dependencies and should be replaced by approved **Confluence page attachments**, keeping the original diagram captions and corresponding provenance records.
- **Localhost URLs** (for example `127.0.0.1:8080/healthz`) are command examples, not personal links: **retain verbatim**.

## Confirmed destination and publication decisions

The user confirmed the destination in corporate Confluence: **ADCB Technology Services** space, **Exploration 3.0.0** folder, and the existing page titled **Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation**. This **existing page is the sole parent**; do not duplicate it or introduce a new parent page. The exact Confluence site URL, folder and parent page IDs are supplied *directly to Rovo within the corporate environment*, and **must not be committed to this public repository**.

No corporate documentation GitHub repository exists or is required. The personal repository is an import source only. Final cross-document links must use the actual internal Confluence page URLs/IDs, never the personal GitHub source path.

**Diagrams:** the user selected **approved native Confluence attachments**. See [CONFLUENCE_DIAGRAM_ATTACHMENTS.md](CONFLUENCE_DIAGRAM_ATTACHMENTS.md) for the 40-image mapping and review sequence. Keep the existing external thumbnails in this GitHub staging source to preserve preview visibility; do not carry them into final Confluence publication.

Before migrating, obtain directly within corporate Confluence:

- Edit permission for the existing overview parent page and permission to create its children;
- Publishing classification, diagram approval, and secure transfer mechanism;
- Actual child page URLs/IDs returned from Confluence after creation;
- Approved, redacted screenshots identified in the evidence register.

## Source-file → Confluence page map

**The parent already exists.** Review it first, create only the ten missing technical children (01–10), and optionally create support pages as children. Check for existing pages by title and parent before any creation. Use actual page URLs returned by Confluence, not guessed slugs.

| GitHub Markdown source | Target Confluence page title |
| --- | --- |
| `README.md` | Reference/navigation only: **do not create another parent page** |
| `docs/00-overview.md` | **Existing parent:** Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation. Compare the existing content with this source; preserve existing approvals, edit only by authorized review; never create a duplicate. |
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



## Link restoration register — mandatory

All **471** relative/anchor links in the 16 original Markdown documents have been changed to **non-clickable text labels** in the GitHub staging source, so hovering over cross-page labels no longer resolves them back to the personal GitHub account. Their exact original targets, labels, originating files, and original line numbers are preserved in [ROVO_LINK_TARGET_REGISTER.md](ROVO_LINK_TARGET_REGISTER.md). **Rovo must use this register to reconstruct native internal Confluence links** after destination pages exist. Simply importing text labels without rebuilding links is not a complete migration. The register itself is an internal migration aid and is not one of the technical chapters.

**GitHub preview limitation:** These former navigation labels are intentionally non-clickable *in this repository*. The 14 corporate implementation source URLs stay clickable, and hosted images still render in GitHub for staging only; in corporate Confluence, replace approved images with native attachments. A GitHub source location (browser address bar) will still show the personal repository; only the *content links* have been neutralized.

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

> You are migrating an existing bank engineering handover into a **pre-existing** corporate Confluence parent page in **ADCB Technology Services / Exploration 3.0.0**. The existing parent is **Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation**. Do not create or rename it, and do not overwrite its contents without review. Reconcile the parent against `docs/00-overview.md`; use `README.md` only as navigation/context. For each `docs/01-*.md` through `docs/10-*.md`, check whether a matching child already exists; create a child page only if missing. Fully read one chapter at a time. Preserve every technical paragraph, code block, command, table, security warning, diagram caption and evidence status. Never summarize or invent content. Preserve the production **NO-GO**, synthetic CDC scope, and difference between implemented, observed, and pending. When converting relative Markdown links, use **actual destination Confluence page IDs**; never GitHub source links, guessed URLs or literal `.md` file paths. Turn in-page Markdown anchors into working Confluence heading links. Preserve approved corporate implementation-repository references. Use `CONFLUENCE_DIAGRAM_ATTACHMENTS.md` to match approved 40 diagrams and `docs/EVIDENCE_REGISTER.md` for separately reviewed genuine screenshots. Attach approved PNGs natively; if not approved/available, mark image pending without deleting captions. Create drafts for review. Report title, source file, resulting URL, content completeness, link validation and attachment blockers after each draft. Do not claim publication or sign-off before authorization.

### Two-pass publication plan

**Pass 1: Page inventory and content import.** Confirm parent exists and matches `docs/00-overview.md` (record differences, do not replace approved content). Search for existing child titles to prevent duplication. Create/review 01–10 children under the existing parent. Create supporting register/guide pages only if approved. Record actual Confluence page IDs in a **corporate-only** mapping.

**Pass 2: Native links and assets.** After all page IDs exist, revisit every page and translate cross-page relative references into true Confluence links; check local headings, diagrams, attachment access and evidence disclaimers. Do not publish until the validation checklist is complete.

## Required post-import checks

- The **existing parent** represents `docs/00-overview.md` without duplication; `README.md` is navigation/context only; the ten chapters 01–10 have exactly one child page each; any approved support files have separate pages. No dropped sections, code blocks, lists, tables or warnings.
- All inter-page navigation points into **corporate Confluence** and each heading-anchor resolves as intended.
- No Confluence page contains a link back to `github.com/nvkasun` or `raw.githubusercontent.com/nvkasun`, including link targets produced by copy/paste.
- Corporate application repository source links are intentionally retained and access-tested by authorized reviewers.
- Figures and captions correspond to the originals and **approved** attachments render for target-space readers, not merely the author.
- The original evidence classification and production **NO-GO** remain unchanged.
- Publication guide, evidence register, and formal bank review status remain visible and accurate.
- Record the actual corporate URL for each resulting page in an approved internal registry; do **not** put restricted corporate URLs into this public GitHub repository without authorization.

## Why this is a separate migration specification

The public GitHub repository must remain readable with its relative links intact. Replacing source Markdown links with unprovided private corporate Confluence URLs would both break GitHub navigation and potentially publish confidential addresses. Make destination-link changes **inside Confluence**, where page IDs and permissions are authoritative.
