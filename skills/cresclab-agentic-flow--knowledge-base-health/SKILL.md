---
name: knowledge-base-health
description: "Audit a markdown-based knowledge base across four dimensions — coverage, freshness, structure quality, and link integrity — producing a scored health report. Use when assessing documentation quality or setting up a knowledge improvement loop."
intent: >-
  Implement the "knowledge base health dashboard" concept: scan a directory of markdown files and score health across four weighted dimensions (coverage 20%, freshness 30%, structure quality 25%, link integrity 25%). Produces a report with per-file scores, an overall grade, and actionable improvement items. Output can be consumed by the `knowledge-auto-improve` skill for automated fixes.
type: interactive
theme: agentic-workflow
best_for:
  - "Auditing documentation or knowledge base quality"
  - "Setting up a self-improving knowledge base loop"
  - "Identifying stale, broken, or poorly structured docs"
scenarios:
  - "How healthy is our internal documentation?"
  - "Audit our wiki and tell me what needs updating"
  - "Score our knowledge base so we can prioritize improvements"
estimated_time: "5-15 min"
---

# Knowledge Base Health Audit

Audit a markdown-based knowledge base and produce a scored health report across four dimensions.

**Use when:** Assessing documentation quality, identifying improvement priorities, or setting up a recurring health check.

**Related skill:** [`knowledge-auto-improve`](../cresclab-agentic-flow--knowledge-auto-improve/SKILL.md) — Consumes this report to automatically fix issues.

## Arguments

- `$KB_PATH`: Root directory of the knowledge base (default: current working directory)
- `$FRESHNESS_THRESHOLD`: Days before a file is considered stale (default: 90)
- `$OUTPUT_FORMAT`: `markdown` (default) or `json`

## Health Dimensions

### 1. Coverage (Weight: 20%)

Measures whether the knowledge base covers its declared scope.

**How to assess:**
- Parse README or index file for declared topics/sections
- Check each declared topic has corresponding content files
- Identify orphan files not linked from any index
- Score = (documented topics / declared topics) × 100

### 2. Freshness (Weight: 30%)

Measures how recently content has been updated.

**How to assess:**
- Use `git log` to find last modification date per file (fall back to filesystem mtime if not in git)
- Classify files: fresh (< 30 days), aging (30-90 days), stale (> 90 days)
- Score = weighted average: fresh files × 1.0, aging × 0.5, stale × 0.0
- Flag the 5 stalest files explicitly

### 3. Structure Quality (Weight: 25%)

Measures document formatting and organization consistency.

**How to assess per file:**
- Has YAML frontmatter (title, description, date)? (+20 pts)
- Heading hierarchy is correct (no skipped levels, starts with H1 or H2)? (+20 pts)
- Sections are reasonable length (50-500 words each)? (+20 pts)
- Code blocks have language annotations? (+20 pts)
- No excessive nesting (max 4 heading levels)? (+20 pts)

### 4. Link Integrity (Weight: 25%)

Measures whether internal references resolve correctly.

**How to assess:**
- Extract all markdown links `[text](url)` from all files
- Internal links: verify target file exists at resolved path
- Anchor links: verify heading anchor exists in target file
- External links: flag but do not check by default (optional `--check-external` flag)
- Score = (valid links / total links) × 100

## Scoring

- Each dimension: 0-100 points
- **Overall score** = Coverage × 0.20 + Freshness × 0.30 + Structure × 0.25 + Links × 0.25
- **Letter grade**: A (90-100), B (80-89), C (70-79), D (60-69), F (<60)

## Output: Markdown Report

```markdown
# Knowledge Base Health Report

**Path:** /path/to/kb
**Date:** YYYY-MM-DD
**Files scanned:** N
**Overall Score:** 75/100 (C)

## Dimension Scores

| Dimension | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Coverage | 80 | 20% | 16.0 |
| Freshness | 65 | 30% | 19.5 |
| Structure | 85 | 25% | 21.3 |
| Links | 72 | 25% | 18.0 |
| **Total** | | | **74.8** |

## Top Issues

1. [file.md] — Stale: last updated 180 days ago
2. [guide.md] — Broken link: ./missing-page.md not found
3. [setup.md] — No frontmatter
...

## Action Items

- [ ] Update [file.md] — content may be outdated
- [ ] Fix broken link in [guide.md] line 42
- [ ] Add frontmatter to [setup.md]
```

## Output: JSON (for CI integration)

When `$OUTPUT_FORMAT` is `json`, produce a machine-readable structure suitable for CI pipelines or the `knowledge-auto-improve` skill:

```json
{
  "path": "/path/to/kb",
  "date": "2026-03-25",
  "overall_score": 74.8,
  "grade": "C",
  "dimensions": { ... },
  "issues": [ ... ],
  "action_items": [ ... ]
}
```

## Anti-patterns

- Do NOT modify any files during the audit — this skill is read-only
- Do NOT check external URLs by default — network calls are slow and may be unreliable
- Do NOT penalize small knowledge bases — score relative to declared scope, not absolute size
