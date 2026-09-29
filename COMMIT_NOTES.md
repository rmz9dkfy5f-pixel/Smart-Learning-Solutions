# Commit Notes — Smart Learning Solutions

All commits on `main`, newest first. Each entry includes the canonical tag,
commit hash, date, summary, and description.

---

## 2026-09-29 — Replace Plausible With GoatCounter Analytics (v2.31.0)
**Tag:** `v2.31.0__goatcounter-analytics__commit-<pending>` (tag lands on the following
release-records commit, per this repo's convention)
**Commit:** `45b7e4f` · branch `main` · 2026-09-29 · not yet pushed
**Type:** `feat`

**Summary:** feat: replace Plausible with GoatCounter analytics (H-3)

**Description:**
Cloudflare Web Analytics abandoned after a third independent blocker on the same account (Global
API Key endpoint `500`, following the dashboard wizard bug in ADR-020 and the missing token
permission in ADR-023). `src/js/components.js`'s `injectHeadAssets()` swapped to GoatCounter's
`count.js` snippet, same idempotency-guard pattern. `legal/privacy-policy.md` and
`docs/DEPLOYMENT.md`'s CSP updated to match; the doc's stale `Report-Only` label corrected in the
same edit. Live staging Nginx CSP updated separately (server-side, backed up first, `nginx -t`
validated) and the code redeployed via `scripts/deploy-staging.sh` (backup taken first). Verified
live via `curl`: all 10 pages 200, served `components.js` has zero `plausible` references and the
GoatCounter logic, CSP/HSTS/other security headers/`Server: nginx` all correct, forms still on
Web3Forms, internal paths still 404, sibling tenant unaffected. Full detail: `DECISION_LOG.md`
ADR-031.

---

## 2026-09-17 — Merge Hero-Video Branch Into `main` (v2.30.0)
**Tag:** none yet — `v2.30.0` planned, not yet created (see `docs/VERSIONING.md`)
**Commit:** `1fb3647` (merge, two parents) · branch `main` · 2026-09-17 · not yet pushed
**Type:** `merge`

**Summary:** merge: land hero-video branch into main (v2.30.0)

**Description:**
`feat/hero-video-coding-with-robots` (6 commits: `fe82292`, `ff67449`, `d53f911`, `c5cecba`,
`ff0f5c7`, `2a32cc7`; explored to completion 2026-07-24, never merged) merged via a real
`--no-ff` merge commit — no existing hash rewritten. Adds a full-bleed, accessibility-gated video
hero to `workshops.html`. Landed per explicit owner instruction following the client's move to
Wix (`DECISION_LOG.md` ADR-027). 3 conflicts (`DECISION_LOG.md`, `PROGRESS_NOTES.md`, `STATUS.md`)
resolved by keeping both sides' entries. Full detail: `STATUS.md`/`DECISION_LOG.md` ADR-028, same
date.

---

## 2026-09-17 — Record ADR-027, Client Moved to Wix (Temporary)
**Tag:** none (docs-only, no version bump)
**Commit:** `1796c1c` · branch `main` · 2026-09-17 · not yet pushed
**Type:** `docs`

**Summary:** docs: record ADR-027, client moved to Wix (temporary)

**Description:**
A real client decision (Wix, temporarily, until their subscription contract ends) had never been
written into any durable record — found missing after a repo-wide and vault-wide search. Recorded
as `DECISION_LOG.md` ADR-027, closing R-003 and resolving-for-now OD-003. Full detail: `STATUS.md`
same date.

---

## 2026-09-17 — Disposition v3.10.0 Migration Conflict Candidates
**Tag:** none (docs/governance only, no version bump)
**Commit:** `993bea3` · branch `main` · 2026-09-17 · not yet pushed
**Type:** `docs`

**Summary:** docs: disposition v3.10.0 migration conflict candidates

**Description:**
Resolved the one remaining unfinished piece of the v3.10.0 migration: all 8 files preserved under
`.starter-kit/migrations/18d9b002-.../conflicts/`. `AGENTS.md` merged (kept SLS-specific content,
added the kit's operating loop/safety rules/required references/output standard).
`00_MIGRATION_KICKOFF.md`, `ai/prompts/TASK_INTAKE.md`, and `docs/governance/AGENT_RUN_LOG.md`
adopted from the kit wholesale. `PROJECT_RISK_REGISTER.md`, `RELEASE_GATE.md`,
`REPOSITORY_HANDOFF_CONFIG.md`, `REPO_HEALTH_CHECK.md` left untouched — kit candidates were blank
templates with nothing to merge against live's real data. `conflicts/` directory deleted.

Files: `AGENTS.md`, `00_MIGRATION_KICKOFF.md`, `ai/prompts/TASK_INTAKE.md`,
`docs/governance/AGENT_RUN_LOG.md`, `PROGRESS_NOTE.md`, `STATUS.md`, plus deletion of the 8
`conflicts/` files. `starter_kit.cli validate`: PASS, 0 findings, before and after.

---

## 2026-09-17 — Reconcile v3.10.0 Records, Record ADR-026 Trailer Strip
**Tag:** none (docs/governance only, no version bump)
**Commit:** `367bda8` · branch `main` · 2026-09-17 · pushed
**Type:** `docs`

**Summary:** docs: reconcile v3.10.0 records, record ADR-026 trailer strip

**Description:**
Corrected every record that described the 2026-09-16 v3.10.0 session as "local only — not pushed"
at `ca44f3f`/`470f81d` — hashes that never existed on `origin/main`. Added entries for the two
pushed commits (`5ea595b`, `3b3dc11`) that no record mentioned, backfilled the missing 2026-09-16
entry into `PROGRESS_NOTES.md`, and recorded ADR-026 (the AI-attribution trailer strip and
force-push that produced this session's final hashes).

Files: `STATUS.md`, `PROGRESS_NOTE.md`, `PROGRESS_NOTES.md`, `COMMIT_NOTES.md`, `DECISION_LOG.md`,
`PLAN.md`, `plans/2026-09-17-record-reconciliation.md`.

*(Hash backfilled by the follow-up commit below, matching this repo's established pattern — see
`a3a291a`, "docs: backfill real commit hashes after history rewrite", and `95015c4`.)*

---

## 2026-09-17 — Add Anthony's MacBook Pro to Snapshot Destination Table
**Tag:** none (docs only, no version bump)
**Commit:** `3b3dc11` · branch `main` · 2026-09-17 · pushed
**Hash lineage:** `8fb709c` (published from Anthony's MacBook Pro) → `3b3dc11` (final, after ADR-026 trailer strip)
**Type:** `docs`

**Summary:** docs: add Anthony's MacBook Pro to snapshot destination table

**Description:**
Authored on Anthony's MacBook Pro during its own session-end run and pushed at 01:30 EDT. A
session-end super-prompt run there found that machine's `ComputerName` matched no row in
`docs/governance/REPOSITORY_HANDOFF_CONFIG.md`'s Snapshot Destination table, despite operating
under the same `/Users/ant/` account as the "Ant's MacBook Air" row; the owner confirmed it is a
genuinely distinct machine and confirmed the same destination path.

Recorded here by the 2026-09-17 reconciliation session on the 5950X, which encountered this commit
when `--force-with-lease` correctly rejected its first push. Incorporated into that session's
rewrite rather than clobbered — content preserved byte-for-byte.

---

## 2026-09-16 — Closeout Records for v3.10.0 Starter Kit Installation
**Tag:** none (docs only, no version bump)
**Commit:** `5ea595b` · branch `main` · 2026-09-16 · pushed
**Hash lineage:** `c809946` (published) → `5ea595b` (final, after ADR-026 trailer strip)
**Type:** `docs`

**Summary:** docs: closeout records for v3.10.0 Starter Kit installation

**Description:**
`STATUS.md`, `PROGRESS_NOTE.md` and `COMMIT_NOTES.md` updated to reflect the v3.4 candidate cleanup
and the v3.10.0 migration. No version bump — docs/governance tooling only, no site content changed.

**Recorded retroactively on 2026-09-17.** No record mentioned this commit at all: it was written on
another machine as that session's own closeout, then pushed, while every record it wrote still
described the work as unpushed. Its message body cites `ca44f3f` and `470f81d`, which were never
published — left as written rather than rewritten, matching the precedent of `a3a291a`
("docs: backfill real commit hashes after history rewrite"), which corrected dead hashes in a
follow-up commit rather than by editing history prose.

---

## 2026-09-16 — Project Starter Kit v3.10.0 Installation
**Tag:** none (docs/governance tooling only, no version bump, matches this repo's convention)
**Commit:** `a51bea6` · branch `main` · 2026-09-16 · pushed
**Hash lineage:** recorded as `470f81d` (never published) → `e9d349d` (published) → `a51bea6` (final, after ADR-026 trailer strip)
**Type:** `docs`

**Summary:** docs: install Project Starter Kit v3.10.0 web_application profile

**Description:**
Applied migration plan `cf9aad4a...` (run `18d9b002-b07d-41f6-99f8-f62c126387c8`) against the
pinned v3.10.0 kit release, via the new `project-starter-kit-invoke` vault skill. 14 v3.4-owned
templates upgraded to v3.10 content; 28 new files created (starter-* skill templates, 3 new
governance docs, 16 `.starter-kit/*.json` state files); 9 pre-existing files (including `AGENTS.md`
and the real `REPOSITORY_HANDOFF_CONFIG.md`) preserved untouched, with v3.10 candidates journaled
for later review rather than merged. `CLAUDE.md` was not part of this profile's plan. Post-apply
`validate`: PASS, 0 findings. Full detail: `PROGRESS_NOTE.md` same date.

---

## 2026-09-16 — Resolve Stalled v3.4 Migration-Review Candidates
**Tag:** none (docs only, no version bump)
**Commit:** `7a425df` · branch `main` · 2026-09-16 · pushed
**Hash lineage:** recorded as `ca44f3f` (never published) → `9e0f0c1` (published) → `7a425df` (final, after ADR-026 trailer strip)
**Type:** `docs`

**Summary:** docs: resolve stalled v3.4 migration-review candidates

**Description:**
The `.v34_migration_review/` candidates (`AGENTS.md.v34-candidate`, `CLAUDE.md.v34-candidate`,
`.DS_Store.v34-candidate`), quarantined during the 2026-06-21 V3.4 base-scaffold install and never
dispositioned, were discarded. Both markdown candidates replaced this repo's real business rules
with generic V3.4 boilerplate carrying none of them. Root `AGENTS.md`/`CLAUDE.md` unchanged.
Unblocked the starter kit's `adopt-audit`/`plan-migration` gate for the v3.10.0 migration
immediately following (see entry above).

---

## 2026-09-04 — Inline Style Cleanup (v2.29.1)
**Tag:** `v2.29.1__inline-style-cleanup__commit-1ddcdfe`
**Commit:** `1ddcdfe` · branch `main` · 2026-09-04
**Type:** `refactor`

**Summary:** refactor(css): move page-specific styles from inline blocks into main.css

**Description:**
Confirmed next task from the 2026-08-17 and 2026-08-31 closeouts (`BACKLOG.md` M-4). `AUDIT.md`'s
finding named 5 affected pages; direct inspection during planning found 7 —
`book.html`/`contact.html` also had inline `<style>` blocks, likely added during the later
v2.23.0 Web3Forms migration, after the audit was written. Owner confirmed (via `AskUserQuestion`)
to widen scope to all 7. Moved each page's page-specific `<style>` block into `src/css/main.css`,
each inserted next to its most related existing section — resolving two pre-existing base/modifier
fragmentations along the way (`.credential-item--photo`, `.format-card:hover ...` already existed
in `main.css` but depended on base classes that lived only inline) — and de-duplicated an identical
`.form-success`/`.form-success.visible` pair `book.html`/`contact.html` had each defined
independently. Removed the resulting empty `<style>` block from all 7 pages; each page's line-6
FOUC-prevention snippet untouched. Bumped the `main.css` cache-busting token
(`?v=mobile-20260619d` → `?v=20260904`) across all 10 pages. Verified via a local Node HTTP server
(`python3` unavailable on this machine) — all 10 pages `200`, moved CSS confirmed serving
correctly; `main.css` brace-balanced (467/467) after growing 2342 → 2723 lines.

**Stats:** 11 files changed (10 HTML files + `src/css/main.css`), 391 insertions(+), 396
deletions(-)

---

## 2026-08-31 — 5950X Workstation Diverged-Clone Remediation + Handoff Config Update (no version bump)
**Tag:** — (none; docs-only, no code change, no release impact per `docs/VERSIONING.md`)
**Commit:** applied in this same push, branch `main` · 2026-08-31
**Type:** `docs`

**Summary:** docs: add 5950X Workstation snapshot-destination row after diverged-clone remediation

**Description:**
This Windows machine's clone had never been audited or updated since 2026-06-17 and had diverged
from `origin/main` (`ahead 59, behind 121`) following the 2026-07-24 `git filter-repo` rewrite.
Remediated entirely via local git operations (backup branch, stash export+drop, forced tag
re-sync, `git reset --hard origin/main`) — no push, no application code touched. The only
repo-tracked file this session changes is `docs/governance/REPOSITORY_HANDOFF_CONFIG.md`: added a
new row to its Snapshot Destination by Machine table for this machine (owner-confirmed
destination), closing the gap that file's own text had flagged for an unmatched machine.

**Stats:** 1 file changed (`docs/governance/REPOSITORY_HANDOFF_CONFIG.md`) + 3 doc files updated
in this same push (`STATUS.md`, `PROGRESS_NOTES.md`, `COMMIT_NOTES.md`)

---

## 2026-08-17, continued — Staging Deploy + Snapshot/Config Housekeeping (no version bump)
**Tag:** — (none; docs/deploy-record only, no code change, no release impact per `docs/VERSIONING.md`)
**Commit:** applied in this same push, branch `main` · 2026-08-17
**Type:** `docs`

**Summary:** docs: record v2.29.0 staging deploy, backfill missing snapshot, add repository handoff config

**Description:**
Owner authorized deploying v2.29.0 to staging (`scripts/deploy-staging.sh`) and asked to clean up
the stale vault `PROJECT.md` repo path/commit-hash (flagged 2026-08-14). Deploy verified via
direct `curl` — robots tags live on all 10 pages, forms/`og:image`/security headers/internal-404s
all unaffected. Two related housekeeping gaps closed while running the repo-push super prompt:
the v2.29.0 canonical snapshot (missed when the tag was first pushed) was created and verified
retroactively; `docs/governance/REPOSITORY_HANDOFF_CONFIG.md` (flagged missing 2026-08-11) was
created with real confirmed values, including a correction that the deploy script's documented
default SSH key (`~/.ssh/jones_vps`) does not exist on this machine — `~/.ssh/id_ed25519` is the
key actually authorized. No application code changed.

**Stats:** 3 files changed (`STATUS.md`, `PROGRESS_NOTES.md`, `COMMIT_NOTES.md`) + 1 new file
(`docs/governance/REPOSITORY_HANDOFF_CONFIG.md`)

---

## 2026-08-17 — Robots Meta Tags (v2.29.0)
**Tag:** `v2.29.0__robots-meta-tags__commit-5b757b4`
**Commit:** `5b757b4` · branch `main` · 2026-08-17
**Type:** `feat`

**Summary:** feat(seo): add explicit robots meta tag to all pages

**Description:**
Confirmed next task from the 2026-08-14 closeout (`HANDOFF_TO_CLAUDE.md`/`BACKLOG.md`/`PLAN.md`
Step 4a). `BACKLOG.md`'s M-9 scope note ("staging/thank-you pages") did not correspond to any real
page in this repo — no thank-you page exists (forms show success via an inline `#form-success`
div, never a redirect; a redirect page was explicitly considered and rejected, `DECISION_LOG.md`
2026-07-22) and staging-noindex is a server-header concern (`docs/DEPLOYMENT.md` §8), not an HTML
one. Owner confirmed (via `AskUserQuestion`) the real scope: follow `AUDIT.md`'s own M-9 finding
verbatim — add `<meta name="robots" content="index, follow">` to all 9 public pages and
`<meta name="robots" content="noindex, nofollow">` to `404.html`. Inserted as a new line
immediately after each page's `<meta name="description">` tag, before `<title>`, matching house
`<head>` conventions exactly. No JS/CSS/nav touched.

**Stats:** 10 HTML files changed (1 line added each) + `BACKLOG.md`, `AUDIT.md`, `CHANGELOG.md`,
`RELEASE_NOTES.md`, `SLICE_REVIEWS.md`, `STATUS.md`, `PLAN.md`, `PROGRESS_NOTE.md`,
`PROGRESS_NOTES.md`

---

## 2026-08-13 — H-3 Cloudflare Retry Paused (no version bump)
**Tag:** — (none; this push will not be tagged — docs/decision-log only, no release impact per
`docs/VERSIONING.md`)
**Commit:** applied in this same push, branch `main` · 2026-08-13
**Type:** `docs`

**Summary:** docs: record second Cloudflare Web Analytics blocker, pause H-3 pending client email access

**Description:**
Owner retried Cloudflare Web Analytics onboarding for H-3 (ADR-020's chosen analytics-provider
swap). The dashboard wizard is still blocked by the same reproducible bug as before. The
documented API bypass (`POST .../rum/site_info`) hit a second, independent blocker: no Web
Analytics/RUM write permission was found in Cloudflare's scoped custom-token picker, and the
Global API Key fallback needs `info@SmartLearningSolutions.org` inbox access the owner doesn't
currently have. Recorded in `DECISION_LOG.md` ADR-023; `BACKLOG.md` H-3 and `PLAN.md` updated to
**paused, not abandoned**. No code changed — Plausible remains the live analytics provider.

**Stats:** 3 files changed (`BACKLOG.md`, `DECISION_LOG.md`, `PLAN.md`) + this push's own doc
records (`STATUS.md`, `PROGRESS_NOTES.md`, `COMMIT_NOTES.md`, `PROGRESS_NOTE.md`)

---

## 2026-08-11 — Real Favicon From Client Logo (v2.28.0)
**Tag:** `v2.28.0__favicon-brand-icon__commit-784d1fc`
**Commit:** `784d1fc` · branch `main` · 2026-08-11
**Type:** `feat`

**Summary:** feat(brand): replace placeholder favicon with real icon from client logo

**Description:**
Replaced the stale placeholder SVG favicon (predates the real logo, color mismatch vs.
`--accent`) across all 10 HTML pages with a real favicon (`src/images/favicon.png`, 32×32) and
apple-touch-icon (`src/images/apple-touch-icon.png`, 180×180), both derived directly from
`src/images/brand-logo-mark.png`. Used pixel-level connected-component analysis to isolate the
kite+figure icon from the surrounding wordmark — a plain rectangular crop bled into the
"Learning" flourish, so components were classified by color/position and reassembled into a
clean, letter-free icon using only real brand pixels. Resolves `docs/DESIGN.md`'s open "Favicon
final? — confirm it matches brand" item.

**Stats:** 12 files changed · 2 files added

---

## 2026-07-24, continued — Git History AI-Attribution Scrub + VPS default_server Hygiene Fix (no version bump)
**Tag:** — (none; hygiene/infra-only, no application code change, no new version)
**Commit:** `a3a291a` (backfill) · `037523c` (this closeout's doc-record commit) · branch `main` · 2026-07-24
**Type:** `chore` (git history) + `fix` (infra)

**Summary:** Removed all AI-attribution mentions from git history across all 6 branches (owner
request), and fixed a shared-VPS nginx `default_server` hygiene gap that caused unmatched
`craftandconscious.com` subdomains to silently serve a different client's app.

**Description:**
- **Git history:** Verified only 13/113 commits on `main` (24 across all 6 branches) carried a
  `Co-Authored-By: Claude Sonnet 5` trailer. Ran `git filter-repo --commit-callback` across all 6
  branches (`main`, `feat/hero-video-coding-with-robots`, `feat/web3forms-integration`,
  `audit/production-readiness`, `fix/mobile-responsive-20260619`, `debug/nginx-404-mac-mini-pull`)
  in one pass: stripped 24 trailers, hand-reworded narrative AI-attribution text in 5 more commits,
  preserved every literal `CLAUDE.md`/`.claude/` reference verbatim. Renamed all 64 hash-suffixed
  tags to their new hashes, discovering and correcting 4 tags with a pre-existing name/target drift
  unrelated to this rewrite (likely an untracked `git tag -f` during real development — e.g.
  `v2.27.0`'s tag name said `commit-1160a69` but actually pointed at a different, later commit).
  Backfilled 329 stale hash references across `CHANGELOG.md`, `RELEASE_NOTES.md`,
  `COMMIT_NOTES.md`, `SLICE_REVIEWS.md`, `PROGRESS_NOTES.md`. Verified byte-identical file trees
  before/after, then force-pushed. Found and removed an unrelated, pre-existing orphaned
  `refs/original/refs/heads/main` backup ref (from some earlier, unrelated rewrite predating this
  session) that was locally retaining old commits — never on GitHub.
- **VPS routing bug:** Root-caused the owner's "Prompt Vault showing instead of our site" report
  to a URL missing the `smart-learning-solutions-` prefix, plus a real underlying hygiene gap: the
  `prompt-vault` vhost had `listen 80 default_server`, making it the HTTP catch-all for the entire
  ~15-site shared VPS. Removed `default_server` from it; added an explicit minimal catch-all
  (`return 444` / `ssl_reject_handshake on`, no cert required). Server-side only, no repo files
  changed.
- See `DECISION_LOG.md` ADR-021 (git history scope/method) and ADR-022 (VPS fix),
  `SLICE_REVIEWS.md` SR-017 (VPS) and SR-018 (git rewrite).

---

## 2026-07-24 — Staging Deploy: v2.27.0 + v2.26.1 (no version bump)
**Tag:** — (none; deploy-only, no code change, no new version — follows this repo's established
precedent for operational-deploy commits, e.g. SR-009, SR-011)
**Commit:** `9f78945` · branch `main` · 2026-07-24
**Type:** `chore` (deploy) + `docs`

**Summary:** Deploy the already-shipped v2.27.0 (logo watermark) and the previously-undeployed
v2.26.1 (H-4 timeout fix) to staging via `scripts/deploy-staging.sh` — the confirmed next task
from the 2026-07-23 closeout.

**Description:**
- Dry-run confirmed staging was stale on exactly the expected files (`about.html`,
  `src/images/brand-logo-lockup-full.png`, `src/js/components.js`) before the real deploy, per the
  proven SR-009 runbook (dry-run → real run → curl-verify).
- Running `ssh`/`rsync` to the VPS's raw IP required disabling Claude Code's default Bash network
  sandbox for those specific commands — the sandbox otherwise times out raw-IP port-22
  connections even though HTTPS to the same host works. Checked the AntBrainOS vault first for
  precedent; none existed either way, so this proceeded only after explicit owner confirmation.
  `LESSONS_LEARNED.md` L-017 added.
- `SLICE_REVIEWS.md` SR-016 added (renumbered from a draft SR-015 after a concurrent session's
  push landed SR-015/ADR-020 for the H-3 analytics work first — same renumber-on-collision
  precedent as ADR-018/SR-012); `STATUS.md`, `PLAN.md`, `PROGRESS_NOTE.md` updated.

**Verified:** Post-deploy `curl` against the live staging URL: `about.html` references
`brand-logo-lockup-full.png` (asset itself `200`); `components.js` contains
`NAVIGATION_TIMEOUT_MS`; all 7 standard pages return `200` (`/404.html` itself correctly still
`404`s, matching SR-011 precedent). Staging now matches `main` HEAD.

---

## 2026-07-23 — H-3 Analytics Swap: Cloudflare Web Analytics Attempted, Blocked (no version bump)
**Tag:** — (none; no code change, no new version)
**Commit:** `7e2af1c` · branch `main` · 2026-07-23
**Type:** `docs`

**Summary:** Document the decision to replace Plausible with a free analytics provider, and the
reproducible Cloudflare Web Analytics onboarding bug that blocked the first attempt

**Description:**
- Resumed the post-H-4 backlog queue; owner decided to replace Plausible ($9/mo) with a free,
  privacy-friendly analytics provider rather than just pin its script URL as H-3 originally scoped
- Compared Google Analytics (rejected — would require a cookie-consent banner and privacy-policy
  rewrite disproportionate to this site's needs), Cloudflare Web Analytics, and GoatCounter; owner
  picked Cloudflare Web Analytics to try first
- Account created under `info@SmartLearningSolutions.org` (matching the Web3Forms account
  convention). Cloudflare's "Add a site" onboarding wizard would not accept a manually-typed
  hostname: rejected as invalid even while visibly present in the field, and clicking the
  hostname dropdown's "No active websites found" element cleared the field entirely — an
  unbreakable loop
- Reproduced identically across Chrome, Brave, and a private/incognito Brave window, ruling out a
  local browser/extension cause. No site or JS-snippet token was ever generated
- No code change made; Plausible remains the live, unchanged analytics provider in
  `src/js/components.js`
- Updated `BACKLOG.md` (H-3 reframed to the provider-swap goal), `DECISION_LOG.md` (new ADR-020),
  `SLICE_REVIEWS.md` (new SR-015), `STATUS.md`, `PLAN.md`

**Verified:** Live, in-session attempt at Cloudflare's actual account-creation and onboarding
flow, with the owner sharing screenshots at each step — the bug was found this way, not assumed.

---

## 2026-07-23 — About Page Logo Watermark (v2.27.0)
**Tag:** `v2.27.0__about-page-logo-watermark__commit-9caee7e`
**Commit:** `bb2d500` · branch `main` · 2026-07-23
**Type:** `feat`

**Summary:** Place the full two-line logo lockup (with the "solutions" swoosh) as a subtle
background watermark on the About page, closing the non-blocking open item flagged at the end of
the v2.26.0 logo session

**Description:**
- No two-line asset existed anywhere in the repo — confirmed via a full-tree filename search. The
  source `pics/Logo/Logo.png.avif` (277×164, alpha) is the full lockup; the shipped single-line
  mark is a top-aligned 277×120 crop that explicitly excludes the swoosh. Exported the full source
  natively via `sips -s format png` to `src/images/brand-logo-lockup-full.png` — no crop needed.
- Owner chose the placement (mission-section watermark, over a CTA-band accent or a fully visible
  hero mark) after reviewing mockups of all three, and chose repo-only scope for this pass
  (staging deploy deferred as a separate follow-up).
- `about.html`: wrapped the mission column in `.about-mission`, added an `aria-hidden` watermark
  `<div>` as its first child, and added CSS following the site's existing
  `.cta-band-orb`/`.audience-photo-bg` decorative-layer pattern. Opacity set to 0.08 — below the
  sitewide 0.09–0.11 convention — because the mission paragraphs' `--text-muted` color already
  sits close to the AA contrast floor independent of this change; confirmed sufficient via visual
  check rather than assumed.
- `DECISION_LOG.md` ADR-019 added (extends ADR-017); `SLICE_REVIEWS.md` SR-014 added; `STATUS.md`,
  `PROGRESS_NOTE.md`, `CHANGELOG.md`, `RELEASE_NOTES.md`, `PLAN.md` updated.

**Verified:** Disposable Playwright script (local static server, real Chromium) across all 10
pages: 200 status, zero console/page errors; new asset loads only on `about.html`; existing
header/footer logo unaffected everywhere. Computed-style check confirmed correct watermark/text
layering and containment within the mission column. Visual check at 375/768/1024/1440px: subtle,
legible, no bleed into the credentials list at any breakpoint. `prefers-reduced-motion` fallback
unaffected.

---

## v2.26.1 — Page-Transition Overlay Timeout Fallback
**Tag:** `v2.26.1__page-transition-overlay-timeout-fallback__commit-e1950fb`
**Commit:** `9a3e13e` · branch `main` · 2026-07-22
**Type:** `fix`

**Summary:** Add a safety timeout to the shared `.is-navigating` page-transition overlay so an
interrupted navigation can't leave the page stuck (2026-07-22)

**Description:**
- Owner-confirmed next task (H-4) from the 2026-07-22 ranked-queue confirmation in `PLAN.md`
- `initPage()` in `src/js/components.js` (shared by all 10 pages) intercepts same-origin link
  clicks, adds `body.is-navigating` (fades in a full-viewport `#page-transition` cover-up per
  `main.css`), sets `overflow: hidden`, then calls `window.location.assign()` after
  `TRANSITION_DELAY_MS`. The class was only ever removed by a `pageshow` listener firing on the
  destination page — an interrupted/failed navigation (offline, stalled load, a
  `location.assign` edge case) had no fallback and would leave the overlay stuck indefinitely
  with scrolling locked
- Added `NAVIGATION_TIMEOUT_MS` (4000ms) module-level constant and a `navigationSafetyTimer`
  started in the click handler, alongside the existing transition-delay timeout, that force-clears
  `.is-navigating` and restores `overflow` if `pageshow` hasn't fired within that window
- The `pageshow` listener now clears the pending safety timer before removing the class, so a
  normal, successful navigation never leaves a dangling timeout running
- No CSS or HTML changes — the overlay markup/styling were already correct; this only guarantees
  the class is always eventually removed

**Verified:** Local static server + a disposable Playwright script. Golden path: normal
navigation via a real link click on `index.html`, `book.html`, and `workshops.html` confirmed
`.is-navigating`/`overflow` are cleared immediately on arrival, no regression. Edge case: aborted
the destination request (`page.route(..., route => route.abort('failed'))`) right after
triggering a real click, confirmed `.is-navigating`/`overflow` remain set immediately after
(overlay correctly shown) and are force-cleared automatically ~4s later by the new safety timer,
rather than staying stuck.

---

## 2026-07-22 — M-7 Closed as Not Applicable (no version bump)
**Tag:** — (none; docs-only, no code change, no new version — follows this repo's established
precedent for housekeeping/tracking-only commits, e.g. SR-008, SR-011)
**Commit:** `b2778f0` · branch `main` · 2026-07-22
**Type:** `docs`

**Summary:** Close `BACKLOG.md` M-7 (`book.html`'s `_next` redirect field) as not applicable — the
field would be inert under the current Web3Forms/AJAX form implementation

**Description:**
- Picked up M-7 as this session's task; scoped it via the Model Selection Gate before
  implementing it as originally written (an `AUDIT.md` finding dating from the Formspree era)
- Found `book.html`/`contact.html` submit via a JS handler that calls `e.preventDefault()` and
  posts to Web3Forms with `fetch()`; success is shown in-page via `#form-success`. No native form
  POST or browser navigation ever occurs, so a `_next`/redirect field would have no observable
  effect even if added
- The literal `_next` hidden field `AUDIT.md`'s original finding described no longer exists in
  `book.html` at all — removed when the form was rebuilt for the Web3Forms/AJAX migration
  (v2.23.0)
- Flagged this to the owner rather than adding a no-op field; owner chose to close the item
  outright rather than pursue a real post-success redirect
- Updated `BACKLOG.md` (M-7 row struck through), `AUDIT.md` (M-7 finding marked closed),
  `DECISION_LOG.md` (new ADR-018), `SLICE_REVIEWS.md` (new SR-012), `STATUS.md`,
  `PROGRESS_NOTE.md`, `PROGRESS_NOTES.md`

**Verified:** Direct source inspection of both forms' submit handlers and hidden-field lists
confirmed no `_next`/redirect field present in either file, and confirmed the
`preventDefault()` + `fetch()` AJAX pattern in both.

---

## 2026-07-22 — Deploy v2.26.0 to Staging + Reference-File Hygiene (no version bump)
**Tag:** — (none; docs/housekeeping-only, no code change, no new version — follows this repo's
established precedent for small governance/tracking-only and operational-deploy commits, e.g.
SR-008)
**Commit:** `cd75f69` · branch `main` · 2026-07-22
**Type:** `chore` (deploy) + `docs`

**Summary:** Deploy the already-shipped v2.26.0 client logo to staging; resolve the other loose
end flagged at that session's close by tracking the unused black-line-art reference file under a
real name

**Description:**
- The client-logo session (v2.26.0, commit `dd36fe6`) had ended with two loose ends explicitly
  flagged rather than silently left: staging hadn't been redeployed, and an unused reference
  file sat untracked. User asked directly to close both out.
- Verified staging was genuinely stale before touching anything, per `LESSONS_LEARNED.md` L-016
  ("a confirmed host is not a confirmed deploy pipeline") — live `components.js` still carried
  the old `E85D1A` SVG fill (2 matches), zero `brand-logo-mark` references, and the new asset
  path 404'd
- Followed `docs/DEPLOYMENT.md` §9/§11 exactly (the same runbook already proven in SR-009): SSH
  `cp -a` backup (`smart-learning-solutions.bak-20260722-090930`) → `scripts/deploy-staging.sh
  --dry-run` (confirmed only the 3 expected changed/new files) → real run → full `curl`
  verification
- Renamed and tracked the unused reference file
  (`pics/Logo/169B49B9-553F-4E10-82BC-E5EE7636C266.jpeg` → `pics/Logo/logo-black-line-art.jpeg`,
  previously untracked under a device-export filename) — owner-confirmed keep-not-delete, since
  it's the higher-resolution (552×351 vs. the 277×164 AVIF actually used) native mono source of
  the design
- `DECISION_LOG.md` ADR-017 Consequences updated to close its own flagged open item;
  `SLICE_REVIEWS.md` SR-011 added; `STATUS.md` updated

**Verified:** Post-deploy `curl`: `/src/images/brand-logo-mark.png` → `200`/`image/png`; live
`components.js` now contains `brand-logo-mark`, zero `E85D1A` matches; full SR-009 regression
checklist re-confirmed unaffected — all pages `200` (`/404.html` itself correctly still `404`s),
both forms reference `web3forms-config.js` with zero `formspree`/`REPLACE_ME`, `og:image`
resolves, all 5 SR-008 security headers present, internal paths (`/AUDIT.md`, `/.git/config`,
`/.claude/settings.json`, `/scripts/deploy-staging.sh`) all still `404`.

---

## v2.26.0 — Client Logo Implementation
**Tag:** `v2.26.0__client-logo-implementation__commit-dd36fe6`
**Commit:** `dd36fe6` · branch `main` · 2026-07-22
**Type:** `feat` (brand asset) + `fix` (AUDIT.md L-2) + `docs`

**Summary:** Replace the placeholder inline-SVG-badge + text wordmark with the client's actual
logo image in the shared header/footer component (2026-07-22)

**Description:**
- Owner-confirmed next task from the 2026-07-21 closeout: implement the client logo. Owner
  provided the logo image directly in-session; confirmed the actual source file to use was
  already sitting untracked-adjacent in the repo (`pics/Logo/Logo.png.avif`, added 2026-05-08,
  never wired in)
- Decoding the AVIF via `sips` (only local conversion tool available) revealed it's a full-color
  orange/teal version with real alpha transparency, not the black line art the pasted reference
  image suggested. A second file in the same folder (`169B49B9-...jpeg`, untracked, opaque white
  background, no alpha) matches the black version but can't be cleanly background-removed with
  the tooling available. Flagged this to the owner rather than guessing a treatment; owner
  deferred the call. Recommended and used the color AVIF — real transparency, and its
  orange/teal already closely track the site's existing `--accent`/icon-badge orange and `--cyan`
  tokens
- Cropped the decoded 277×164 source to a 277×120 single-line "icon + SmartLearning" lockup
  (excludes the "solutions" script swoosh, which isn't placed anywhere in this pass), saved as
  `src/images/brand-logo-mark.png`
- `components.js`: `buildHeader()`/`buildFooter()` now render `<img src="/src/images/
  brand-logo-mark.png" alt="">` inside the existing `.site-logo` link, replacing the inline SVG +
  `Smart<span>Learning</span>` text
- `main.css`: `.site-logo` restyled for an image child (`height: 36px` header / `40px` footer,
  `width: auto`); removed the now-dead `.site-logo span { color: var(--accent); }` rule
- No CSS color filter applied — native logo color composites cleanly against the site's dark
  (`#060A14`-family) background in every header state
- `AUDIT.md` L-2 (footer SVG `width`/`viewBox` mismatch) resolved as a side effect — the
  mismatched SVG no longer exists

**Verified:** Local static server + a disposable Playwright script drove real Chromium across all
10 pages — 200 status, zero console/page errors, logo image request 200 everywhere. Visual pass
on `index.html` confirmed the logo renders correctly (full color, no invisibility/box artifacts)
in the transparent top-of-page header state, the scrolled/opaque header state, the footer, at
1100px width (this repo's documented historical nav-squeeze zone — no regression, nav already
collapses to the hamburger by that width), mobile header (390px), the mobile nav-open overlay,
and the mobile footer.

---

## v2.25.0 — Staging Redeploy + Deploy-Allowlist Hardening
**Tag:** `v2.25.0__staging-redeploy-deploy-allowlist__commit-25cc2e2`
**Commit:** `25cc2e2` · branch `main` · 2026-07-19
**Type:** `fix` (staging content) + `feat` (deploy tooling) + `docs`

**Summary:** Redeploy stale staging content to current `main`; add an allowlist-based deploy
script so internal docs can never be shipped again (2026-07-19)

**Description:**
- Investigating a narrower originally-scoped task ("add `.claude/`/`.agents/` to rsync
  excludes") found the staging VPS web root had no `.git/`, deploy script, or CI workflow — the
  last real deploy was a one-time manual copy from ~2026-06-19/23, never repeated. Both
  `book.html`/`contact.html` were live-POSTing to the dead `formspree.io/f/REPLACE_ME` endpoint
  (the C-1 blocker fixed in the repo three weeks prior), and `index.html` still referenced the
  old `og-image.svg`
- Added `scripts/deploy-staging.sh`: an explicit source-path allowlist (7 root pages,
  `robots.txt`, `sitemap.xml`, `programs/`, `src/`, `legal/`) over rsync/SSH, with `--delete`
  scoped per-directory. Fixed a bash-3.2 (macOS default `/bin/bash`) "unbound variable" bug in
  the dry-run-flag handling, caught by the dry run itself before any real transfer occurred
- Took a timestamped `cp -a` backup of the live directory before the real deploy
  (`smart-learning-solutions.bak-20260720-034206`)
- Redeployed current `main` (`cebdea8`) to staging via the new script
- Updated `docs/DEPLOYMENT.md` (§1, new §11, corrected §9 rollback),
  `docs/governance/PROJECT_RISK_REGISTER.md` (R-004: mitigated for staging, open for
  production), `LESSONS_LEARNED.md` (resolved L-013, new L-016), `DECISION_LOG.md` (new ADR-016
  for the allowlist-over-denylist rationale), `STATUS.md`, `PHASE_GATES.md`, `SLICE_REVIEWS.md`
  (SR-009)

**Verified:** `curl` confirmed both forms now reference `api.web3forms.com` with zero
`formspree`/`REPLACE_ME` matches; `og:image` points to the PNG (fetchable, `image/png`); all
pages return 200; `/404.html` itself still correctly 404s (ADR-009 `internal`); the 5 SR-008
security headers unaffected; internal paths (`/AUDIT.md`, `/.git/config`, `/.claude/`,
`/.agents/...`, `/docs/...`, `/plans/...`, `/scripts/deploy-staging.sh` itself) all continue to
404 after the new deploy mechanism ran.

---

## 2026-07-19 — Nginx Security Headers on Staging (docs-only, no version bump)
**Tag:** — (none; docs-only, no code diff, no version bump — follows this repo's established precedent for small governance/tracking-only commits)
**Commit:** `46fa228` · branch `main` · 2026-07-19
**Type:** `docs` (records a server-side infrastructure change made outside this repo)

**Summary:** Apply nginx security headers to the staging VPS per `docs/DEPLOYMENT.md` §7; document the rollout and a corrected SSH-access detail across tracking files

**Description:**
- Applied the 5-header baseline (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`,
  `X-Frame-Options`, `Content-Security-Policy-Report-Only`) to the staging vhost
  (`smart-learning-solutions.craftandconscious.com`) on the shared VPS — server-side only, no code
  in this repo changed. CSP kept in report-only mode per §7's own guidance; HSTS and §8's
  `X-Robots-Tag` intentionally excluded (production/HTTPS not final; §8 out of scope)
- Took a timestamped backup of the live vhost config before editing; installed the headers via a
  new `/etc/nginx/snippets/security-headers.conf`, included by a single line anchored on the
  vhost's unique `index index.html;` line; validated with `nginx -t` and reloaded via
  `systemctl reload nginx`
- Discovered the SSH key path documented in prior sessions (`~/.ssh/id_ed25519`) no longer exists
  locally; re-established access via a different, already-authorized key, and confirmed the VPS is
  a shared, multi-tenant host serving several other unrelated client sites, not dedicated to this
  project as earlier docs implied
- Updated `docs/DEPLOYMENT.md` (§3 checklist), `STATUS.md`, `PHASE_GATES.md` (Gate 1),
  `SLICE_REVIEWS.md` (new SR-008, and removed a stale unused `SR-002` placeholder),
  `PROGRESS_NOTES.md` (new entry, plus a forward-pointing note on the stale v2.16.1 SSH
  reference), and `PROGRESS_NOTE.md` (current-session note) to reflect all of the above

**Verified:** `curl -sI` on 3 pages (root, `/about`, `/workshops.html`) confirmed all 5 headers
present with correct values, all 200; confirmed `Content-Security-Policy-Report-Only` only (no
enforcing `Content-Security-Policy`); custom 404 routing unaffected; final live-config diff against
the pre-change backup showed exactly one added line, nothing else touched.

---

## v2.24.0 — OG Image PNG Conversion
**Tag:** `v2.24.0__og-image-png-conversion__commit-45fa82e`
**Commit:** `45fa82e` · branch `main` · 2026-07-18
**Type:** `fix` (SEO/social-share) + `docs`

**Summary:** Convert og-image.svg to PNG 1200×630 for social share compatibility, resolving M-1 (v2.24.0)

**Description:**
- Rendered `src/images/og-image.svg` (already authored at the exact 1200×630 canvas) to
  `src/images/og-image.png` via a headless-Chromium binary already present on disk from prior
  Playwright use — no new repo dependency added
- Repointed the `og:image` meta tag on all 9 pages that carry one; `404.html` has none and was
  out of scope. No `twitter:image` tag exists anywhere, so Twitter/X already falls back to
  `og:image` — no separate edit needed
- Verified output is exactly 1200×630 (`sips`) and visually matches the source SVG
- Reconciled a stale `PHASE_GATES.md` duplicate: this requirement was listed under both Gate 1
  ("Open Graph metadata verified") and Gate 3 ("Post-Launch Expansion", Deferred) — Gate 1's is
  now checked, the Gate 3 duplicate removed
- `BACKLOG.md`, `STATUS.md`, `FILE_MAP.md` updated to reflect resolution

**Verified:** `grep -rn 'og-image.svg' *.html programs/*.html` returns no hits; `grep -rn
'og-image.png'` returns exactly 9; local server spot-check on 5 pages returned 200 with the
correct `og:image` tag; no build/lint/test tooling exists for this static site (none applicable
to skip).

---

## v2.23.0 — Web3Forms Merge + Hosting Decision
**Tag:** `v2.23.0__web3forms-merge-hosting-proposal__commit-c34a72e`
**Commit:** `c34a72e` · branch `main` · 2026-07-18
**Type:** `docs` (merge of prior `feat` work)

**Summary:** Merge Web3Forms migration into main; log confirmed inbox delivery and self-host proposal (v2.23.0)

**Description:**
- Reviewed `feat/web3forms-integration` (Formspree → Web3Forms migration, `book.html`/`contact.html`, `src/js/web3forms-config.js`, honeypot + accessible status region + request timeout + duplicate-submission guard); no issues found
- Inbox delivery to `info@SmartLearningSolutions.org` confirmed — closes the last open item on ADR-015/OD-001; C-1/OD-001 launch blocker fully resolved
- Owner confirmed hosting direction: self-hosting on the existing staging VPS (`74.208.9.49`) is being proposed to the client (OD-003), superseding the earlier Netlify/GitHub Pages recommendation and the earlier Wix consideration; not yet accepted
- Merged `feat/web3forms-integration` into `main` (`--no-ff`) and pushed to `origin/main`
- `STATUS.md`, `PROGRESS_NOTE.md`, `PROGRESS_NOTES.md`, `DECISION_LOG.md`, `plans/open-decisions.md`, `BACKLOG.md`, `PHASE_GATES.md`, `plans/2026-07-16-web3forms-migration.md`, `CHANGELOG.md`, `SLICE_REVIEWS.md` updated to reflect current state

**Verified:** `grep -rn REPLACE_ME book.html contact.html` returned no matches; working tree clean before and after merge; no build/lint/test tooling exists for this static site (none applicable to skip).

---

## v2.22.0 — Model Selection Gate
**Tag:** `v2.22.0__model-selection-gate__commit-8f6cde7`
**Commit:** `8f6cde7` · branch `main` · 2026-07-10
**Type:** `docs`

**Summary:** Adopt Model Selection Gate (v2.22.0)

**Description:**
- Brought the AntBrainOS vault-wide 2026-07-08 Model Selection Gate rollout into this repo:
  mandatory brief before substantial AI-assisted work, per-surface routing, and a Model Usage
  Record in the agent run log
- Added `MODEL_SELECTION_GATE.md` and `PROMPT_MODEL_SELECTION_GATE.md`; updated `AGENTS.md`,
  `CLAUDE.md`, `ai/prompts/TASK_INTAKE.md`, `docs/governance/AGENT_RUN_LOG.md`
- These files were rolled out across ten AntBrainOS-tracked repos on 2026-07-08 and deliberately
  left uncommitted pending per-repo review; this commit is that review for Smart Learning
  Solutions — diffs are doc-only and additive
- Also fast-forwarded `main` to the previously unmerged `origin/audit/production-readiness`
  branch (v2.21.0) in the same pass; no new code changes from the fast-forward itself
- `DECISION_LOG.md` ADR-014 logged

**Verified:** Diffs confirmed doc-only and additive, consistent with the pattern applied to the
other nine AntBrainOS-tracked repos; no build/lint/test tooling exists for this static site
(none applicable to skip).

---

## v2.21.0 — Second Production-Readiness Audit + Documentation Update
**Tag:** `v2.21.0__second-production-readiness-audit-docs__commit-2d30ad0`
**Commit:** `2d30ad0` · branch `audit/production-readiness` · 2026-06-27
**Type:** `docs`

**Summary:** docs(audit): second production-readiness audit + doc update (v2.21.0)

**Description:**
- Second V3.4 production-readiness audit run 2026-06-27; multi-agent read-only pass across all 10 pages, JS/CSS, images, forms, SEO, a11y, security, deployment config, and all governance docs
- Result: BLOCKED — same two hard blockers as v2.20.0 (Formspree `REPLACE_ME` in `book.html:108` + `contact.html:121`; hosting platform unconfirmed per ADR-013)
- Notable confirmation: C-2 (cursor CSS gate) verified fixed in current code at `src/css/main.css:135-142`; prior AUDIT.md entry was stale
- No code changes; all held per ADR-013 pending hosting platform decision
- `STATUS.md` — v2.21.0 audit section + full scorecard added
- `docs/governance/REPO_HEALTH_CHECK.md` — Last Health Check updated to 2026-06-27; prior entry preserved as Previous
- `docs/governance/RELEASE_GATE.md` — Release Decision date re-confirmed 2026-06-27; C-2 fix noted; held items clarified

**Verified:** All 5 files staged explicitly; `git diff` reviewed; commits `2d30ad0` + `dae9ff9` confirmed on remote.

---

## v2.20.0 — V3.4 Production-Readiness Audit + Portable Doc/Governance Fixes
**Tag:** `v2.20.0__audit-privacy-policy-doc-fixes__commit-97ad30c`
**Commit:** `97ad30c` · branch `main` · 2026-06-25
**Type:** `docs`

**Summary:** docs: V3.4 production-readiness audit + portable governance fixes (v2.20.0)

**Description:**
- V3.4 audit run — result BLOCKED: two hard blockers (Formspree `REPLACE_ME`; unconfirmed host); new critical risk: owner indicated site "may go on Wix" — Wix cannot host this hand-coded static repo as-is
- Scope restricted to portable fixes only (ADR-013); all code-level fixes held until platform confirmed
- `legal/privacy-policy.md` — new portable privacy policy draft
- `docs/governance/REPO_HEALTH_CHECK.md` — filled from empty V3.4 stub; result PARTIAL/BLOCKED
- `docs/governance/RELEASE_GATE.md` — filled from empty V3.4 stub; status BLOCKED
- `docs/governance/PROJECT_RISK_REGISTER.md` — R-001 closed; R-002/R-003/R-004 added
- `DECISION_LOG.md` — ADR-013: portable-fixes-only / hold throwaway-if-Wix code
- `LESSONS_LEARNED.md` — L-012 (Wix incompatibility), L-013 (deploy-root exposes internals)
- `PHASE_GATES.md` — Gate 1: privacy policy criterion + Wix risk note
- `BACKLOG.md` — hosting blocker added; M-7/M-8 hold conditions noted
- `README.md` — version corrected to v2.20.0; stale image note removed
- `STATUS.md` — v2.20.0 bump + full audit section

**Verified:** All 12 files staged explicitly; `git diff --cached --stat` reviewed; tag applied.

---

## v2.19.0 — V3.4 Project Starter Kit Migration
**Tag:** `v2.19.0__v34-starter-kit-migration__commit-25c54ec`
**Commit:** `25c54ec` · branch `main` · 2026-06-21
**Type:** `chore`

**Summary:** chore(tooling): migrate Project Starter Kit V3.4 into repo

**Description:**
- Ran V3.4 installer in MIGRATE_EXISTING_PROJECT mode — 40 new files added; no existing files overwritten
- Fresh installs: `docs/governance/` (15 governance docs), `docs/project/` (9 project docs), `ai/agents/`, `ai/prompts/`, `ai/reports/`, `.agents/skills/` (4 Codex skill SKILL.md files), `00_MIGRATION_KICKOFF.md`, `MIGRATION_REPORT.md`, `V34_INSTALL_REPORT.json`
- Conflicts (existing files differ from V3.4 templates) quarantined to `.v34_migration_review/`: `AGENTS.md.v34-candidate`, `CLAUDE.md.v34-candidate`; existing root copies preserved unchanged
- V3.4 validator passed: all 22 required paths present, all 8 skill frontmatters valid (`Status: PASS`, exit 0)
- `.claude/skills/` installed but gitignored per v2.14.4 decision — reload Claude Code to activate new skills
- Follow-up: reconcile V3.4 stub docs with existing root-level planning equivalents; review `.v34_migration_review/` candidates

**Verified:** dry-run output matched prediction; `git diff --stat` empty (no tracked file modified); validator exit 0

---

## v2.18.1 — Mobile-Nav CTA Label Centering
**Tag:** `v2.18.1__mobile-nav-cta-center-fix__commit-599bed0`
**Commit:** `599bed0` · branch `fix/mobile-responsive-20260619` · 2026-06-19
**Type:** `fix`

**Summary:** fix(mobile): center Request a Workshop CTA label in mobile nav

**Description:**
- Added `display: flex` to `.mobile-nav .btn` so the full-width CTA is a flex container again and the already-present `justify-content: center` centers the label
- Root cause: `.mobile-nav a { display: block }` (0,1,1) was out-specificing `.btn { display: inline-flex }` (0,1,0); as a block box the button left-aligned its label and made `justify-content: center` inert
- Bumped cache token `?v=mobile-20260619c` → `?v=mobile-20260619d` on `main.css` across all 10 HTML files so browsers fetch the corrected CSS; `components.js` token left unchanged (file not modified)

**Verified:** CSS brace count balanced; all 10 HTML files confirmed on `?v=mobile-20260619d` for `main.css` while `components.js` token unchanged at `?v=mobile-20260619`; `git diff --stat` reviewed

**Remaining risk:** Follow-up to v2.18.0 on branch `fix/mobile-responsive-20260619` — merge to `main` when owner approves. Formspree endpoint and production domain remain the two launch blockers.

---

## v2.18.0 — Mobile Responsive Fixes
**Tag:** `v2.18.0__mobile-responsive-fixes__commit-19144b6`
**Code commit:** `d853f03` · docs commit `19144b6` · 2026-06-19
**Type:** `fix`

**Summary:** fix(mobile): full-screen nav overlay, hero crop fixes, tablet breakpoint

**Description:**
- Converted mobile nav from content-height dropdown to `inset:0` full-screen overlay; header bar stays opaque while open (`body.nav-open` rule); closes on link tap, Escape, and `pageshow`
- Raised hamburger breakpoint from ≤768px to ≤1100px — iPad portrait (800–860px) had the desktop CTA squished to near zero by flexbox; added `flex-shrink:0` belt-and-suspenders
- Fixed homepage hero eyebrow to `--text-xs` (12px) through ≤1100px — CSS specificity bug: `.hero-content p` (0,1,1) was overriding `.eyebrow` (0,1,0); fixed with `.hero-content .eyebrow` (0,2,0)
- Program page proof photos: radius → `--radius-lg`, `object-position` → `center center`, height → `aspect-ratio:16/10` at ≤768px (subjects no longer cropped); section-break strip same pattern (`16/9`)
- CTA button text in mobile nav kept white — `.mobile-nav a` (muted grey) was out-specificing `.btn--primary` (white)
- Cache token bumped to `?v=mobile-20260619c` on `main.css` and `components.js` across all 10 HTML files
- ADR-010 (nav overlay) and ADR-011 (1100px breakpoint) added to `DECISION_LOG.md`

**Verified:** CSS brace count balanced (397/397); JS syntax checked; all 10 HTML files confirmed on new cache token; visual validation via headed Playwright preview at 390px (phone), 820px (iPad portrait, crossing ≤1100px breakpoint)

**Remaining risk:** Branch `fix/mobile-responsive-20260619` — merge to `main` when owner approves. Formspree and production domain remain the two launch blockers.

---

## v2.17.0 — Full Production-Readiness Audit
**Tag:** `v2.17.0`
**Commit:** `9ad4410` · 2026-06-17
**Type:** `docs`

**Summary:** docs(audit): add full production-readiness audit to plans/

**Description:**
- Added `plans/2026-06-17-website-status-audit.md` — structured audit of all 10 pages, shared chrome, planning system, deployment/infra, and launch readiness
- Audit confirms site is content-complete, Gate 0 passed, Gate 1 blocked on two owner-gated decisions (Formspree endpoint, production domain DNS)
- No code changes — read-only audit; committed to repo so findings are accessible on any machine with repo pulled
- Remaining: owner must supply Formspree endpoint and confirm production domain to unlock Gate 1

**Verified:** Repo was clean before and after audit; all audit findings based on actual file state at v2.16.1

---

## v2.16.1 — VPS nginx Routing Fix and SSH Access
**Tag:** `v2.16.1`
**Commit:** `995228e` · 2026-06-17
**Type:** `fix`

**Summary:** fix(vps): nginx clean URL routing and custom 404 for smart-learning-solutions

**Description:**
- Added `$uri.html` to nginx `try_files` so clean URLs (e.g. `/workshops`, `/about`) resolve to `.html` files without requiring the extension in the URL
- Added `error_page 404 /404.html` with `location = /404.html { internal; }` so the custom 404 page is served instead of nginx's default
- Added SSH public key to VPS for direct Claude Code access
- Documented root cause and fix in `docs/debug/nginx-404-debug.md`
- Renamed 9 RepoBackup snapshot folders (v2.15.0–v2.16.0) to include description and commit hash
- No site code changed; VPS config change is server-side only

**Verified:** clean URLs return 200, custom 404 confirmed at 2795 bytes, nginx -t passes

---

## v2.16.0 — Add Project Starter Kit v3.3 and Push Workflow Prompts
**Tag:** `v2.16.0`
**Commit:** `b85af1b` · 2026-06-16
**Type:** `chore`

**Summary:** chore(tooling): add project starter kit v3.3 and push workflow prompts

**Description:**
Add project-starter-kit-v3.3/ reference library containing 4 root files and a
subdirectory with quality gates, subagent workflows, and templates. Add two push
workflow prompt files under prompts/. No site code changed. Tooling and workflow
reference only.

**Stats:** 29 files added

---

## v2.15.7 — Remove Program Card Proof Strip
**Tag:** `v2.15.7`
**Commit:** `f96228c` · 2026-06-04
**Type:** `fix`

**Summary:** fix(programs): remove student proof strip from program cards

**Description:**
Remove the 80px student photo strip (.program-card-proof) from both cards
on programs/index.html and index.html. Each card now shows only the product
photo. Remove corresponding CSS block from main.css. Strengthen the bottom
gradient on .program-card-media--product::after (0.08 → 0.55) so the light
product area fades into the dark card body rather than cutting hard.

**Stats:** 3 files changed

---

## v2.15.6 — Migration Decision Update and Checklist
**Tag:** `v2.15.6`
**Commit:** `41cb585` · 2026-06-04
**Type:** `docs`

**Summary:** docs: migration decision update and checklist (steps 9-10)

**Description:**
Update ADR-008 in DECISION_LOG.md to reflect completed migration state (v2.15.5):
add Completed date, full files-added list, files-updated list, Gate 1 fixes note.
Create MIGRATION_CHECKLIST.md — permanent verification record confirming all 18
required v2 files exist, mandatory files preserved, no app code changed, Gate 0
defined, file responsibilities enforced. Result: PASS.

**Stats:** 6 files changed

---

## v2.15.5 — File Responsibility Cleanup
**Tag:** `v2.15.5`
**Commit:** `b2b5e05` · 2026-06-04
**Type:** `docs`

**Summary:** docs: clean file responsibilities per step 8 migration

**Description:**
Enforce single-responsibility boundaries across planning docs.
ROADMAP.md: remove Completed/Deferred/Blockers sections, replace with pointers.
PROJECT_BRIEF.md: condense duplicated tables to summaries, defer detail to CONTEXT.md.
BACKLOG.md: remove Resolved/Closed section, replace with pointer to CHANGELOG.md.
STATUS.md: condense Audit Findings to one line, remove Deferred section.
PLAN.md: replace plan-index structure with Current State prose.
No content deleted. No application code changed.

**Stats:** 5 files changed (content cleanup)

---

## v2.15.4 — File Responsibility Map
**Tag:** `v2.15.4`
**Commit:** `28a8ae6` · 2026-06-04
**Type:** `docs`

**Summary:** docs: add file responsibility map

**Description:**
Create FILE_MAP.md — full inventory of every tracked file with purpose, owner
(Dev / Owner / Both / Auto), and edit frequency. Grouped by: site pages, core
assets, root reference docs, v2 planning system docs, release tracking docs,
config files, docs/, plans/, prompts/, and legacy directories.
Update PLAN.md to reference FILE_MAP.md.

**Stats:** 2 files changed (1 created)

---

## v2.15.3 — Gate 1 Launch-Readiness Fixes
**Tag:** `v2.15.3`
**Commit:** `b378f03` · 2026-06-04
**Type:** `fix`

**Summary:** fix: gate 1 launch-readiness fixes (C-2 H-2 M-2 M-3 M-6)

**Description:**
Gate .btn cursor: none behind body.custom-cursor-enabled (C-2).
Add SRI integrity hashes to GSAP 3.12.5 CDN script tags on all 9 pages (H-2).
Fix programs/index.html title: hyphen to em-dash (M-2).
Add width/height to PSTEM product image card on programs/index.html (M-3).
Fix tel: href to include + prefix in book.html, contact.html, components.js (M-6).
No content changes. No structural changes.

**Stats:** 13 files changed

---

## v2.15.2 — v2 Planning Migration
**Tag:** `v2.15.2`
**Commit:** `505a500` · 2026-06-04
**Type:** `docs`

**Summary:** docs: migrate project planning system to v2

**Description:**
Add missing v2 project-control planning files: PROJECT_BRIEF.md, PLAN.md,
PHASE_GATES.md, BACKLOG.md, DECISION_LOG.md, SLICE_REVIEWS.md, LESSONS_LEARNED.md.
Update CLAUDE.md and AGENTS.md with v2 planning system pointers.
Update STATUS.md and PROGRESS_NOTE.md to reflect v2.15.2.
Update PROGRESS_NOTES.md with v2.15.2 session entry.
No application code changed. No existing content deleted. No files renamed.

**Stats:** 12 files changed

---

## v2.15.1 — Hash Correction
**Tag:** `v2.15.1`
**Commit:** `7df18e5` · 2026-05-22
**Type:** `chore`

**Summary:** chore(docs): set v2.15.0 commit hash to bb0bcfa in release records

**Description:**
After amending the v2.15.0 docs-sync commit, the commit hash shifted. This
follow-up corrects the hash reference to `bb0bcfa` in COMMIT_NOTES.md,
PROGRESS_NOTE.md, and PROGRESS_NOTES.md.

**Files changed:**
- `COMMIT_NOTES.md`
- `PROGRESS_NOTE.md`
- `PROGRESS_NOTES.md`

---

## v2.15.0 — Docs Sync
**Tag:** `v2.15.0`
**Commit:** `bb0bcfa` · 2026-05-22
**Type:** `docs`

**Summary:** docs(release): sync all docs to v2.15.0

**Description:**
Update six documentation files to reflect the v2.15.0 release and switch tag
format from verbose slug style (`vX.Y.Z__slug__commit-hash`) to clean semver
(`vX.Y.Z`) going forward.

**Files changed:**
- `CHANGELOG.md`
- `RELEASE_NOTES.md`
- `COMMIT_NOTES.md`
- `PROGRESS_NOTE.md`
- `PROGRESS_NOTES.md`
- `ROADMAP.md`

---

## v2.14.8 — Prompts Update File List
**Tag:** `v2.14.8__prompts-update-file-list__commit-56be1ea`
**Commit:** `56be1ea` · 2026-05-16
**Type:** `chore`

**Summary:** chore(prompts): add PROGRESS_NOTES.md to Update.md file list

**Description:**
Update the release-documentation workflow prompt so it names both progress-note
files used by the project: `PROGRESS_NOTE.md` for the current focused session
record and `PROGRESS_NOTES.md` for the cumulative progress log.

**Stats:** 1 file changed · 1 insertion · 1 deletion

---

## v2.14.7 — Docs Sync v2.14.4–v2.14.7
**Tag:** `v2.14.7__docs-sync-v2-14-4-to-v2-14-7__commit-0715806`
**Commit:** `894bc72` · 2026-05-16
**Type:** `docs`

**Summary:** docs(release): sync all docs to v2.14.7

**Description:**
Sync RELEASE_NOTES.md, COMMIT_NOTES.md, and CHANGELOG.md with entries for
v2.14.4 through v2.14.7. Update PROGRESS_NOTE.md version line to v2.14.7.
Add CONTEXT.md and STATUS.md creation to ROADMAP.md Completed section.

**Stats:** 5 files changed

---

## v2.14.6 — Session Progress Note
**Tag:** `v2.14.6__session-progress-note__commit-d72e671`
**Commit:** `d72e671` · 2026-05-16
**Type:** `docs`

**Summary:** docs(session): progress note for v2.14.3–v2.14.5 session

**Description:**
Overwrite PROGRESS_NOTE.md with a structured session log covering v2.14.3
through v2.14.5: tasks completed, commits table, tags table, files changed
table, and next milestone.

**Stats:** 1 file changed · 83 insertions · 46 deletions

---

## v2.14.5 — Context and Status Docs
**Tag:** `v2.14.5__context-and-status-docs__commit-7ea223c`
**Commit:** `7ea223c` · 2026-05-15
**Type:** `docs`

**Summary:** docs: add CONTEXT.md and STATUS.md root reference files

**Description:**
Add two root-level reference files to make the repo self-documenting.
CONTEXT.md covers stable background — project identity, programs, audiences,
confirmed decisions, tech stack, architecture, page inventory, and content rules.
STATUS.md covers present state — current version, done list, launch blockers
table, audit findings summary, next actions table, and deferred items.

**Stats:** 2 files added · 188 insertions

---

## v2.14.4 — Ignore .claude/ Local Settings
**Tag:** `v2.14.4__ignore-claude-local-settings__commit-7269da5`
**Commit:** `7269da5` · 2026-05-15
**Type:** `chore`

**Summary:** chore(git): ignore .claude/ local settings directory

**Description:**
Add `.claude/` to `.gitignore` so Claude Code local settings files
(tool permissions, session state) are never staged or committed. Prevents
the directory from appearing as untracked in GitHub Desktop.

**Stats:** 1 file changed · 1 insertion

---

## v2.14.3 — Audit Doc and Docs Sync
**Tag:** `v2.14.3__audit-doc-and-docs-sync__commit-46fcf2a`
**Commit:** `f8f8028` · 2026-05-15
**Type:** `docs`

**Summary:** docs(audit): add site audit and bring docs current to v2.14.3

**Description:**
Add `AUDIT.md` — full diagnostic audit covering all 10 pages, JS, CSS,
sitemap, and robots.txt. Findings: 2 critical defects (Formspree endpoint
unconfigured; ungated .btn cursor: none CSS rule), 4 high risks (/programs/
routing dependency, no SRI on GSAP CDN scripts, Plausible mutable URL,
page transition overlay no timeout fallback), 9 medium issues, 6 low
findings, and 4 unverified items.
Update `prompts/Update.md`: snapshot instruction line added, trailing
newline fixed.
Sync RELEASE_NOTES.md, COMMIT_NOTES.md, and CHANGELOG.md with v2.14.2
and v2.14.3 entries. Update PROGRESS_NOTE.md to v2.14.3. Add audit
completion to ROADMAP.md Completed section.

**Stats:** 7 files changed

---

## v2.14.2 — Docs Current to v2.14.1
**Tag:** `v2.14.2__docs-current-to-v2-14-1__commit-53e752e`
**Commit:** `53e752e` · 2026-05-15
**Type:** `docs`

**Summary:** docs(release): bring all docs current to v2.14.1

**Description:**
Sync RELEASE_NOTES.md, COMMIT_NOTES.md, and CHANGELOG.md with the full
tagged history through v2.14.1. Entries added: v2.12.7–v2.14.1 in
COMMIT_NOTES, v2.13.6–v2.14.1 in RELEASE_NOTES, v2.13.7–v2.14.1 in
CHANGELOG.
Update ROADMAP.md: move completed milestones to a new Completed section;
remove resolved blockers.
Create PROGRESS_NOTE.md as current-state snapshot.

**Stats:** 5 files changed · 344 insertions · 2 deletions

---

## v2.14.1 — Prompts Workflow Templates
**Tag:** `v2.14.1__prompts-workflow-templates__commit-2416a94`
**Commit:** `2416a94` · 2026-05-15
**Type:** `chore`

**Summary:** chore(prompts): add saved prompt templates for commit and update workflows

**Description:**
Add `prompts/` directory with three reusable instruction files that capture the
project's standard workflows: "Commit notes" for GitHub commit-style notes,
"Update.md" for updating release docs, and "Snapshot" for repo backups.

**Stats:** 3 files added · 14 insertions

---

## v2.14.0 — Programs Launch & Site Hardening
**Tag:** `v2.14.0__programs-launch-site-hardening__commit-c47d388`
**Commit:** `c47d388` · 2026-05-15
**Type:** `feat`

**Summary:** feat(site): programs page, form hardening, cursor and nav fixes

**Description:**
Add `/programs/` landing page as a proper route replacing the old anchor-only link.
Update nav in `components.js` to `/programs/` and add sitemap entry at priority 0.9.
Harden book and contact forms: remove `novalidate`, add `maxlength` on all fields,
block submission when Formspree endpoint contains placeholder.
Fix custom cursor to only activate on fine-pointer devices by gating `cursor: none`
and element visibility behind a `.custom-cursor-enabled` body class set by
`animations.js` at runtime.
Fix same-page hash navigation to skip the page-transition overlay, preventing
it from getting stuck on anchor-only links.
Expand `DEPLOYMENT.md` with Nginx security headers and staging noindex config.
Update `TESTING.md` to cover Programs nav, CDN graceful fallback, form field
validation, and staging header checks.

**Stats:** 11 files changed · 299 insertions · 22 deletions

---

## v2.13.7 — Changelog Backfill
**Tag:** `v2.13.7__changelog-backfill__commit-5d3b69f`
**Commit:** `5d3b69f` · 2026-05-07
**Type:** `docs`

**Summary:** docs(changelog): backfill all missing entries v2.1.0–v2.13.6

**Description:**
Adds all missing `CHANGELOG.md` entries from v2.1.0 through v2.13.6 so the
human-readable history matches the full tagged history on main.

---

## v2.13.6 — Release Notes v2.13
**Tag:** `v2.13.6__release-notes-v2-13__commit-7969d14`
**Commit:** `7969d14` · 2026-05-07
**Type:** `docs`

**Summary:** docs(release): add v2.13.0–v2.13.5 release notes

**Description:**
Adds six release-note entries (Gallery → Overlay → Exposure → Portrait →
Depth → Frame) to `RELEASE_NOTES.md` so the release log matches the tagged history.

---

## v2.13.5 — Workshops Photo Cards
**Tag:** `v2.13.5__workshops-photo-cards__commit-f9445a6`
**Commit:** `f9445a6` · 2026-05-07
**Type:** `feat`

**Summary:** feat(workshops): photo-layered format cards and audience section

**Description:**
Format cards use `.format-card-photo-bg` at 9% opacity (15% on hover). Audience
cards get `.audience-photo-bg` treatment consistent with the homepage. CTA band
gains a photo background consistent with all other pages.

---

## v2.13.4 — Program Pages Photography
**Tag:** `v2.13.4__program-pages-photography__commit-8c2cb8b`
**Commit:** `8c2cb8b` · 2026-05-07
**Type:** `feat`

**Summary:** feat(programs): student proof photography on program detail pages

**Description:**
Coding with Robots hero stacks a student proof photo below the Edison product
shot; full-width photo section break added above the levels grid; CTA band gains
photo background. PSTEM hero stacks a focused-student photo below Whybricks;
"Learning That Starts With Why?" restructured as two-column grid with
children-thinking photo; CTA band gains photo background.

---

## v2.13.3 — About Photo Redesign
**Tag:** `v2.13.3__about-photo-redesign__commit-7507c11`
**Commit:** `7507c11` · 2026-05-07
**Type:** `feat`

**Summary:** feat(about): split-panel hero and photographic credential cards

**Description:**
Hero replaced with split-panel layout: text left, full-height classroom photo
right with left-edge gradient feathering. All four credential cards restructured
to lead with a photo header. Three-column "What We Bring" visual proof strip
added before the CTA band. CTA band gains photo background.

---

## v2.13.2 — Homepage Photo Redesign
**Tag:** `v2.13.2__homepage-photo-redesign__commit-45e24a1`
**Commit:** `45e24a1` · 2026-05-07
**Type:** `feat`

**Summary:** feat(homepage): photo-driven hero, mosaic proof strip, visual credentialing

**Description:**
Hero replaces CSS illustration with full-bleed classroom photo and dark gradient
overlay. Four-photo mosaic "Real Workshops. Real Students." proof section added.
Trust strip gains product image thumbnails. Audience cards get low-opacity photo
backgrounds. Differentiators section replaced with three-photo visual proof band.
CTA band gains photo background.

---

## v2.13.1 — Photo CSS Utilities
**Tag:** `v2.13.1__photo-css-utilities__commit-84e3470`
**Commit:** `84e3470` · 2026-05-07
**Type:** `feat`

**Summary:** feat(css): add photo composition utilities to design system

**Description:**
Adds photo background, overlay, mosaic grid, and proof-strip utility classes to
`main.css` in preparation for the sitewide photo-driven redesign.

---

## v2.13.0 — WebP Photo Library
**Tag:** `v2.13.0__webp-photo-library__commit-618f9ea`
**Commit:** `618f9ea` · 2026-05-07
**Type:** `feat`

**Summary:** feat(assets): add optimised WebP photo library for visual redesign

**Description:**
Adds the full set of optimised WebP images to `src/images/` for use across hero
sections, program pages, audience cards, format cards, and proof strips.

---

## v2.12.9 — Planning Doc Extensions
**Tag:** `v2.12.9__planning-doc-extensions__commit-14301c7`
**Commit:** `14301c7` · 2026-05-07
**Type:** `docs`

**Summary:** docs(planning): normalize planning document extensions

**Description:**
Normalizes file extensions on planning documents for consistent tooling across
the project.

---

## v2.12.8 — Reference Doc Filename
**Tag:** `v2.12.8__reference-doc-filename__commit-ece23dd`
**Commit:** `ece23dd` · 2026-05-07
**Type:** `docs`

**Summary:** docs(reference): normalize minimal docs filename

**Description:**
Renames or normalizes a reference document filename for consistency with the
rest of the docs directory.

---

## v2.12.7 — Release Record Sync
**Tag:** `v2.12.7__release-record-sync__commit-761b35e`
**Commit:** `761b35e` · 2026-05-06
**Type:** `docs`

**Summary:** docs(release): sync v2.12.6 records with real tag

**Description:**
Backfills the release tracking docs after the actual v2.12.6 release commit was
created so the human-readable history references the real tagged hash.

---

## v2.12.6 — Program Prominence Visuals
**Tag:** `v2.12.6__program-prominence-visuals__commit-2995955`
**Commit:** `2995955` · 2026-05-06
**Type:** `feat`

**Summary:** feat(programs): spotlight flagship offerings with visuals

**Description:**
Make Coding with Robots and PSTEM more prominent across the marketing site by
adding selected Edison and Whybricks visuals to the homepage, workshops page,
and dedicated program heroes. Update shared Programs navigation to target the
neutral workshops program selector, and record the approved program prominence
implementation in release notes, changelog, and planning docs.

**What changed:**
- `index.html` and `workshops.html` — program cards now include Edison and
  Whybricks visuals for the two flagship offerings
- `programs/coding-with-robots.html` and `programs/pstem.html` — page heroes
  now include matching product visuals
- `src/css/main.css` and `src/js/components.js` — responsive visual card/hero
  styling and neutral Programs navigation target
- `CHANGELOG.md`, `RELEASE_NOTES.md`, and
  `plans/2026-05-06-program-prominence-assets.md` — release and planning records

**Stats:** 11 files changed · 289 insertions · 14 deletions

---

## v2.12.1 — Release Record Sync
**Tag:** `v2.12.1__release-record-sync__commit-aabc664`
**Commit:** `aabc664` · 2026-05-05
**Type:** `docs`

**Summary:** docs(release): sync v2.12.0 notes with real commit hash

**Description:**
Backfill the release-tracking docs after the actual `v2.12.0` release commit
was created so the human-readable history can reference the real tagged hash.
Also adds the missing `v2.11.0` release-notes entry so release records match
the tagged history on `main`.

**What changed:**
- `RELEASE_NOTES.md` — added v2.12.0 (Beacon) and the missing v2.11.0 entry
- `COMMIT_NOTES.md` — added the v2.12.0 release entry with the real hash

**Stats:** 2 files changed · 98 insertions

---

## v2.12.0 — Polish, SEO & Analytics Completion
**Tag:** `v2.12.0__polish-seo-analytics__commit-7701534`
**Commit:** `7701534` · 2026-05-05
**Type:** `feat`

**Summary:** feat(seo): complete polish, analytics, and metadata pass

**Description:**
Ship the remaining polish pass for the marketing site. Adds sitewide
Plausible analytics, completes Twitter card coverage, refreshes sitemap
metadata, simplifies the 404 recovery path, and closes the analytics open
decision in planning docs.

**What changed:**
- `src/js/components.js` — injects Plausible once per page for both apex and
  `www` domains
- Public HTML pages — Twitter summary card metadata added where missing
- `sitemap.xml` and `404.html` — refreshed SEO metadata and streamlined
  recovery paths
- `CHANGELOG.md`, `plans/open-decisions.md`, and
  `plans/2026-05-06-polish-and-seo.md` — release record and planning updates

**Stats:** 14 files changed · 105 insertions · 19 deletions

---

## v2.11.0 — Release Notes Current
**Tag:** `v2.11.0__release-notes-current__commit-928a381`
**Commit:** `928a381` · 2026-05-05
**Type:** `docs`

**Summary:** docs: update RELEASE_NOTES with v2.7.0–v2.10.0 and fix stale hashes

**Description:**
Bring RELEASE_NOTES.md back in sync with the tagged history. Adds the four
missing release entries for v2.7.0 through v2.10.0 and corrects stale
pre-rewrite hashes on older tag lines.

**What changed:**
- `RELEASE_NOTES.md` — added v2.7.0, v2.8.0, v2.9.0, and v2.10.0 entries
- `RELEASE_NOTES.md` — corrected stale hashes for v2.4.0, v2.5.0, and v2.6.0

**Stats:** 1 file changed · 65 insertions · 3 deletions

---

## v2.10.0 — Commit Notes Current
**Tag:** `v2.10.0__commit-notes-current__commit-45c2c73`
**Commit:** `45c2c73` · 2026-05-05
**Type:** `docs`

**Summary:** docs: backlog v2.7.0–v2.9.0 into COMMIT_NOTES and fix stale hashes

**Description:**
Backfill the structured commit log with the missing v2.7.0, v2.8.0, and
v2.9.0 entries. Also correct stale pre-rewrite hashes so the canonical tag
references match the actual tagged history.

**What changed:**
- `COMMIT_NOTES.md` — added entries for v2.7.0, v2.8.0, and v2.9.0
- `COMMIT_NOTES.md` — corrected stale hashes for v2.4.0, v2.5.0, and v2.6.0

**Stats:** 1 file changed · 103 insertions · 9 deletions

---

## v2.9.0 — Doc Scaffold Alignment + Open Decisions + Changelog
**Tag:** `v2.9.0__docs-scaffold-aligned__commit-83e2ce4`
**Commit:** `83e2ce4` · 2026-05-05
**Type:** `docs`

**Summary:** docs: complete doc scaffold alignment check, open decisions, and changelog

**Description:**
Slices 2–4 of plans/2026-05-05-initial-project-docs.md. Alignment check
confirmed no conflicts across strategy, architecture, and workflow docs.
Fixed a broken versioning link in CHANGELOG.md. Added OD-007 (Testimonials)
to open decisions. Added the v2.8.0 changelog entry.

**What changed:**
- `CHANGELOG.md` — fixed broken link (`docs/strategy/version-number-system.md`
  → `docs/VERSIONING.md`); added [2.8.0] entry covering all 19 scaffold files
- `plans/open-decisions.md` — OD-007 (Testimonials) added
- `plans/2026-05-05-initial-project-docs.md` — Slices 2–4 marked complete

**Stats:** 3 files changed · 85 insertions · 12 deletions

---

## v2.8.0 — Full Documentation Scaffold
**Tag:** `v2.8.0__docs-scaffold-complete__commit-a540d23`
**Commit:** `a540d23` · 2026-05-05
**Type:** `docs`

**Summary:** docs: scaffold full project documentation library from 00_RUN_FIRST.md

**Description:**
Execute the 10-step setup controller in Documents/00 Core Documents.
Creates the complete reference documentation set so agents have
authoritative source material before making content or code changes.
19 files changed; 8 non-empty existing files preserved per stop conditions.

**What changed:**
- `docs/STRATEGY.md` — structured business strategy: goals, audiences,
  value proposition, CTA rules, claims policy, brand direction
- `docs/DESIGN.md` — design system rules: tokens, typography, colour,
  GSAP animation guidelines, responsive rules
- `docs/CONTENT.md` — copy rules: tone, CTA strategy, claims policy,
  program names, metadata standards, placeholder policy
- `docs/ACCESSIBILITY.md` — WCAG 2.1 AA expectations: semantic HTML,
  keyboard nav, focus management, ARIA, form error handling
- `docs/PERFORMANCE.md` — asset loading rules, third-party script policy,
  critical rendering, image rules, known risks
- `docs/TESTING.md` — manual QA checklist: pre-commit, per-component,
  cross-browser, responsive, accessibility spot checks
- `docs/DEPLOYMENT.md` — deploy process, pre-deploy checklist, hosting
  options, local dev requirements, rollback procedure
- `docs/VERSIONING.md` — semver definitions, tag naming standard, release
  code name conventions, agent rules
- `REPO_PLANNING.md` — repo strategy, doc philosophy, source-of-truth map,
  file tree, duplicate prevention, agent execution rules
- `CONTRIBUTING.md` — contributor guide with SLS-specific constraints
- `.env.example` — documents no server-side env vars; notes REPLACE_ME location
- `.gitignore` — added `!.env.example` exception
- `design/README.md`, `design/wireframes/README.md`,
  `design/references/README.md` — design asset folder structure
- `sample-data/README.md` — placeholder for dev sample content
- `.github/PULL_REQUEST_TEMPLATE.md` — PR checklist with SLS rules
- `.github/ISSUE_TEMPLATE.md` — issue form with type and priority
- `plans/2026-05-05-initial-project-docs.md` — task plan for this work

**Stats:** 19 files changed · 1,259 insertions

---

## v2.7.0 — Release Notes Reform
**Tag:** `v2.7.0__release-notes-reform__commit-837bd5b`
**Commit:** `837bd5b` · 2026-05-05
**Type:** `docs`

**Summary:** docs: reformat RELEASE_NOTES to GitHub style with proper code names

**Description:**
Rewrite all version headers to `vX.Y.Z - YYYY-MM-DD - CodeName` format.
Replace slug-style code names with single proper-word names across all
9 versions. Add missing v2.5.0 (Ledger) and v2.6.0 (Chronicle) entries.
Remove redundant bold sub-headers — sections use ### only.

**What changed:**
- `RELEASE_NOTES.md` — all 9 version headers reformatted; code names
  assigned: Foundation, Blueprint, Obsidian, Pulse, Orbit, Signal,
  Archive, Ledger, Chronicle

**Stats:** 1 file changed · 37 insertions · 37 deletions

---

## Untagged — Commit Notes Backfill for v2.5.0 and v2.6.0
**Tag:** _(none)_
**Commit:** `4c77245` · 2026-05-05
**Type:** `docs`

**Summary:** docs: backlog v2.5.0 and v2.6.0 entries into COMMIT_NOTES

**Description:**
Backfill the structured commit log with entries for the two commits that
established `COMMIT_NOTES.md` and the release-notes code-name pass. Extends
the tag reference table so the canonical tag list covered the first nine
release snapshots in the repo.

**What changed:**
- `COMMIT_NOTES.md` — added entries for v2.5.0 and v2.6.0
- `COMMIT_NOTES.md` — extended the tag reference table to cover nine tags

**Stats:** 1 file changed · 44 insertions

---

## v2.6.0 — Release Notes Code Names + Backfill
**Tag:** `v2.6.0__release-notes-codenames__commit-a8c6428`
**Commit:** `a8c6428` · 2026-05-05
**Type:** `docs`

**Summary:** docs: update RELEASE_NOTES with code names and backfill v2.1.0 + v2.4.0

**Description:**
Add snapshot code names and canonical tag strings to every version header
in RELEASE_NOTES.md, aligning the file with the new tag naming standard.
Backfills the two entries that were missing from the release log:
v2.1.0 (animation-richness) and v2.4.0 (project-docs-baseline).

**What changed:**
- `RELEASE_NOTES.md` — code name + tag line added to all 7 version headers;
  v2.1.0 and v2.4.0 entries written and inserted in correct order

**Stats:** 1 file changed · 52 insertions · 5 deletions

---

## v2.5.0 — Commit Notes Baseline
**Tag:** `v2.5.0__commit-notes-baseline__commit-4428f41`
**Commit:** `4428f41` · 2026-05-05
**Type:** `docs`

**Summary:** docs: add COMMIT_NOTES.md with full commit history and tag reference

**Description:**
Establishes COMMIT_NOTES.md as the structured commit log for the project.
Documents all commits on main — summary, description, file stats, and
canonical tag per entry — with a tag reference table at the end covering
v1.0.0 through v2.4.0 in the new snapshot-naming standard.

**What changed:**
- `COMMIT_NOTES.md` — new file, 158 lines; full history for 8 commits
  plus tag reference table

**Stats:** 1 file added · 158 insertions

---

## v2.4.0 — Project Documents Library + Polish/SEO Task Plan
**Tag:** `v2.4.0__project-docs-baseline__commit-2cfe46a`
**Commit:** `2cfe46a` · 2026-05-05
**Type:** `docs`

**Summary:** docs: add project Documents library and polish/SEO task plan

**Description:**
Add the full Documents/ prompt library used to scaffold and guide Claude Code
sessions, plus TASK-polish-and-seo.md — the active scoped task plan for the
next site improvement pass.

**What changed:**
- `Documents/00 Core Documents/` — 11 prompt files (run-first, scaffolding,
  strategy, architecture, versioning, workflow, CLAUDE.md spec, etc.)
- `Documents/01 Reference Documents/` — versioning guide, doc placement notes,
  and full project-planning-stack template (16 doc types)
- `Documents/03 Optional Documents/` — Codex/Claude implementation bridge
- `Documents/# Snapshot Info.md` — repo snapshot metadata
- `TASK-polish-and-seo.md` — scoped task plan: analytics platform decision,
  SEO meta tags, favicon, SVG icons, nav fix, CSS cleanup, 404 page

**Stats:** 36 files added · 3,285 insertions

---

## v2.3.0 — Build Version Sync
**Tag:** `v2.3.0__build-version-sync__commit-2ed79ce`
**Commit:** `2ed79ce` · 2026-04-27
**Type:** `chore`

**Summary:** chore(sync): copy Build Version updates into GitHub repo

**Description:**
Sync pass copying updated build-version tracking files from the local build
environment into the GitHub repository to keep versioning records aligned
across both locations.

**Stats:** 17 files changed · 387 insertions · 29 deletions

---

## v2.2.0 — Hero Polish + Custom Cursor
**Tag:** `v2.2.0__hero-polish-cursor__commit-7c36aa2`
**Commit:** `7c36aa2` · 2026-04-26
**Type:** `feat`

**Summary:** feat(home): polish hero visual system and restore custom cursor

**Description:**
Refinement pass on the homepage hero section — tightened the visual hierarchy,
polished motion behaviour, and restored the custom cursor that was dropped
during the GSAP redesign. Scoped to the home page and shared animation layer.

**Stats:** 11 files changed · 422 insertions · 32 deletions

---

## v2.1.0 — Animation Richness Pass
**Tag:** `v2.1.0__animation-richness__commit-ac03343`
**Commit:** `ac03343` · 2026-04-25
**Type:** `feat`

**Summary:** feat: enhance animation richness across site

**Description:**
Expanded GSAP-driven animation coverage across all pages. Added stagger
sequences, scroll-triggered reveals, and timing refinements to deepen the
motion system introduced in v2.0.0. Also extended the workshops page with
new structured content sections.

**Stats:** 16 files changed · 834 insertions · 137 deletions

---

## v2.0.0 — Dark Dramatic Redesign + GSAP Motion System
**Tag:** `v2.0.0__dark-redesign-gsap__commit-3b7eecd`
**Commit:** `3b7eecd` · 2026-04-24
**Type:** `feat`

**Summary:** feat: dark dramatic redesign with full GSAP motion system

**Description:**
Major visual overhaul. Replaced the light design system with a dark, high-
contrast aesthetic. Introduced GSAP as the animation engine with a full motion
system: page-entry animations, scroll-triggered reveals, hover states, and
a custom cursor. Breaking visual change from v1.x — new design direction for
all pages.

**Stats:** 12 files changed · 869 insertions · 522 deletions

---

## v1.1.0 — Project Documentation Infrastructure
**Tag:** `v1.1.0__project-docs-infra__commit-5c495d7`
**Commit:** `5c495d7` · 2026-04-24
**Type:** `feat`

**Summary:** feat: implement project documentation infrastructure

**Description:**
Established the docs/ and plans/ directory structure to support structured
Claude Code workflows. Added the plan template, open decisions log, and
strategy/workflow reference docs that underpin all future task planning.

**Stats:** 10 files changed · 674 insertions

---

## v1.0.0 — Initial Site Rebuild
**Tag:** `v1.0.0__initial-site-rebuild__commit-633602f`
**Commit:** `633602f` · 2026-04-24
**Type:** `feat`

**Summary:** feat: initial site rebuild — static marketing site with full page set

**Description:**
Complete rebuild of the Smart Learning Solutions marketing site as a static
HTML/CSS/JS site. Full page set delivered: home, about, workshops, programs
(Coding with Robots + PSTEM), resources, contact, and booking. Shared header
and footer managed via components.js. Design system established in main.css.

**Stats:** 42 files changed · 4,141 insertions

---

## Untagged — Initial Commit
**Tag:** _(none)_
**Commit:** `99eacf5` · 2026-04-24
**Type:** `chore`

**Summary:** Initial commit

**Description:**
Repository initialisation commit. Empty baseline before site work began.

**Stats:** 1 file added

---

## Tag Reference

| Tag | Commit | Date |
|-----|--------|------|
| `v2.15.7` | `f96228c` | 2026-06-04 |
| `v2.15.6` | `41cb585` | 2026-06-04 |
| `v2.15.5` | `b2b5e05` | 2026-06-04 |
| `v2.15.4` | `28a8ae6` | 2026-06-04 |
| `v2.15.3` | `b378f03` | 2026-06-04 |
| `v2.15.2` | `505a500` | 2026-06-04 |
| `v2.14.7__docs-sync-v2-14-4-to-v2-14-7__commit-0715806` | `894bc72` | 2026-05-16 |
| `v2.14.6__session-progress-note__commit-d72e671` | `d72e671` | 2026-05-16 |
| `v2.14.5__context-and-status-docs__commit-7ea223c` | `7ea223c` | 2026-05-15 |
| `v2.14.4__ignore-claude-local-settings__commit-7269da5` | `7269da5` | 2026-05-15 |
| `v2.14.3__audit-doc-and-docs-sync__commit-46fcf2a` | `f8f8028` | 2026-05-15 |
| `v2.14.2__docs-current-to-v2-14-1__commit-53e752e` | `53e752e` | 2026-05-15 |
| `v2.14.1__prompts-workflow-templates__commit-2416a94` | `2416a94` | 2026-05-15 |
| `v2.14.0__programs-launch-site-hardening__commit-c47d388` | `c47d388` | 2026-05-15 |
| `v2.13.7__changelog-backfill__commit-5d3b69f` | `5d3b69f` | 2026-05-07 |
| `v2.13.6__release-notes-v2-13__commit-7969d14` | `7969d14` | 2026-05-07 |
| `v2.13.5__workshops-photo-cards__commit-f9445a6` | `f9445a6` | 2026-05-07 |
| `v2.13.4__program-pages-photography__commit-8c2cb8b` | `8c2cb8b` | 2026-05-07 |
| `v2.13.3__about-photo-redesign__commit-7507c11` | `7507c11` | 2026-05-07 |
| `v2.13.2__homepage-photo-redesign__commit-45e24a1` | `45e24a1` | 2026-05-07 |
| `v2.13.1__photo-css-utilities__commit-84e3470` | `84e3470` | 2026-05-07 |
| `v2.13.0__webp-photo-library__commit-618f9ea` | `618f9ea` | 2026-05-07 |
| `v2.12.9__planning-doc-extensions__commit-14301c7` | `14301c7` | 2026-05-07 |
| `v2.12.8__reference-doc-filename__commit-ece23dd` | `ece23dd` | 2026-05-07 |
| `v2.12.7__release-record-sync__commit-761b35e` | `761b35e` | 2026-05-06 |
| `v2.12.6__program-prominence-visuals__commit-2995955` | `2995955` | 2026-05-06 |
| `v2.12.4__release-notes-v2-12-3__commit-722471a` | `722471a` | 2026-05-05 |
| `v2.12.3__version-narrative-alignment__commit-deab715` | `deab715` | 2026-05-05 |
| `v2.12.2__commit-history-backfill__commit-ba8316a` | `ba8316a` | 2026-05-05 |
| `v2.12.1__release-record-sync__commit-aabc664` | `aabc664` | 2026-05-05 |
| `v2.12.0__polish-seo-analytics__commit-7701534` | `7701534` | 2026-05-05 |
| `v2.11.0__release-notes-current__commit-928a381` | `928a381` | 2026-05-05 |
| `v2.10.0__commit-notes-current__commit-45c2c73` | `45c2c73` | 2026-05-05 |
| `v2.9.0__docs-scaffold-aligned__commit-83e2ce4` | `83e2ce4` | 2026-05-05 |
| `v2.8.0__docs-scaffold-complete__commit-a540d23` | `a540d23` | 2026-05-05 |
| `v2.7.0__release-notes-reform__commit-837bd5b` | `837bd5b` | 2026-05-05 |
| `v2.6.0__release-notes-codenames__commit-a8c6428` | `a8c6428` | 2026-05-05 |
| `v2.5.0__commit-notes-baseline__commit-4428f41` | `4428f41` | 2026-05-05 |
| `v2.4.0__project-docs-baseline__commit-2cfe46a` | `2cfe46a` | 2026-05-05 |
| `v2.3.0__build-version-sync__commit-2ed79ce` | `2ed79ce` | 2026-04-27 |
| `v2.2.0__hero-polish-cursor__commit-7c36aa2` | `7c36aa2` | 2026-04-26 |
| `v2.1.0__animation-richness__commit-ac03343` | `ac03343` | 2026-04-25 |
| `v2.0.0__dark-redesign-gsap__commit-3b7eecd` | `3b7eecd` | 2026-04-24 |
| `v1.1.0__project-docs-infra__commit-5c495d7` | `5c495d7` | 2026-04-24 |
| `v1.0.0__initial-site-rebuild__commit-633602f` | `633602f` | 2026-04-24 |
