---
description: Audit a knowledge base and score its health across coverage, freshness, structure quality, and link integrity
argument-hint: "<path to knowledge base root>"
---

# /kb-health -- Knowledge Base Health Audit

Scan a markdown-based knowledge base and produce a scored health report with actionable improvement items.

## Invocation

```
/kb-health ./docs
/kb-health ~/repos/company/wiki
/kb-health .                    # audit current directory
/kb-health ./docs --format json # machine-readable output for CI
```

## Workflow

### Step 1: Scan

Apply the **knowledge-base-health** skill:
- Discover all markdown files in the target directory
- Parse index/README for declared scope

### Step 2: Score

Evaluate four dimensions (weighted):
- **Coverage (20%)** — Are declared topics documented?
- **Freshness (30%)** — How recently was each file updated?
- **Structure Quality (25%)** — Frontmatter, heading hierarchy, code blocks?
- **Link Integrity (25%)** — Do internal links resolve?

### Step 3: Report

Produce a health report with:
- Overall score (0-100) and letter grade (A-F)
- Per-dimension breakdown
- Top issues ranked by severity
- Actionable items for each issue

## Output

Markdown report printed to conversation. Optionally saved as `kb-health-report.md` or `.json`.

## Next Steps

After the audit, offer:
- `/kb-improve` — Auto-fix the identified issues
- Re-run after improvements to track score changes
