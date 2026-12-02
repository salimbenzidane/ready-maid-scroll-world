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
- Following the owner-directed CI retirement, automatic guide publishing may be paused at the existing publish handoff in RM-SEO-001-SORO-AUTOPILOT and by retiring the existing 15-minute RM-SEO-002-SORO-LOCAL-DISPATCH, after independent review of the exact bounded runtime change. Leave Search Console collection, research, content-contract validation and the existing broker operational. A paused publish handoff must not create or dispatch new publish runs, must preserve the validated contract and explicitly report publishing paused, and must not report a live publication. Verify that the existing broker reports no active run and GitHub has no required queued or in-progress publishing jobs before the pause; recheck both after the handoff is paused and before disabling the dispatcher. Preserve existing runs and evidence; do not cancel or rewrite them. No new workflow, service or alternate executor. Preserve existing Search Console collection, SEO evidence, pending publish state and the approved website; do not delete the shared SEO broker or data. Routine manual SEO research and content preparation follow the existing Readymaid Obsidian instructions without CI. Retain the deterministic guide-CREATE boundary and all production release checks; manual publication is not authorized until its existing approved CI-free execution path is verified. No duplicate scheduler, alternate CMS or new infrastructure. This change does not itself authorize runner deletion or disable any live workflow.
- Old root `styles.css` and `script.js` remain for legacy SEO pages. Approved new-home assets are namespaced under `/site-v2/`.
- No catch-all rewrite/proxy to the historical Vercel deployment.

## Exact publishing pause for independent review

Use only the existing Readymaid Plugin bounded n8n workflow operations for RM-SEO-001-SORO-AUTOPILOT (QcVSotVBO4vut9UK) and RM-SEO-002-SORO-LOCAL-DISPATCH (fsCBFnt4tzlwYzeN). Reviewed live autopilot identity: updatedAt 2026-10-06T03:21:44.747Z; draft and active version 46944009-5043-496f-b8e9-376567169094. If the definition or version differs, stop and reconcile before applying. Preserve the exact original definitions and active states in the existing n8n version history and verify they can be restored by the existing bounded operations. Before the maintenance window, confirm the broker has no active or stranded required publish run, GitHub has no required queued/in-progress publishing job, and a safe real eligible handoff can be exercised without inventing data. If any prerequisite cannot be established, leave both workflows unchanged.

For a short, reversible maintenance window only, temporarily deactivate the dispatcher first to stop new worker dispatches, verify its inactive state and absence of in-flight dispatch executions and required GitHub jobs, then temporarily deactivate the autopilot to prevent new triggers while changing its existing handoff. Verify both inactive and no running, queued, waiting, or otherwise unfinished executions of either workflow that could continue with the old definition. If quiescence cannot be established, restore the original active states without modifying either definition. Inspect the final pre-pause executions for any newly created publish run; if one may have been created, restore both original active states and let existing publishing reconcile before trying again. Preserve all execution history; do not forcibly cancel jobs. No permanent interruption of the broker, learning or Search Console collection is authorized.

Change only the jsCode of existing node rm-seo-build-publish-run (Build SEO Publish Run) and remove its sole outbound main connection to Create SEO Publish Run. Preserve the node identity, its inbound connection from Monthly CREATE Capacity? true output, other nodes, credentials, settings, and disconnected downstream branch. The replacement code is:

```js
const s=$input.first().json;
return [{json:{...s,status:'PAUSED',phase:'PUBLISH_HANDOFF',reason_code:'CI_RETIREMENT_PUBLISHING_PAUSED',next_action:'NONE',terminal:true,published:false,publish_run_id:null}}];
```

After temporary deactivation, re-read both definitions and compare to the reviewed versions (allow only activation metadata changes). Use the exact current expected-updatedAt check, update the now-inactive autopilot without publishing, verify the only definition changes are the reviewed jsCode and outgoing edge, then reactivate it through the existing bounded operation and verify the active version. Restore dispatcher activation for the real verification window so any existing publish work is not stranded. Verify the live graph has no path from the paused handoff to Create SEO Publish Run; a real eligible handoff reports PAUSED without creating a publish run; existing Search Console collection, learning and broker remain available. Do not invent production inputs or create a live publication to test the pause. Recheck the broker and the absence of required queued/in-progress jobs and unfinished dispatch executions before permanently deactivating only the dispatcher. Verify dispatcher inactive, autopilot active, and no stranded publish work.

If any required verification is blocked, unavailable, or fails after the definition change (including no eligible handoff), do not leave an unverified pause in production: use the same bounded operations to restore the preserved original autopilot definition, including the original jsCode and outgoing edge, under a quiescent maintenance window, then restore both original active states and verify exact active definition readback and the original broker/dispatcher operation. If rollback itself cannot be verified, report the exact failure and preserve evidence; do not claim completion or delete any runner. Preserve rollback and source history. No workflow deletion, new workflow, direct database write, website publication, or runner removal is authorized. Independent review of this exact runtime proposal and policy is required before execution.

## Release policy

Production requires: approved source review; new V2 guard and SEO audit passing; VPS desktop/mobile EN/ZH/MS browser evidence; 17 media paths playable; contact conversion event verification; indexed URL preservation; checked authority-emblem use; rollback identity; deployed site readback. No green assertion from a static ZIP alone.

Protected V2 file hashes are recorded in `config/meet-duke-baseline.json` (the old path is retained solely so the existing release gate can reuse its configuration filename). A baseline change must follow owner-approved visual QA and normal protected-code review.
