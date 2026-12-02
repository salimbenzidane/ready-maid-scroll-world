# Readymaid Approved V2 Homepage Production Baseline

Source of truth: accepted GitHub main in `salimbenzidane/ready-maid-scroll-world`; visual reference: approved Readymaid three-section homepage, confirmed by owner on 22 Nov 2026. This document supersedes the previous locked Meet DUKE landing-page design for the root homepage only. Protected main and existing deployment checks remain authoritative.

## Locked approved website

- Keep the three major homepage sections, responsive English/Chinese/Bahasa Melayu behavior, approved gradient Readymaid R logo, original 17 video files and original customer interview.
- Preserve the current premium native HTML/CSS compliance footer without flattening it to a photo or adding invisible click rectangles.
- JTKSM 432 Licence C renewed until 30 Nov 2028; legal operator Agensi Pekerjaan Expert Sdn. Bhd.
- All Readymaid WhatsApp destinations point to 601115556666.
- FAQ wording: 2-year warranty covers Maid runaway only; customers contact Readymaid for the full terms and written agreement.
- Homepage metadata, social preview, crawl directives, canonical, structured data and the existing GA4 WhatsApp-click event remain operational.
- The original old landing-page visual is retired. Do not reinsert it under another homepage URL.

## Retained SEO project

- Keep all 47 existing sitemap URLs and their target pages on readymaid.my, including 26 current guide articles and service/location pages.
- Keep `/refund-policy/`, `/fees-payment-replacement-policy/`, `/licence-company-verification/`, `/contact-ready-maid/`, `/domestic-helper-faq/` live, indexable, and internally linked.
- Keep refund and fees pages visible through the homepage footer, with mutually consistent business information.
- Following the owner's 2 December 2026 decision to discontinue all routine SEO automation after removal of the self-hosted CI containers, retire the two existing SEO workflows by reversible deactivation only under the exact reviewed procedure below. Stop scheduled Search Console collection, research, validation/publishing orchestration, broker execution and CI dispatch; keep the existing website, Search Console property, historical SEO data, stored publish runs, evidence and rollback configurations intact. Manual SEO research and content preparation may use existing Obsidian instructions when requested. This change grants no website publication, content modification, new deployment route, database write, service deletion, new infrastructure or change to unrelated workflows. Existing website source and release checks remain unchanged.
- Old root `styles.css` and `script.js` remain for legacy SEO pages. Approved new-home assets are namespaced under `/site-v2/`.
- No catch-all rewrite/proxy to the historical Vercel deployment.

## Exact full SEO automation retirement for independent review

This supersedes the earlier partial publishing pause procedure only for retirement of RM-SEO-001-SORO-AUTOPILOT (QcVSotVBO4vut9UK) and RM-SEO-002-SORO-LOCAL-DISPATCH (fsCBFnt4tzlwYzeN). Owner direction: discontinue all routine SEO automation, not just publishing. Source review and acceptance are required before runtime execution; this proposal does not itself claim that either workflow has been deactivated. Use only the existing authenticated Readymaid Plugin's bounded n8n workflow state/read operations. No new API key, direct Bash, root shell, database mutation, new workflow, CI runner or service is needed for the runtime state change.

1. Read back both exact workflow IDs, names, active definitions, current version IDs and active states; reconcile any changed definition before execution. Preserve the existing configuration/version history and confirm the two original states can be restored through the bounded activation operation. Verify no unrelated legitimate consumer still requires these workflows. Verify the last broker result and current known publish-run state, and inspect unfinished n8n executions and GitHub worker jobs. Do not deactivate while a legitimate publishing run or other workload is active or its state is ambiguous. Preserve all historical and pending data and report any unresolved work.
2. Once independently reviewed and with no active required publishing work, deactivate RM-SEO-002 first and RM-SEO-001 immediately afterwards. Verify exact inactive state after each action. Do not alter any node, credential, trigger definition, execution history or database record. The previous requirement for a real eligible publishing handoff does not apply to full deactivation: no new publishing run or synthetic publishing input should be created. Recheck unfinished executions and the last pre-deactivation execution for newly created publish state. If an unresolved execution or unexpected side effect is found, stop and preserve evidence; restore prior active states only if safe and necessary to avoid a partial unintended interruption, and report the exact failure.
3. The already queued obsolete SEO worker identified in preflight must be handled separately from n8n deactivation. Only after confirming it is an exact SEO dispatch with no running job, no claimed publish lease and no legitimate pending publication, allow cancellation of that exact unstarted job under the independently reviewed owner-approved retirement scope. Preserve its run record. Never cancel any active publication, unrelated job, or release check, and never delete historical executions or edit pending publish records. Verify no new SEO dispatch or publish-run creation occurs after retirement. Keep the existing broker proxy/container and all data intact; the inactive autopilot's scheduled and webhook execution paths are intentionally retired.
4. Verify both workflows inactive, no unfinished or newly dispatched SEO work, no unresolved stranded publish work, unchanged unrelated workflow inventory, existing website availability, and continued existing business services and AI Memory access. Report scheduled Search Console collection and broker execution intentionally stopped; the Google Search Console property and website indexing are not deleted or changed. If exact live readback is unavailable, report incomplete retirement rather than claiming PASS. Keep recoverable workflow definitions, historical data and all existing security/release controls. Record verified results in existing Readymaid AI Memory.

## Release policy

Production requires: approved source review; new V2 guard and SEO audit passing; VPS desktop/mobile EN/ZH/MS browser evidence; 17 media paths playable; contact conversion event verification; indexed URL preservation; checked authority-emblem use; rollback identity; deployed site readback. No green assertion from a static ZIP alone.

Protected V2 file hashes are recorded in `config/meet-duke-baseline.json` (the old path is retained solely so the existing release gate can reuse its configuration filename). A baseline change must follow owner-approved visual QA and normal protected-code review.
