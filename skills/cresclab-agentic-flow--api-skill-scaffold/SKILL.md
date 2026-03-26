---
name: api-skill-scaffold
description: "Transform any API into a Claude Code skill by parsing its spec, selecting endpoints, and generating SKILL.md and command files. Use when making a service accessible to AI agents as a reusable skill."
intent: >-
  Implement the core Step 4 concept: "Any service with an API can become a Skill." Given an OpenAPI spec, API documentation URL, or manual endpoint description, interactively guide the user through selecting relevant endpoints and generate a complete, standards-compliant Claude Code skill (SKILL.md + optional command.md). Handles auth setup via environment variables, supports skill chaining, and includes a smoke test protocol.
type: interactive
theme: agentic-workflow
best_for:
  - "Turning a SaaS product's API into a Claude Code skill"
  - "Making internal APIs accessible to AI agents"
  - "Building composable skill chains across multiple services"
scenarios:
  - "Turn our deployment API into a skill so Claude can deploy services"
  - "Make Stripe's API available as a Claude Code skill"
  - "I want to chain a payment skill with a deployment skill"
estimated_time: "15-30 min"
---

# API Skill Scaffold

Transform any API into a Claude Code skill — the meta-skill for creating new skills.

**Use when:** Making any API-backed service usable by Claude Code agents. This is the implementation of "any service with an API can become a Skill."

## Input Modes

Accept API information in three ways:

### 1. OpenAPI/Swagger Spec
```
Provide an OpenAPI spec URL or file path
→ Parse all endpoints, models, and auth schemes automatically
```

### 2. API Documentation URL
```
Provide a documentation page URL
→ Extract endpoints, parameters, and auth requirements from docs
```

### 3. Manual Description
```
Describe the API conversationally:
- Base URL
- Auth method (API key, OAuth, Bearer token)
- Key endpoints (method, path, params, response)
```

## Generation Pipeline

### Step 1: Parse and Discover

- Extract all available endpoints with their methods, parameters, and descriptions
- Identify authentication scheme
- Group endpoints by resource/domain

Present a summary table:
```
Found 12 endpoints in 3 groups:
  Deployments: POST /deploy, GET /deploy/:id, DELETE /deploy/:id
  Projects: GET /projects, POST /projects, ...
  Domains: POST /domains, ...
```

### Step 2: Select Scope

Ask the user which endpoints to include in the skill:
- **All** — Full API coverage
- **Select groups** — Pick specific resource groups
- **Cherry-pick** — Choose individual endpoints

For each selected endpoint, confirm:
- Trigger scenario (when should Claude use this?)
- Required vs. optional parameters
- Default values for common parameters

### Step 3: Configure Auth

Guide environment variable setup:

1. Determine auth type (API key header, Bearer token, OAuth client credentials)
2. Define env var name: `<SERVICE_NAME>_API_KEY` (e.g., `ZEABUR_API_KEY`)
3. Generate instructions for the user to set the env var
4. Skill references env var name only — never stores the actual secret

### Step 4: Generate Skill Files

Produce two files:

**SKILL.md** — Following the standard skill format:
```yaml
---
name: <service>-integration
description: "<what it does>. Use when <trigger scenarios>."
type: component
theme: integrations
---
```

Body includes:
- Purpose section explaining what the API does
- Available operations with parameters
- Authentication setup instructions
- Example usage scenarios
- Error handling guidance

**Command .md** (optional) — If the skill benefits from a slash command:
```yaml
---
description: "<short description>"
argument-hint: "<expected args>"
---
```

### Step 5: Add Composability

If the user has other API skills or mentions chaining:
- Add cross-references in the SKILL.md
- Document input/output contracts for skill chaining
- Example chain: Skill A output → Skill B input

```markdown
## Composability

This skill can chain with:
- [`payment-integration`](../payment-integration/SKILL.md) — After deployment, set up billing
- [`notification-integration`](../notification-integration/SKILL.md) — Notify team on deploy success
```

### Step 6: Validate

Suggest a smoke test:
1. Make one real API call with minimal parameters
2. Verify response matches expected schema
3. Confirm auth works
4. Report: "Skill validated — API responded with 200 OK"

If the user opts for dry-run, simulate the call and show what would be sent.

## Iteration Loop for Existing Skills

For skills already created, support an optimization cycle:

1. **Test** — Run the skill through a sample scenario
2. **Observe** — Check if the execution path wastes tokens (unnecessary API calls, redundant data fetching)
3. **Reflect** — Identify which parameters could have defaults, which endpoints are never used
4. **Correct** — Update the SKILL.md to be leaner and faster

This mirrors the Zeabur talk's emphasis on building an iteration closed-loop for skills.

## Output File Locations

Generated files go to:
- Skill: `~/.claude/skills/<namespace>--<service>-integration/SKILL.md`
- Command: `~/.claude/commands/<namespace>--<command-name>.md`

The namespace defaults to `cresclab-agentic-flow--` but can be customized.

## Anti-patterns

- Do NOT hardcode API keys or tokens — always use environment variables
- Do NOT include every endpoint by default — select only what's useful for agent workflows
- Do NOT skip auth validation — an unauthenticated skill will fail silently
- Do NOT create overly verbose skills — keep SKILL.md under 2000 words; use references/ for detailed API docs
