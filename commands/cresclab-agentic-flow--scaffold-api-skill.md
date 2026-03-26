---
description: Turn any API into a Claude Code skill — parse spec, select endpoints, generate SKILL.md and command files
argument-hint: "<api-spec-url, docs-url, or service-name>"
---

# /scaffold-api-skill -- API to Skill Generator

Transform any API into a reusable Claude Code skill. The meta-skill for making services agent-accessible.

## Invocation

```
/scaffold-api-skill https://api.example.com/openapi.json
/scaffold-api-skill https://docs.stripe.com/api
/scaffold-api-skill our internal deployment API (POST /deploy, GET /status)
/scaffold-api-skill                          # starts interactive collection
```

## Workflow

### Step 1: Parse API

Apply the **api-skill-scaffold** skill:
- Accept OpenAPI spec, docs URL, or manual description
- Extract endpoints, auth scheme, and data models

### Step 2: Select Scope

Present discovered endpoints and let the user choose:
- All endpoints
- Specific resource groups
- Cherry-picked individual endpoints

### Step 3: Configure Auth

- Determine auth type (API key, Bearer, OAuth)
- Define environment variable name
- Generate setup instructions

### Step 4: Generate Files

Produce:
- `~/.claude/skills/<namespace>--<service>/SKILL.md`
- `~/.claude/commands/<namespace>--<command>.md` (optional)

### Step 5: Validate

Offer a smoke test — one real API call to verify auth and connectivity.

## Output

Ready-to-use skill files installed in `~/.claude/skills/` and `~/.claude/commands/`.

## Next Steps

After scaffolding, offer:
- Test the skill with a sample scenario
- Chain with other API skills for composite workflows
- Optimize with the iteration loop (test → observe → reflect → correct)
