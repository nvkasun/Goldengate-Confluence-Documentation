# Documentation, evidence and Confluence publication guide

**Audience:** GoldenGate DBAs, DevSecOps, AWS/EKS platform engineers, security/PKI, monitoring operations, solution architects and project reviewers.  
**Baseline:** 06 November 2026. **Status:** documentation authoring standard; formal corporate publication approval pending.

## 1. Write like a Microsoft Learn technical article

Choose one clear purpose for each section: **concept**, **how it works**, **how to verify**, **troubleshooting**, or **reference**. Tell the reader the answer first; then provide context, steps and an expected result.

A recommended section flow:

1. **When to use this information:** the problem, audience and exact scope.
2. **What the architecture does:** a short explanation and a real architecture diagram, with an informative caption.
3. **Prerequisites and permissions:** precise environment, inputs, roles and what the operator must not do.
4. **Procedure:** numbered steps for actions; code blocks for verified commands; never provide unapproved destructive actions as routine copy/paste.
5. **Expected result:** what healthy output or an accepted test actually looks like.
6. **Troubleshoot:** problem, cause, safest first check and escalation owner.
7. **Limitations and next steps:** evidence gaps, version assumptions, further reading and approval requirements.

Explain a new concept once in accessible language, and link to the deeper chapter rather than repeating a long explanation in every page. Use "**canonical**" only when referring to a real authoritative configuration source, and define it as "**one authoritative source of a setting**" on first use.

### Tables versus explanations

Use a **table** only for information that benefits from looking across columns, such as source vs target, actual vs required, acceptance criteria, role/owner, or compatibility options. For other content, prefer:

- A short explanatory paragraph that says *why* the component exists.
- A compact list of named steps or components.
- A focused architecture diagram with a caption explaining the actual flow.
- A concise, approved screenshot from the real environment when it proves an operational state.

Do not duplicate a ten-row reference table from an earlier chapter simply to fill space. Link to the authoritative source chapter.

### Verification and command safety

- Prefer **read-only first** commands, including `kubectl get/describe`, approved SQL `SELECT`, file/manifest validation and JSON status inspection.
- Label **mutating** commands and show their exact DEV-only scope, prerequisites and owner approval.
- Explain *what success means* and the **negative case**; a 200 HTTP response may mean basic liveness only.
- Separate platform readiness from GoldenGate process health and from source-to-target CDC correctness.
- Never claim availability, throughput, RPO/RTO, no-loss, on-call alerts or bank security sign-off without actual evidence.

## 2. Maintain three distinct truth categories

| Category | May be claimed when | Example |
| --- | --- | --- |
| **Designed / proposed** | Only manager's conceptual diagram or reference code supports it | Sidecar alerter or Kafka path |
| **Implemented in source** | A precise code location and reviewed commit support it | Helm PVC has anti-prune annotations |
| **Observed and functionally tested** | Actual run/SQL/GG UI data with date, operator and scope support it | PG→SQL Server synthetic ID1001 INSERT/UPDATE/DELETE |

A README comment can be stale. Favor implementation code for implementation behavior, and *real test evidence* for behavioral success. If a source contains two incompatible statements, document the conflict rather than silently choosing the more positive one.

### Source authority and provenance

The corporate implementation source is [`AbuDhabiCommercialBank/goldengate-eks-app`](https://github.com/AbuDhabiCommercialBank/goldengate-eks-app). The **exact deployed commit SHA** must be obtained from the approved corporate workflow run before formal release sign-off.

The implementation repository's `Infra-repo/` is a **reconstructed/reference copy** of parts of Cloud Factory infrastructure (explicit reconstruction-gap comments exist in `Infra-repo/envs/dev/eks.tf`). Do **not** claim its module blocks are exact, approved or successfully applied corporate infrastructure without original corporate source, plan and state evidence.

The manager's `GoldenGate_EKS_POC_Extracted_Document.docx` and supplied images define the **proposed POC scope**, not an automatically verified implemented design. The manager's sample ZIP is reference-only. Use the code plus live POC evidence to establish actual deployment.

## 3. Use diagrams and screenshots correctly

**Architecture diagram:** can show AWS account boundaries, runtime/controller sequence, CSI/EFS data flow, process topology, or monitoring relationships. Keep versioned native SVG source under `docs/assets/diagrams/`. For the present VDR reading workflow, chapter Markdown embeds matching PNG thumbnails hosted in the designated external Google Drive folder. After copying into the bank's Confluence, attach approved PNGs directly inside Confluence instead of retaining a dependency on public Google Drive links. Give each an informative *Figure* caption stating what is in and out of scope.

**Evidence screenshot:** must be a genuine captured GitHub Actions, AWS/EKS, Argo CD, GoldenGate UI, database query, CloudWatch or monitor screen. Before publication:
1. Confirm screenshot's actual environment, time/timezone, version and observed result.
2. Check the image is consistent with the text and does not depict an earlier failing/intermediate state as final success.
3. Crop or redact according to the bank's classification/approval requirements.
4. Record its image filename, author/owner, validation case and approval reference in the evidence register.
5. Store it in a restricted approved Confluence location, or in `docs/assets/evidence/` if repository access/classification permits.
6. Embed and caption it **only after verifying that the actual file exists and opens**.

**Never create or label an illustration as a real screenshot** and never invent a link to an image that has not been attached.

### Diagram quality gates

Before considering a generated SVG and its hosted PNG copy final:
- One valid `<svg>... </svg>` root and no escaped markup such as `&lt;rect` accidentally embedded in text.
- Correct visible labels, arrows, boundaries and legends, including arrow direction.
- Content fits the viewBox and remains readable at typical Confluence width (ideally verify a rendered screenshot/PNG).
- The figure caption matches **actual deployed** components, not just proposed ones.
- The PNG thumbnail URL points to the correct verified Google Drive file ID, matches the latest SVG and displays after GitHub page rendering. Keep direct SVG source links intact.
- No internal account numbers, IAM role ARNs, credentials or sensitive network map unless specifically approved for the document's classification.

A markup/link check is **not** a substitute for human browser/Confluence visual inspection. Record the reviewer and date.

## 4. Link and navigation standards

- Each page should start with a plain-English overview and a **next action** rather than a wall of metadata.
- Provide one link back to the **Start here / documentation index** (Confluence link target: `../README.md`; link after page creation).
- Use relative Markdown links inside the docs repository and check for broken links/fragment anchors.
- In Confluence, replace relative GitHub Markdown links with approved parent/child Confluence URLs.
- Use descriptive titles; avoid giant, repeated source tables at the beginning of a chapter.
- Keep references to the exact file path and implementation baseline in a concise **Sources and assumptions** section.
- Maintain numbered heading hierarchy (H1 page title; H2 main topics; H3 subsections).

**External hosting notice:** The 40 PNG preview copies currently reside in a publicly link-readable personal Google Drive folder. This is for a short-term VDR viewing/copy workflow only and does not establish bank approval for publishing infrastructure details to the internet. Move approved images into restricted corporate Confluence attachments before final publication.

## 5. Confluence publication gates

The document set is **authored and version-controlled**, but not yet bank-approved or formally published. Publication requires:

- [ ] DBA/cloud/security/architecture reviewers approve technical claims and diagram architecture.
- [ ] The actual corporate workflow run URL and deployed source SHA are attached; no reviewed source baseline SHA is substituted.
- [ ] The original CDC screenshots 20–28 are uploaded and individually verified against their recorded captions.
- [ ] Each figure is inspected in a browser and again in the intended Confluence width/export format.
- [ ] Company-sensitive resource identities, network diagrams, secrets, log contents and SQL data are classified and redacted.
- [ ] Relative links/anchors work after converting to Confluence; screenshots and captions load.
- [ ] Outdated CloudWatch dashboard wording and known code governance findings are tracked by an owner.
- [ ] Open architecture decisions and untested recovery/alert/performance items remain explicitly **pending**.
- [ ] Formal publication owner, classification, revision, review date and approval references are recorded.

**Production go/no-go is a separate decision.** Publishing documentation neither closes production blockers nor authorizes database changes.

---

**Maintenance:** Update this guide when Confluence publishing rules, bank classification controls or repository structure change. Keep the **Evidence attachment register** (Confluence link target: `EVIDENCE_REGISTER.md`; link after page creation) synchronized with real accepted artifacts.
