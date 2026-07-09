---
name: vault-link-scan
version: "0.1.0"
description: Vault-wide Zettelkasten link scan — build link index, discover semantic connections, insert wikilinks, fix broken/stale links, report orphans. Improves vault connectedness.
user-invocable: true
argument-hint: "optional: 'evergreen' for evergreen-only scan, 'report-only' for index and report without edits, or omit for full scan"
---

Scan an Obsidian vault for linking opportunities following Zettelkasten philosophy — every link must represent a real semantic relationship: *supports, contradicts, example of, leads to*. Generate a comprehensive report and optionally insert links.

## Before You Run This

> **Start with `report-only`.** This skill edits your notes in place. Most vaults are not git repos, so there is no `git checkout` to undo a bad batch. Run `report-only` first, read the report, and only then decide whether to let it write.

## Configure

This skill has no hardcoded folder names. Set these to match your vault before the first run:

| Setting | What it is | Example |
|---------|-----------|---------|
| `VAULT_ROOT` | Absolute path to your vault | `~/Documents/MyVault` |
| `INBOX_DIR` | Where the Phase 5 report is written | `Inbox/` |
| `EVERGREEN_DIR` | Your permanent/evergreen notes folder, if you keep one | `Evergreen/` |
| `EXCLUDE_DIRS` | Folders never edited (archives, tool-managed dirs, media) | `Archives/`, `.claude/`, `attachments/` |

If you use PARA, `Projects/`, `Areas/`, `Resources/`, `Archives/` map onto the "hot layer" and "cold layer" language below: hot = Projects + Areas + evergreen notes; cold = Resources + Archives.

**If you don't keep an evergreen/permanent-notes folder, skip `evergreen` mode entirely** — it will find nothing. Use the full scan or `report-only`.

## Scope

This skill:
1. Builds a master link index of the vault (files, outbound/inbound links, orphans, broken links).
2. Discovers semantic link opportunities using AI agents.
3. Inserts wikilinks at semantically relevant positions in notes (with user confirmation).
4. Fixes broken/stale links (case mismatches, old folder paths).
5. Generates a comprehensive report with all changes, broken links, and orphan analysis.

## Philosophy

A Zettelkasten vault's value comes from connections, not volume. This skill finds the missing links that make the vault a thinking tool rather than a filing cabinet.

Core principles:
- **Semantic relevance only.** Never link just because two notes mention the same word. The link must represent a real intellectual relationship.
- **Quality over quantity.** 50 meaningful links > 500 decorative links.
- **Evergreen notes are the priority.** Every evergreen note should link to: 1 Area note, 1 Project, 1 sibling evergreen. Fix gaps here first.
- **80/20 rule.** AI semantic discovery produces the highest-quality recommendations — 3 `sonnet` agents consistently outperform computational keyword matching by orders of magnitude (135 quality recs vs 1,555 noisy, or 13 low-quality, from keyword overlap). Never use keyword matching as the primary method; AI semantic understanding is necessary for meaningful links.
- **Non-destructive.** All changes are tracked in a changelog. The report shows exactly what was changed and where.

## Exclusions

Always exclude from **editing**:
- Your archive folder — cold storage, not actively linked
- Tool-managed folders (`.claude/`, agent runtimes, plugin dirs) — not vault content
- `attachments/` or wherever media lives

## Modes

### Full Scan (default)
Runs all 5 phases: index → discover → edit → fix broken → report.

### Evergreen Only (`evergreen`)
Scans only `EVERGREEN_DIR`. Focuses on evergreen connection gaps (missing Area, Project, or sibling links). Faster — skips the full vault semantic scan. No-ops if you have no evergreen folder.

### Report Only (`report-only`)
Builds the index and generates the report (orphans, broken links, statistics) but makes no edits. **Start here.**

## Workflow — 5 Phases

### Phase 1: Build Vault-Wide Link Index

Build a master index using a Python script. The index contains:

- **All in-scope files** — path, title (from filename), folder
- **Outbound links** — all `[[wikilinks]]` extracted from each file
- **Inbound links** — reverse map (which files link to each note)
- **Orphan notes** — files with 0 inbound + 0 outbound wikilinks
- **Broken links** — wikilinks pointing to non-existent notes
- **Resolvable-name set** — filename titles **plus** frontmatter `aliases:`, over the **whole vault**
- **Title-to-path map** — for resolving wikilinks to file paths

> **⚠ Two scopes, never conflated.** The **edit scope** (what may be written) excludes your archives, tool-managed folders, and attachments. The **existence scope** (what counts as a real link target) is the **entire vault on disk**. Deriving existence from the filtered index means a link *into* an excluded folder looks broken, and a basename fallback will silently retarget it to a same-named note elsewhere. That is silent link corruption, not a fix. *"Absent from my index" ≠ "absent from disk."*

**Implementation notes:**
- Use Python via Bash for performance (~11,000+ files).
- **Existence is checked against the whole filesystem**, never against the in-scope file list. Walk every `.md` in the vault (including archives and hidden dirs) to build `all_paths` + `resolvable_names`. Scope only gates *which files get edited*.
- **Strip code before extracting links.** Obsidian does not render `[[x]]` inside `` `inline code` `` or fenced blocks. Remove fenced blocks (```` ``` ````/`~~~`) and inline-code spans first, or literal doc examples (e.g. `` `[[wikilinks]]` `` in your own prose) are counted as broken links. Measured impact: ~9,600 false "broken links" on one 11k-file vault.
- **Resolve frontmatter `aliases:`.** Obsidian resolves `[[X]]` against filenames AND `aliases:` (both `["A","B"]` inline-array and `- A` block-list forms). A kebab-case file like `frontmatter-schema.md` legitimately answers to `[[Frontmatter Schema]]` if it declares that alias. Ignoring aliases inflates the broken count and invites "fixes" that break working links.
- Extract wikilinks with regex: `\[\[([^\]|#]+)(?:[|#][^\]]*)?\]\]`
- Filter noise: exclude image/media extensions (.png, .jpg, .gif, .svg, .webp, .pdf, .xlsx, .csv), URLs, `tel:`/`mailto:` schemes, empty strings.
- Normalize titles: strip leading/trailing whitespace, compare case-insensitively for broken link detection.
- Save the index to a scratch dir. If several jobs may run at once, give each its own dir — parallel jobs clobber a shared `/tmp`.

**Output stats to report** — always state the counting method alongside the number, since a naive count runs ~2.6× high:
- Total files scanned (and the whole-disk file count, if different)
- Total unique note titles + alias count
- Total note-to-note links (**rendered** — code spans excluded)
- Orphan count and percentage
- Broken link count — **alias-aware and code-aware**. Report the naive count too if you want comparability with older reports, clearly labelled.

### Phase 2: Semantic Link Discovery

Use AI agents to find meaningful connection opportunities. This is the highest-value phase.

#### 2a: Evergreen Note Analysis

For notes in `EVERGREEN_DIR`:

1. **Read each note** and extract: core claim, themes, existing connections.
2. **Categorize**: main evergreen notes (multi-paragraph insights) vs wisdom seeds (short quotes/aphorisms).
3. **Build content index**: save summaries to a scratch JSON file.

#### 2b: Agent-Based Semantic Discovery

Spawn 2-3 agents in `bypassPermissions` mode with `sonnet` model. **These agents are read-only** — their prompts must explicitly state: "DO NOT use Write, Edit, or Bash tools to create or modify files. Return all results as text output only."

Use `run_in_background` for agents. If an agent arrives late (after the session has moved on), its results can still be applied as a follow-up pass — don't discard late-arriving agent output.

**Agent 1 — Evergreen Semantic Links:**
- Scope: main evergreen notes (not wisdom seeds).
- For each note, find connections to: Area notes, Projects, sibling evergreens, Reference notes.
- Output: JSON array of recommendations with `source_file`, `target_note`, `relationship_type`, `where_to_insert`, `link_text`, `confidence`. Must be a flat JSON array (not wrapped in an object).

**Agent 2 — Structural & Cross-Folder Links:**
- Scope: Area notes, Project briefs, hub/index files.
- Find: missing project↔area links, stale folder paths, index notes missing active project references.
- Output: Same flat JSON array format.

**Agent prompt must include:**
- The vault link index (or relevant subset)
- The evergreen content index
- List of all note titles for wikilink validation
- Explicit instruction: only recommend links where a real semantic relationship exists
- Explicit instruction: output a flat JSON array `[{...}, {...}]` — not a dict with a `results` key
- Relationship types: `supports`, `contradicts`, `example_of`, `leads_to`, `related_to`, `used_in`

#### 2c: Merge & Deduplicate

Merge all agent recommendations into a single edit plan:
- **Normalize agent output format:** agents may return flat arrays `[{...}]` or dicts `{'results': [...]}`. Check `isinstance(data, dict)` and extract the list before merging.
- **Validate all filenames against the vault index:** agent-provided `source_file` and `target_note` values must match entries in the title-to-path map. Agents paraphrase long titles (especially short quote notes), so reject any recommendation where source or target isn't found. Expect ~20-30% rejection rate for notes with long, punctuated titles.
- Deduplicate by (source_file, target_note) pair
- Remove recommendations where the link already exists
- Save the edit plan to the scratch dir

### Phase 3: Insert Links

Split edits into two categories:

#### Mechanical Edits (Python script)
- **Case-mismatch corrections**: fix `[[projects]]` → `[[Projects]]` etc.
- **Connections sections**: append `## Vault Connections` blocks with relationship-typed links to evergreen notes that lack them.

Run via Python for speed and reliability. Log results to a changelog JSON.

#### Structural Edits (Agent team)
For edits requiring file reading and judgment (adding links to index notes, fixing stale paths in prose, inserting contextual links mid-document):

- Split across 3 agents in `bypassPermissions` mode with `sonnet` model.
- **Each agent owns distinct files — no overlapping edits.**
- Each agent produces a JSON log of applied/skipped edits.

**Agent prompt must include:**
- Exact edit specifications: file path, what to add, where to add it
- Instruction to read the file first and find the semantically appropriate insertion point
- Rule: do not modify existing content beyond the specified edit
- Rule: if the link already exists, skip and log as "already_linked"

### Phase 4: Fix Broken Links

From the index, identify fixable broken links. **Context:** most remaining broken links are pre-restructure artifacts — old folder paths from vault reorganizations. A dedicated stale-path cleanup pass fixes a modest slice; the majority are missing notes, not stale paths.

**A link is broken only if it resolves to no file anywhere on disk** — after alias resolution, after code-span stripping, and after checking full-path form (Obsidian resolves `[[Areas/Health/Health]]` when that path exists).

Classify, then apply **only** the unambiguous classes:

- **Case mismatches**: target exists with different casing → fix.
- **Stale folder paths**: the written path does not exist, but its basename resolves **uniquely across the whole vault** → rewrite to the bare title.
- **Bare shorthand**: `[[Health]]` → `[[02 Health]]` — numbered-prefix expansion (only if your folders are numbered), **bare links only**.
- **Truly broken**: target doesn't exist → report only, never guess.

**Four guards — every one of these caught real corruption on a live 11k-file vault. Do not remove them.**

1. **Whole-disk existence.** A link into an *edit-excluded* folder (archives, agent runtimes) is **valid, not broken**. Violating this retargeted `[[Archives/Agents/memory/2026-06-08]]` → `[[2026-06-08]]`, a completely different daily note (27 instances corrupted).
2. **Directory-consistency.** A written path is *evidence of intent*, not noise to strip. If the author wrote `Areas/…`, a unique basename match under `Resources/` is **not** it. Reject any retarget crossing the top-level folder the author named — this blocked `[[Areas/Health/Health]]` → `Resources/Health/Health.md` (30 instances).
3. **Bare-only shorthand.** Numbered-prefix expansion applies **only** when the link has no `/`. `[[Resources/AI & Software]]` must **never** become the area note `[[07 AI & Software]]`.
4. **Ambiguity + archive refusal.** Skip any basename with >1 vault-wide match; never retarget *into* your archive folder.

**Prefer one alias over N rewrites.** When a widely-referenced name is broken, the surgical fix is usually a single `aliases:` line on the intended note, not a mass link rewrite. On one vault, a person's name had 564 broken refs (376 of them as an `owner:` frontmatter field); one `aliases:` line on that person's note fixed all of them without touching a single link.

**Never trust an agent's `stale_path_fix` recommendation.** Agents lack alias awareness. On a measured run, **119 of 128** agent-proposed stale-path fixes would have *replaced working links*. Re-verify every one against the filesystem before applying.

**Mandatory protocol for every batch:** dry-run → apply to a sandbox copy → diff for content loss → apply to vault → re-verify. Log all changes with enough detail to reverse them (`source`, `old`, `new`, `occurrences`).

### Phase 5: Generate Report

Save the report to `INBOX_DIR` as `YYYY-MM-DD-vault-link-scan-report.md`.

Report structure:

```markdown
# Vault Link Scan Report — YYYY-MM-DD

## Executive Summary
Before/after statistics table.

## Changes Applied
### Semantic Links Added
Table: File | Link Added | Relationship | Confidence

### Broken Links Fixed
Table: File | Old Link | New Link | Fix Type

### Skipped Edits
Table: File | Proposed Edit | Reason Skipped

## Broken Links (Unfixable)
### Top Broken Targets
Table: Target Name | Broken References | Likely Cause

### By Folder
Breakdown of broken link sources by folder.

## Orphan Analysis
> Note: 70-75% orphan rates are normal for vaults with large reference and journal sections.
> Focus linking effort on hot-layer notes (evergreen, Projects, Areas), not on reducing the raw orphan count.

### By Category
Table: Category | Count | Recommendation

### Notable Orphans
List of high-value orphan notes that should be connected (hot-layer only).

## Recommendations
Prioritized list of follow-up actions.
```

## Vault Protection

This skill edits vault files directly.

**Safety rails:**
- Every edit is logged with before/after context, in a form sufficient to **reverse it** (`source`, `old`, `new`, `occurrences`).
- No files are deleted or moved — only wikilinks are added/fixed.
- Existing content is never modified beyond link insertion.
- **Sandbox before vault.** Every batch runs against a copy first, diffed for content loss, before touching the vault.
- **Never write outside plain vault content.** Skip nested git repos, `.claude/`, `.trash/`, and your archive folder.
- **Never edit inside machine-generated blocks** (e.g. `<!-- AUTO-INDEX -->`) — any hand edit is clobbered on the next regeneration.
- **A revert must be provable.** If a pass is rolled back, rebuild the index and assert each touched file's link multiset matches its pre-run state, then reconcile any residual delta against files changed by *other* concurrent sessions before claiming a clean revert.
- The report provides a full audit trail.

**Most vaults are not git repos — there is no safety net.** There is no `git checkout` to undo a bad batch. This is precisely why the sandbox + dry-run + reversible-changelog discipline above is mandatory rather than advisory.

## Rules

### Linking Rules

- Use `[[wikilinks]]` — link only for real semantic relationships (supports, contradicts, example of, leads to).
- Every evergreen note should link to: 1 Area note, 1 Project, 1 sibling evergreen.
- No decorative links. Quality over quantity.
- Use exact note names (without `.md`) in wikilinks.

### Operational Rules
- Vault working directory: `VAULT_ROOT`
- Agents use `sonnet` model and `bypassPermissions` mode for batch processing.
- Python scripts run via Bash for index building and mechanical edits.
- The report goes to `INBOX_DIR` for your review.
- All intermediate data saved to a scratch dir for debugging and resumability. Give each concurrent job its own dir.
- If an agent fails or produces poor results, log the issue and proceed with available data — don't block the pipeline.
- **Concurrent sessions are normal.** Other sessions (crons, other agents) may create, delete, or rewrite vault files mid-run. Reconcile index deltas against them before attributing a change to yourself, and re-read before re-applying a clobbered edit. Never claim a file "vanished" without checking your trash folders.

### Quality Rules
- Minimum confidence threshold for auto-insertion: HIGH or MEDIUM. LOW-confidence recommendations go to report only.
- **Short quote/aphorism notes resist automated linking.** They are mostly self-contained. Both keyword matching (noisy false positives) and standard AI linking (paraphrased filenames, weak thematic ties) produce poor results. Only link when there's a deep thematic connection — the 80/20 call is to skip them and focus effort on main evergreen notes with substantial content.
- After batch agent edits, verify a sample of changes by reading edited files.
- **Agent `stale_path_fix` output is guilty until proven innocent.** Re-verify each against the filesystem (alias-aware). Measured: 119/128 were regressions that would have replaced working links.
- **Orphan rate is not a KPI.** ~54% is normal and healthy — dominated by reference/journal cold storage and short quote notes. Optimize hot-layer connectedness (evergreen / Projects / Areas), never the raw orphan count. **A freshly migrated vault is almost entirely orphans by construction** — that is expected, not a failure.

## Dependencies

### Required
- **runtime python3** — Phase 1 index build + Phase 3 mechanical edits run as Python via Bash (~11k files). Fallback if absent: none; the skill cannot run.
- **Agent tool (`sonnet`, `bypassPermissions`)** — Phase 2 semantic discovery and Phase 3 structural edits. Fallback if absent: `report-only` still works (Phases 1, 4, 5 are deterministic).

### Does NOT Require
- No MCPs. No network calls.
- **No git — and this is load-bearing.** Your vault is probably not a git repo, so the sandbox + dry-run + reversible-changelog discipline in Phase 4 is the only safety net that exists.

## Performance Notes

From an initial run (~7,456 files):
- Index build: ~30 seconds (Python)
- Semantic discovery: 3 agents, ~5-10 minutes each
- Mechanical edits: ~30 seconds (Python)
- Structural edits: 3 agents, ~3-5 minutes each
- Total: ~25-35 minutes for full scan
- Results: 106 changes applied, 23 skipped, 64 files edited, 0 errors

From a later full run (11,266 in-scope files; **the run that found the four Phase-1/Phase-4 defects**):
- Index build: ~40 seconds · whole-disk + alias + code-span audit: ~3 minutes
- Semantic discovery: 3 background `sonnet` agents, ~15-40 minutes each (the project-brief agent is the long pole)
- Results: **254 changes applied, ~150 files, 0 errors**
- Evergreen convention compliance: 41/70 → 54/70 (Area gap 12 → 1)
- Broken links (alias- + code-aware, in-scope): ~8,000 → 7,278. Whole-vault true count **13,720**, vs **19,226** by the old naive method (~2.6× inflation)
- Highest-leverage single change: **one `aliases:` line resolved 564 broken refs** — more than 3× the impact of all 162 link rewrites combined
- Agent recommendation yield: 316 raw → 300 validated → **91 applied**, 119 rejected as regressions, 58 deferred
- ⚠ The first Phase-4 implementation corrupted 27 links before being caught, fully reverted, and rebuilt behind the four guards. Budget time for verification, not just for edits.

> A small vault (a few hundred notes) runs in well under a minute for `report-only`. The agent phases are the only slow part.
