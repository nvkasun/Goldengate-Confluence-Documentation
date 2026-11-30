# Rovo import source — use these files, not the original docs directory

This directory is a **complete, separate Confluence import copy** of the original technical Markdown documentation. The original GitHub `README.md` and `docs/` remain unchanged and navigable. **Use the files in this `confluence-import/` directory for Rovo**, not the original GitHub-rendered pages.

## Target

- Space: ADCB Technology Services; folder: Exploration 3.0.0.
- **Existing parent overview**: Oracle GoldenGate on AWS EKS - Architecture, Automation and Implementation. Use `confluence-import/docs/00-overview.md` as the parent-page review source. **Do not create a duplicate parent**.
- Create only missing child pages from `confluence-import/docs/01-*.md` through `confluence-import/docs/10-*.md` (10 main technical child chapters).
- `confluence-import/SOURCE_README.md` is a **context/navigation source**, not an additional parent page.
- Create supporting register pages if permitted; otherwise preserve as Rovo reference.
- Do not assume Confluence page IDs for children before their actual creation.

## Link and image safety

Every original link to a relative `.md`, same-page `#anchor`, SVG or diagrams directory was converted in this import copy to a **readable label followed by its original target** in parentheses, not a clickable GitHub link. This avoids link destinations resolving to `github.com/nvkasun` when Rovo copies the content.

**These markers are instructions, not final publication text**: Rovo must convert the markers into **native Confluence page/heading/attachment links** using actual target page IDs after the pages are created. If a page/attachment is not available, leave the issue pending for review, not an invented URL.

External diagram PNG embeds are replaced with **approved Confluence attachment pending** markers. The original captions and explanation remain. Use `CONFLUENCE_DIAGRAM_ATTACHMENTS.md` at repository root for the SVG/PNG mapping. Transfer approved images through the corporate process and attach them natively. The source repository's Google Drive previews are **not** permanent corporate documentation assets.

Existing corporate code source links to `https://github.com/AbuDhabiCommercialBank/goldengate-eks-app` remain intentional. Localhost examples and operational command content remain unchanged.

## Required Rovo workflow

1. Verify complete access to all Markdown files and the **existing** Confluence parent. If Rovo cannot read raw content, provide the exact import-copy Markdown content directly.
2. Compare parent against `docs/00-overview.md`; do not overwrite it without review.
3. Create/review each missing 01–10 child page with all technical text, headings, tables, code blocks, security cautions and evidence limitations intact.
4. With all real Confluence destination page IDs known, translate **every** `Confluence link target: ...` marker into an actual internal link and every diagram placeholder into an approved attachment.
5. Check every internal destination, heading anchor, diagram, figure caption, and code block, including read permissions for normal intended readers.
6. Preserve the documented DEV POC evidence limitations and production **NO-GO**. Do not promote implementation to tested or claim approval.
7. Report unresolved references; do not publish a page containing unfinished migration placeholders.

**External links:** Corporate implementation repository URLs are not personal documentation links. Do not rewrite those.

## Content integrity

Only links and image embed markup are converted for this import copy. Technical narrative is sourced from original Markdown, not regenerated. Do not use this staging copy to infer Confluence publication success.
