# vault-link-scan

> Vault-wide Zettelkasten link scan — build a link index, discover semantic connections, insert wikilinks, fix broken/stale links, report orphans.

A Claude Code skill for Obsidian vaults. It finds the links that turn a pile of notes into a thinking tool, and it refuses to guess when a link is ambiguous.

**Version:** 0.1.0

---

## ⚠ Read this first

This skill **edits your notes in place**, and most Obsidian vaults are not git repos — there is no `git checkout` to undo a bad batch.

**Run `report-only` first.** Always.

```
/vault-link-scan report-only
```

Read the report it drops in your inbox folder. Only then decide whether to let it write.

The Fix-Broken-Links phase ships with four guards, and every one of them exists because it caught **real corruption** on a live 11,000-file vault — an early version silently retargeted 27 links to a completely different note before it was caught and reverted. The guards are not optional. Don't remove them.

---

## Dependencies

| Dependency | Why | If you don't have it |
|---|---|---|
| `python3` | Builds the link index and applies mechanical edits (fast over ~11k files) | The skill cannot run |
| Claude Code Agent tool (`sonnet`) | Semantic link discovery + structural edits | `report-only` still works — phases 1, 4 and 5 are fully deterministic |

No MCP servers. No network calls. No git required.

---

## Install

```bash
cd ~/.claude/skills
git clone https://github.com/wildbuffaloman/cc-skill-vault-link-scan-portable.git vault-link-scan
```

Then open `SKILL.md` and fill in the **Configure** table — `VAULT_ROOT`, `INBOX_DIR`, `EVERGREEN_DIR`, `EXCLUDE_DIRS`. There are no hardcoded folder names, so this step is required.

If you don't keep an evergreen / permanent-notes folder, skip `evergreen` mode — it will find nothing.

---

## Modes

| Mode | What it does |
|---|---|
| `/vault-link-scan report-only` | Index + report. **No edits.** Start here. |
| `/vault-link-scan` | Full scan: index → discover → insert → fix broken → report |
| `/vault-link-scan evergreen` | Evergreen notes only. Faster. Needs `EVERGREEN_DIR`. |

---

## A note on orphans

A sparse graph is usually **not** a problem.

Orphan rate is not a KPI. ~54% is normal and healthy on a mature vault — it's dominated by reference material, journal entries and short quote notes, all of which are legitimately self-contained. And a **freshly migrated vault is almost entirely orphans by construction**: bulk-imported files arrive with no links, because nothing wrote any.

Optimize the *hot layer* — Projects, Areas, and the notes where you actually think. Let the cold layer stay cold.

---

## Optional Enhancements

This skill was extracted from a vault with a set of house conventions. Those conventions were **removed** so the skill runs anywhere. If you keep equivalents, you can wire them back in — paste any of these into Claude Code:

### 🔗 Linking conventions doc
**What it adds:** points the skill at your own canonical linking rules instead of the built-in defaults.
**To enable** — paste this into Claude Code:
> "Add a linking-conventions dependency to the `vault-link-scan` skill: in the `## Rules → Linking Rules` section, defer to my own linking conventions note as the canonical source."

### 🗄️ Archive protection
**What it adds:** sources the edit-exclusion list from your archive convention rather than the `EXCLUDE_DIRS` setting.
**To enable** — paste this into Claude Code:
> "Add an archive-protection dependency to the `vault-link-scan` skill: in `## Exclusions` and Phase 1 scope, take the excluded folders from my archive-protection convention."

### 🏷️ Frontmatter schema (aliases + typed fields)
**What it adds:** alias resolution and must-resolve frontmatter fields (e.g. `owner:`) become schema-driven. This is the single highest-leverage feature — on the source vault, one `aliases:` line fixed 564 broken references.
**To enable** — paste this into Claude Code:
> "Add a frontmatter-schema dependency to the `vault-link-scan` skill: use my frontmatter schema to drive the Phase 1 `aliases:` resolution and the Phase 4 must-resolve field check."

### 📤 Report routing
**What it adds:** routes the Phase 5 report through your own report lifecycle (status stamps, archive destination) instead of dropping it in `INBOX_DIR`.
**To enable** — paste this into Claude Code:
> "Add a report-routing dependency to the `vault-link-scan` skill: route the Phase 5 report per my report-routing convention instead of writing straight to INBOX_DIR."

### 👥 Agent team conventions
**What it adds:** enforces distinct file ownership across the Phase 3 agent team, per your own agent-team rules.
**To enable** — paste this into Claude Code:
> "Add an agent-team dependency to the `vault-link-scan` skill: apply my agent-team conventions to the Phase 3 structural-edit agents, especially distinct file ownership."

---

## Performance

| Vault size | `report-only` | Full scan |
|---|---|---|
| A few hundred notes | seconds | minutes |
| ~7,500 files | ~30s index | ~25–35 min |
| ~11,300 files | ~40s index | agent phases dominate (~15–40 min each, in parallel) |

The deterministic phases are fast. The agent phases are the long pole.

---

## License

MIT. Use it, fork it, break it on a copy of your vault first.
