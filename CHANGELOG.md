# Changelog

All notable changes to savepoint (formerly docs-discipline) are recorded here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); versioning is [SemVer](https://semver.org/).

## [1.0.0] — 2026-06-26

Theme: **renamed `docs-discipline` → `savepoint`.** Same tool, a name that finally
says what it does — a *savepoint* for your AI coding sessions: press save at the end
of one, resume exactly where you left off in the next. This is a **breaking** rename:
the command namespace moves to `/savepoint:*` and the plugin/marketplace identity is
now `savepoint`. Reinstall from the renamed repo.

### Changed
- **Command namespace:** `/docs-discipline:codify` → `/savepoint:codify`,
  `/docs-discipline:review` → `/savepoint:review` (driven by the `name` field in
  `plugin.json` / `marketplace.json`, now `savepoint`).
- **Repository:** `circlecrystal/docs-discipline` → `circlecrystal/savepoint`
  (GitHub redirects the old URL for a while; point your marketplace source at the new
  slug).
- **Drift-check env vars** renamed for consistency:
  `DOCS_DISCIPLINE_STALE_DAYS` → `SAVEPOINT_STALE_DAYS`,
  `DOCS_DISCIPLINE_B_MAX_LINES` → `SAVEPOINT_B_MAX_LINES`,
  `DOCS_DISCIPLINE_B_MAX_IMPL` → `SAVEPOINT_B_MAX_IMPL`.
- **Brand refresh:** animated README banner + social card (`assets/banner.svg`,
  `assets/social-card.png`), and both READMEs reworked around the save/resume
  metaphor.

### Note
- No behavior change to `codify`, `review`, or `drift-check.sh` beyond the env-var
  renames — this is a rename + rebrand. Historical entries below intentionally keep
  their original `docs-discipline` references.

### Migration
- `/plugin marketplace add circlecrystal/savepoint` → `/plugin install savepoint@savepoint`,
  and remove the old `docs-discipline` plugin + marketplace.

## [0.9.0] — 2026-06-22

Theme: **don't assume `docs/` is the docs home.** Some projects use `docs/` for
product assets, a generated site, or build output — not session/governance docs.
This release teaches `codify` and the review procedure to *notice* when `docs/` is
spoken for and steer durable docs elsewhere, instead of silently writing into it.
True to the tool's posture, detection only triggers a **question**, never an action
— it proposes an alternative home and you pick; nothing is auto-created.

### Added
- **`docs/`-occupancy check in the A/B gap-fill** (`commands/codify.md` Phase 1).
  Before proposing an existing `docs/` as the A or B home, codify classifies it: a
  plain-prose docs dir stays a silent candidate; a `docs/` that is spoken for — a
  docs-site / build config present (`mkdocs.yml`, `docusaurus.config.*`,
  `_config.yml`, `book.toml`, `.vitepress/`, …), asset/binary-dominated contents, or
  used as a build-output / published-site dir — is **not** proposed. Instead it
  offers an alternative home (recommends `notes/`; also `project-docs/`, `meta/`,
  `governance/`), **never auto-creates the directory** (it materializes when the
  first approved artifact is written there), and records the user's pick in the A/B
  slot. This is the single authoritative description; the review procedure carries a
  one-line echo.

### Changed
- **codify Phase 3 handoff default no longer keys off "`docs/` exists."** New
  precedence: a mapped A-layer location → a known/confirmed docs home (a declared B
  layer, or a `docs/` confirmed plain) `<home>/handoff/` → else
  `<repo-root>/.handoff/`. It will not route a handoff into `docs/` merely because
  the directory exists — only when `docs/` is a confirmed docs home.
- **review procedure** (`assets/review-procedure.md`): the A/B gap-fill echoes the
  `docs/`-occupancy skip, and the SSOT B-layer heuristic fallback drops
  `docs/README.md` when `docs/` is classified occupied (it may be a product README,
  not a B-layer doc), noting the exclusion in the summary.
- Version unified to `0.9.0` across `plugin.json`, `marketplace.json`, and both
  README badges.

### Note
- `drift-check.sh` is deliberately unchanged — a shell heuristic can't reliably
  judge "occupied"; precision stays in the LLM-side SSOT scan, which already prefers
  the declared B-layer set.

## [0.8.1] — 2026-06-04

Theme: **make the plugin easy to review, trust, and discover** — a docs/metadata
release prepping docs-discipline for the Anthropic community-marketplace submission
pipeline (`claude plugin validate` + automated safety screening). No behavior change
to `codify`, `review`, or `drift-check.sh`.

### Added
- **READMEs (both languages) gain three reviewer- and user-facing sections:**
  *What's in the box* (the exact component inventory — two commands + one read-only
  script, and explicitly **no agents/hooks/MCP/LSP**, so per-turn context cost is
  ~zero), *Requirements* (Claude Code `/plugin`, Bash, optional Git), and
  *Safety & permissions — what it touches* (reads docs + read-only git metadata;
  writes only what you approve with a printed receipt; no network, no telemetry, no
  silent writes).
- **`plugin.json` metadata completed for validation + discovery:** `$schema`,
  `displayName`, `homepage`, `repository`, `license`, `keywords`, and full `author`
  (name + email + url). Previously only `name`/`description`/`version`/`author.name`.
- **`marketplace.json` plugin entry** gains `displayName`, `author`, `category`,
  `keywords`, and `tags` for catalog searchability.
- Two README badges advertising the trust posture: `network-none` and
  `writes-you approve`.

### Changed
- Install section now documents both the direct self-hosted-marketplace path
  (works today) and the community-marketplace path (`@claude-community`, once the
  submission is accepted) — without claiming availability before it lands.
- Version unified to `0.8.1` across `plugin.json`, `marketplace.json`, and both
  README badges.

## [0.8.0] — 2026-06-03

Theme: **stop the B layer from silently bloating.** The most common long-term failure
mode is per-session narrative accreting into the "current state" (B) layer — codify
adds a little every session and nothing ever trims it. This release teaches every
phase of the tool the same corollary of the A/B idea: **B is an aggregate + pointer
layer; the narrative lives in A.**

### Added
- **A/B thinness corollary** baked into the core concept (`assets/claude-md-stub.md`
  + both READMEs). It is installed into every new project's `CLAUDE.md` on first
  codify, so the principle is a standing instruction from day one: *"A-layer size is
  expected; only B-layer growth is bloat."*
- **`drift-check.sh` heuristic 5 — B-layer bloat (A/B-aware).** Flags oversized B
  files and implementation-detail leakage (hex colors, commit hashes, long code
  identifiers). It scans **only** the B-layer set — declared in `CLAUDE.md`, or
  heuristically discovered when absent — so large, legitimately frozen A-layer
  artifacts (spike reports, ADRs, handoffs) are never false-flagged. Tunable via
  `DOCS_DISCIPLINE_B_MAX_LINES` (default 250) and `DOCS_DISCIPLINE_B_MAX_IMPL`
  (default 12).
- **SSOT within-file accretion check** in `assets/review-procedure.md` — flags a
  single B-layer "current state / snapshot" section that has absorbed per-session
  narrative (the single-file complement to cross-file restatement).

### Changed
- **codify Phase 1** now keeps current-state B edits to an aggregate + pointer, and
  routes per-session narrative into A (a dated artifact, or the Phase 3 handoff).
- **codify Phase 1 ↔ Phase 3 coordination**: when a handoff is written, the B-layer
  current-state edit *points to it* rather than restating it — eliminating the
  double-write that used to copy the same session story into both A and B.
- **codify "What you must NOT do"** clarified: replacing a stale current-state line
  with its updated aggregate+pointer is expected B-layer *curation*, not a
  destructive overwrite — B is curated, not append-only. Added an explicit
  "don't grow B with per-session narrative" rule.
- The doc-health summary gains a `B-bloat` drift counter and a `within-file
  accretion` SSOT counter.

### Fixed
- Version string unified to `0.8.0` across `plugin.json`, `marketplace.json`, and
  both README badges (the badges had lagged at `0.7.1` while the manifests were at
  `0.7.2`).
