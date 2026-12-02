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

## Release policy

Production requires: approved source review; new V2 guard and SEO audit passing; VPS desktop/mobile EN/ZH/MS browser evidence; 17 media paths playable; contact conversion event verification; indexed URL preservation; checked authority-emblem use; rollback identity; deployed site readback. No green assertion from a static ZIP alone.

Protected V2 file hashes are recorded in `config/meet-duke-baseline.json` (the old path is retained solely so the existing release gate can reuse its configuration filename). A baseline change must follow owner-approved visual QA and normal protected-code review.
