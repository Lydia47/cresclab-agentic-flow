---
name: knowledge-auto-improve
description: "Automatically improve knowledge base files using a detect-improve-evaluate-keep/discard loop. Use when acting on a knowledge base health report or setting up a self-evolving documentation system."
intent: >-
  Implement the self-evolving knowledge base concept inspired by Karpathy's autoresearch and the Zeabur "Zebra Manual" approach. Given a health report (from `knowledge-base-health`) or a target directory, run an iterative improvement loop: detect the weakest files, generate improvements, evaluate the delta, and interactively confirm changes. Designed for safe, incremental documentation improvement.
type: workflow
theme: agentic-workflow
best_for:
  - "Fixing documentation issues identified by a health audit"
  - "Setting up a self-improving knowledge base"
  - "Batch-improving stale or poorly structured docs"
scenarios:
  - "Fix the issues found in our knowledge base health report"
  - "Auto-improve the 5 worst-scoring docs in our wiki"
  - "Set up a weekly knowledge base improvement cycle"
estimated_time: "15-30 min"
---

# Knowledge Base Auto-Improve

Automatically improve knowledge base files through an iterative detect-improve-evaluate loop.

**Use when:** Acting on a health audit, fixing documentation debt, or establishing a recurring improvement cycle.

**Related skill:** [`knowledge-base-health`](../cresclab-agentic-flow--knowledge-base-health/SKILL.md) — Produces the health report this skill consumes.

## The Loop: Detect → Improve → Evaluate → Keep/Discard

Inspired by Karpathy's autoresearch principle and the Zeabur "Zebra Manual" self-evolution approach:

```
┌─────────┐     ┌─────────┐     ┌──────────┐     ┌──────────────┐
│ Detect  │────>│ Improve │────>│ Evaluate │────>│ Keep/Discard │
└─────────┘     └─────────┘     └──────────┘     └──────┬───────┘
     ^                                                    │
     └────────────────────────────────────────────────────┘
```

### Phase 1: Detect

**Input options:**
- A health report JSON from `knowledge-base-health`
- A directory path to scan (runs health check internally)
- A list of specific files to improve

**Selection criteria:**
- Rank files by health score (lowest first)
- Default: select top 5 worst-scoring files
- User can specify: `--limit N` or `--min-score X` (only files scoring below X)

Present the selected files and their current scores for confirmation before proceeding.

### Phase 2: Improve

For each selected file, generate improvements based on the detected issues:

| Issue Type | Improvement Action |
|------------|-------------------|
| Missing frontmatter | Add YAML frontmatter (title, description, date) |
| Broken heading hierarchy | Restructure headings to proper nesting |
| Stale content | Flag sections that reference outdated versions/dates; suggest updates |
| Broken internal links | Fix paths, suggest closest matching file if target moved |
| Missing code language | Add language annotations to fenced code blocks |
| Excessive section length | Suggest split points with heading proposals |

**Scope controls:**
- `--structure-only` — Fix formatting without changing prose content
- `--dimension <name>` — Only fix issues in one dimension (freshness, structure, links, coverage)
- `--dry-run` — Show proposed changes without applying

### Phase 3: Evaluate

For each improved file:
1. Show a diff of proposed changes
2. Re-calculate the file's health score (before → after)
3. Display score delta: `setup.md: 45 → 78 (+33)`

### Phase 4: Keep/Discard

Interactive confirmation per file:
- **Accept** — Apply changes
- **Reject** — Discard changes for this file
- **Edit** — Open for manual adjustment before accepting
- **Accept all** — Batch accept remaining files

## Safety Guarantees

1. **Git-aware** — If in a git repo, each accepted file gets its own commit with message: `docs: improve [filename] (health score N → M)`
2. **No deletions** — Never delete files; only modify content
3. **No content invention** — Structure fixes are deterministic; content suggestions are clearly marked with `<!-- TODO: verify -->` comments
4. **Reversible** — All changes in discrete commits, easily reverted

## Setting Up a Recurring Cycle

To implement the "weekly auto-improvement" pattern from the Zeabur talk:

1. Run `/kb-health` to establish baseline
2. Run `/kb-improve` to fix the worst offenders
3. Schedule weekly execution (e.g., via cron or CI):
   ```bash
   # Example: weekly Monday improvement cycle
   claude -p "Run /kb-health on ./docs, then /kb-improve --limit 3 --auto-accept-structure"
   ```
4. Track score trends over time in health report history

## Anti-patterns

- Do NOT rewrite prose content wholesale — preserve the author's voice and intent
- Do NOT improve files that score above 85 — focus effort on high-impact improvements
- Do NOT skip the evaluation phase — always show diffs before applying
- Do NOT batch more than 10 files per run — keep changes reviewable
