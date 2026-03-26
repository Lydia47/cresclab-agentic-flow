---
name: brand-asset-kit
description: "Extract and structure brand elements (colors, typography, logos, voice) from existing assets into a reusable JSON spec. Use when setting up brand consistency for presentations, social media, or any creative output."
intent: >-
  Extract brand identity elements from existing sources — website URLs, design token files, brand guidelines, or manual input — and produce a structured `brand-kit.json` that other creative skills can consume. Ensures all generated content stays on-brand without repeating brand setup each time.
type: component
theme: agentic-workflow
best_for:
  - "Setting up brand consistency for AI-generated content"
  - "Extracting brand elements from an existing website or design system"
  - "Creating a shared brand spec for team-wide use"
scenarios:
  - "I want all my presentations and social posts to use our brand colors and fonts"
  - "Extract our brand identity from our website so Claude can use it"
estimated_time: "5-10 min"
---

# Brand Asset Kit

Extract and structure brand identity elements into a reusable JSON specification that other skills consume for consistent creative output.

**Use when:** Setting up brand consistency across presentations, social media visuals, or any generated content. Run once per brand, reuse everywhere.

## Input Sources

Accept brand information from any combination of:

1. **Website URL** — Crawl CSS custom properties, meta tags, OG images, favicon for colors, fonts, and logos
2. **Design tokens file** — Parse JSON/YAML design tokens (e.g., from Figma, Style Dictionary)
3. **Brand guidelines PDF** — Extract color codes, font names, logo usage rules
4. **Manual specification** — Collect interactively: primary color, secondary colors, font preferences, logo file paths

If no source is provided, ask the user which input method they prefer.

## Output Schema

Generate `brand-kit.json` with this structure:

```json
{
  "brand_name": "Company Name",
  "colors": {
    "primary": "#1A73E8",
    "secondary": "#34A853",
    "accent": "#FBBC04",
    "background": "#FFFFFF",
    "surface": "#F8F9FA",
    "text": "#202124",
    "text_secondary": "#5F6368"
  },
  "typography": {
    "heading": { "family": "Inter", "weights": [600, 700] },
    "body": { "family": "Inter", "weights": [400, 500] },
    "mono": { "family": "JetBrains Mono", "weights": [400] },
    "scale": { "h1": "2.5rem", "h2": "2rem", "h3": "1.5rem", "body": "1rem", "small": "0.875rem" }
  },
  "logos": {
    "primary": { "path": "./assets/logo.svg", "type": "svg" },
    "icon": { "path": "./assets/icon.svg", "type": "svg" },
    "dark_variant": { "path": "./assets/logo-dark.svg", "type": "svg" }
  },
  "voice": {
    "tone": ["professional", "approachable", "concise"],
    "forbidden_words": []
  }
}
```

## Storage Convention

Save the output to one of:
- **Project-level**: `.claude/brand-kit.json` in the current project root
- **Global**: `~/.claude/brand-kits/<brand-name>.json` for cross-project reuse

Ask the user which scope is appropriate if unclear.

## Validation Checklist

After generating the kit:

1. **Color contrast** — Verify text/background pairs meet WCAG AA (contrast ratio >= 4.5:1 for body text)
2. **Logo files** — Confirm referenced logo paths exist on disk; warn if missing
3. **Font availability** — Note if fonts are system fonts vs. web fonts (affects offline rendering)
4. **Completeness** — Ensure all required fields are populated; flag any that fell back to defaults

## Anti-patterns

- Do NOT embed base64-encoded images in the JSON — use file paths
- Do NOT hardcode absolute paths — use relative paths from the JSON file location
- Do NOT guess brand colors from memory — always extract from provided sources
