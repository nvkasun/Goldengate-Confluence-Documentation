# Rovo import prompt — use inside approved corporate Confluence only

**Security:** Do not paste internal Confluence page URLs, IDs, bank-only credentials, restricted AWS resource details or approved evidence screenshots back into this public GitHub repository. Give the existing parent page URL to Rovo **inside corporate Confluence**.

## Context to supply to Rovo in the Confluence session

- Space: **ADCB Technology Services**
- Folder: **Exploration 3.0.0**
- Existing parent page: **Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation**
- Source chapter index: `README.md` and `docs/00-overview.md`
- Source technical chapters: `docs/01-executive-architecture.md` through `docs/10-poc-results-production-readiness.md`
- Support documents: `docs/EVIDENCE_REGISTER.md`, `docs/PUBLICATION_GUIDE.md`, `docs/IMAGE_HOSTING_MAP.md`, `docs/FINAL_PUBLICATION_QA_2026-11-06.md`
- Source repo (transient import source, **not** destination for Confluence links): this GitHub repository
- Migration contract: `ROVO_CONFLUENCE_MIGRATION.md`
- Diagram attachment manifest: `CONFLUENCE_DIAGRAM_ATTACHMENTS.md`



## Link restoration register — mandatory

All **471** relative/anchor links in the 16 original Markdown documents have been changed to **non-clickable text labels** in the GitHub staging source, so hovering over cross-page labels no longer resolves them back to the personal GitHub account. Their exact original targets, labels, originating files, and original line numbers are preserved in [ROVO_LINK_TARGET_REGISTER.md](ROVO_LINK_TARGET_REGISTER.md). **Rovo must use this register to reconstruct native internal Confluence links** after destination pages exist. Simply importing text labels without rebuilding links is not a complete migration. The register itself is an internal migration aid and is not one of the technical chapters.

**GitHub preview limitation:** These former navigation labels are intentionally non-clickable *in this repository*. The 14 corporate implementation source URLs stay clickable, and hosted images still render in GitHub for staging only; in corporate Confluence, replace approved images with native attachments. A GitHub source location (browser address bar) will still show the personal repository; only the *content links* have been neutralized.

## Prompt — first turn: inventory and access test

> Act as an enterprise Confluence documentation migration assistant. The corporate parent page **Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation** already exists under **ADCB Technology Services → Exploration 3.0.0**. I will provide its actual URL in this Confluence session. **Do not create another parent page.**
>
> I am supplying a GitHub documentation source and the migration contract `ROVO_CONFLUENCE_MIGRATION.md` and original-link register `ROVO_LINK_TARGET_REGISTER.md`. Verify you can read the **full raw Markdown** for every numbered chapter and that you have the permissions necessary to read the parent and create child pages. If not, ask for the individual approved Markdown files or raw contents. A repository listing alone is not successful content access.
>
> Inventory the existing parent and its child pages. Report missing pages, likely duplicates, evidence/diagram dependencies and any unsupported formatting. Do not publish or alter existing content during inventory.

## Prompt — second turn: one chapter at a time

> Create or update a **draft** child of the existing Confluence parent from the **complete contents** of `docs/01-executive-architecture.md`. First confirm no same-purpose child exists. Retain every heading, paragraph, table, admonition, diagram caption, code block, technical example and security/evidence limitation without summarizing or correcting source facts.
>
> Replace links to other Markdown documents with an internal Confluence link **only after** its destination page exists and you know its actual page URL or ID. Otherwise record the unresolved destination in a migration checklist without generating a personal GitHub link.
>
> For diagrams, follow `CONFLUENCE_DIAGRAM_ATTACHMENTS.md`: attach only approved images through permitted methods. Preserve figure caption and mark pending if not attached. Do not copy permanent personal Google Drive thumbnails into the final page.
>
> Confirm the resulting page title, draft URL, source filename, sections preserved and outstanding link/image issues. Do not assert anything was published until the editor approves it.

Repeat with chapters 02–10; use the matching source filename for each. Review the existing parent against `docs/00-overview.md`; do not duplicate or silently rewrite it.

## Final turn: link rewrite and QA

> Now that child pages exist, read **ROVO_LINK_TARGET_REGISTER.md** to restore every original cross-page link and heading anchor from its source file, link label and target. Obtain the **real corporate Confluence page IDs** and link every cross-chapter, parent and support-page reference to the correct internal Confluence page. Fix local heading links. Do not leave personal GitHub URLs or `.md` relative links in the Confluence content. Check each diagram attachment against the 40-item manifest and each evidence request against the evidence register. Preserve the no-production-approval / production NO-GO conclusion and any pending security and recovery validation. Return a per-page QA checklist and unresolved issues; do not claim approval without the named corporate reviewer.

## Expected page hierarchy

```text
Exploration 3.0.0  [existing folder]
└── Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation [EXISTING parent]
    ├── 01 — Detailed Architecture
    ├── 02 — Phase 1: Deployment Model and Validation
    ├── 03 — Phase 2: AWS Infrastructure and Prerequisites
    ├── 04 — Phase 3: Argo CD and GitOps
    ├── 05 — Phase 4: Platform, Security and Observability
    ├── 06 — Phase 5: GoldenGate Runtime Deployment
    ├── 07 — Phase 6: Monitoring and Final Acceptance
    ├── 08 — PostgreSQL to SQL Server CDC Validation
    ├── 09 — Operations, Troubleshooting and Recovery
    ├── 10 — POC Results and Production Readiness
    └── Supporting registers/guides [optional, subject to review]
```

**Important:** Rovo capabilities and action permissions depend on the corporate setup; if Rovo cannot create pages or attach assets, use the approved Confluence editor or a bank-authorized API-based importer. Do not report the action as successful unless it actually occurred.
