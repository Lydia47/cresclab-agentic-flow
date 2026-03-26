---
description: Auto-improve knowledge base files using a detect-improve-evaluate-keep/discard loop
argument-hint: "[path or health-report.json]"
---

# /kb-improve -- Knowledge Base Auto-Improve

Run an iterative improvement loop on knowledge base files — detect weaknesses, generate fixes, evaluate results, confirm changes.

## Invocation

```
/kb-improve ./docs
/kb-improve kb-health-report.json           # use existing health report
/kb-improve ./docs --limit 3                # only fix top 3 worst files
/kb-improve ./docs --structure-only         # only fix formatting, not content
/kb-improve ./docs --dry-run                # show proposed changes without applying
```

## Workflow

### Step 1: Detect

Apply the **knowledge-auto-improve** skill:
- Accept a health report or scan the directory fresh
- Rank files by health score, select the worst N

### Step 2: Improve

For each file, generate fixes:
- Add missing frontmatter
- Fix heading hierarchy
- Repair broken internal links
- Flag stale content for review

### Step 3: Evaluate

Show per-file:
- Diff of proposed changes
- Score before → after
- Confidence level of each change

### Step 4: Confirm

Interactive per-file: accept / reject / edit / accept-all.
Each accepted change becomes a discrete git commit (if in a repo).

## Output

Modified files with improved health scores. Summary of changes applied.

## Next Steps

After improving, offer:
- `/kb-health` — Re-run audit to verify improvement
- Set up a recurring cycle with `/loop` or `/schedule`
