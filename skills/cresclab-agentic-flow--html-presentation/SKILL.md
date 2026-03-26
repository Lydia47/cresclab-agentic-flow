---
name: html-presentation
description: "Generate brand-consistent HTML presentations with keyboard navigation, replacing template-based tools like Gamma or PowerPoint. Use when creating slides from a topic, outline, or brain dump."
intent: >-
  Generate a complete, self-contained HTML presentation file with embedded CSS — no external dependencies, fully offline-capable. Supports keyboard navigation, multiple slide layouts, and automatic brand integration via `brand-asset-kit`. The core philosophy: making slides is essentially "dumping your brain," and conversation is the most natural way to do it. HTML gives unlimited creative capability compared to template-locked tools.
type: workflow
theme: agentic-workflow
best_for:
  - "Creating presentations from a topic or rough outline"
  - "Building brand-consistent slide decks without design tools"
  - "Replacing Gamma/PowerPoint with AI-generated HTML slides"
scenarios:
  - "I need to make a presentation about our Q3 results"
  - "Turn my meeting notes into a slide deck"
  - "Create a pitch deck for our new product"
estimated_time: "10-20 min"
---

# HTML Presentation Generator

Generate self-contained HTML slide decks with keyboard navigation, brand consistency, and zero external dependencies.

**Use when:** Creating presentations from any input — a topic, outline, meeting notes, or raw ideas. Output is a single HTML file viewable in any browser.

**Related skill:** [`brand-asset-kit`](../cresclab-agentic-flow--brand-asset-kit/SKILL.md) — Automatically consumed for brand colors, fonts, and logos.

## Workflow

### Step 1: Collect Input

Accept presentation content in any form:
- A topic or title ("Q3 product review")
- A rough outline or bullet points
- Meeting notes or document to summarize
- A full script to visualize

Ask for:
1. **Target audience** — Who will see this?
2. **Slide count preference** — Concise (8-12) or comprehensive (15-25)?
3. **Tone** — Formal, casual, technical, inspirational?

### Step 2: Brand Integration

1. Check for `brand-kit.json` in `.claude/` or `~/.claude/brand-kits/`
2. If found, apply colors, typography, and logo automatically
3. If not found, ask: use brand-asset-kit skill to set up, or proceed with a clean default theme?

### Step 3: Generate Outline

Produce a structured outline as a numbered list:
```
1. Title Slide — [title, subtitle, speaker]
2. Agenda — [3-5 key topics]
3. Section: [topic] — [key points]
...
N. Closing / CTA — [takeaway, contact]
```

Present the outline for user approval before generating HTML. Accept modifications.

### Step 4: Generate HTML

Produce a single HTML file with these characteristics:

**Architecture:**
- Single `<html>` file, all CSS embedded in `<style>`
- Each slide is a `<section class="slide">` element
- No external CDN dependencies (offline-capable)
- Logo referenced via relative path or inline SVG

**Navigation:**
- Arrow keys (left/right) and spacebar for slide advancement
- Escape key for overview mode (grid of all slides)
- Slide counter display (e.g., "5 / 18")
- Touch swipe support for mobile viewing

**Responsive:**
- 16:9 aspect ratio default, centered in viewport
- Scales to fit screen while maintaining proportions

### Step 5: Iterate

After generating, offer:
- "Edit slide N" — Modify specific slide content or layout
- "Add a slide after N" — Insert new content
- "Change layout of slide N" — Switch layout type
- "Adjust overall theme" — Modify colors/fonts globally

## Available Layouts

| Layout | Use For |
|--------|---------|
| `title` | Opening slide with title, subtitle, optional logo |
| `section-header` | Section divider with large text |
| `two-column` | Side-by-side content (text+image, comparison) |
| `content` | Standard bullets/text with optional heading |
| `image-focus` | Full-bleed image with overlay text |
| `quote` | Large quotation with attribution |
| `code-demo` | Syntax-highlighted code block |
| `data-chart` | Key metrics, bar/pie representation via CSS |
| `closing` | CTA, contact info, thank you |

## Constraints

- Maximum 40 slides per presentation
- No `<iframe>` elements
- No external JavaScript CDN links
- All images must be referenced via relative paths or data URIs
- Presenter notes stored in `data-notes` attributes (accessible via browser console)

## Anti-patterns

- Do NOT use reveal.js or other slide frameworks — generate vanilla HTML/CSS/JS
- Do NOT create separate CSS files — everything embedded in one HTML file
- Do NOT use placeholder content — every slide must have real content from the user's input
