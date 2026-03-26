---
name: social-media-visual
description: "Generate brand-consistent social media graphics as HTML/SVG with pixel-perfect text rendering. Use when creating visual content for Threads, Instagram, LinkedIn, or other platforms."
intent: >-
  Generate social media visuals using HTML/SVG rendering instead of AI image generation. This ensures 100% accurate text and logos — no hallucinated characters or distorted brand marks. Output is an HTML file that can be screenshotted or exported to PNG via a browser. Integrates with `brand-asset-kit` for automatic brand consistency.
type: workflow
theme: agentic-workflow
best_for:
  - "Creating social media graphics with accurate text and logos"
  - "Generating Threads, IG, or LinkedIn post images"
  - "Producing carousel slides for social media"
scenarios:
  - "Create an Instagram post announcing our new feature"
  - "Make a Threads carousel about our Q3 highlights"
  - "Generate a LinkedIn banner for our product launch"
estimated_time: "5-15 min"
---

# Social Media Visual Generator

Generate brand-consistent social media graphics using HTML/SVG rendering for pixel-perfect text accuracy.

**Use when:** Creating visual content for social platforms. Unlike AI image generation, HTML/SVG ensures text and logos render correctly every time.

**Related skill:** [`brand-asset-kit`](../cresclab-agentic-flow--brand-asset-kit/SKILL.md) — Automatically consumed for brand colors, fonts, and logos.

## Workflow

### Step 1: Collect Requirements

1. **Platform and format** — Which platform? What format?
2. **Content** — Key message, supporting text, CTA
3. **Visual style** — Photo background, solid color, gradient, pattern?
4. **Assets** — Any images, icons, or logos to include?

### Step 2: Brand Integration

1. Check for `brand-kit.json` — apply colors, fonts, logo automatically
2. If not found, ask: set up via brand-asset-kit, or specify colors manually?

### Step 3: Generate HTML

Produce a single HTML file with:
- Exact platform dimensions set via CSS (`width`/`height` in px)
- All text as HTML elements (never as part of a generated image)
- Logos as `<img>` or inline `<svg>` (never rasterized text)
- Self-contained — no external dependencies

### Step 4: Export Guidance

Provide instructions for converting HTML to image:
- **Manual**: Open in browser → screenshot at exact dimensions
- **Automated**: `npx puppeteer screenshot` one-liner (if Node.js available)

## Platform Specifications

| Platform | Format | Dimensions | Aspect Ratio |
|----------|--------|------------|--------------|
| Instagram | Post | 1080 × 1080 px | 1:1 |
| Instagram | Story / Reel | 1080 × 1920 px | 9:16 |
| Instagram | Carousel | 1080 × 1350 px | 4:5 |
| Threads | Post | 1080 × 1350 px | 4:5 |
| LinkedIn | Post | 1200 × 627 px | 1.91:1 |
| LinkedIn | Carousel | 1080 × 1080 px | 1:1 |
| Facebook | Post | 1200 × 630 px | 1.91:1 |
| X/Twitter | Post | 1200 × 675 px | 16:9 |

## Composition Templates

### Announcement
Large headline + supporting text + CTA + logo in corner. Best for product launches, feature announcements.

### Quote Card
Large quotation marks + quote text + attribution + subtle brand accent. Best for thought leadership, testimonials.

### Data Highlight
Big number/stat + context label + supporting detail + brand bar. Best for metrics, achievements, milestones.

### Carousel Slide
Consistent header/footer across slides + numbered indicator + varying body content. Generate multiple HTML files (one per slide).

## Text Accuracy Protocol

This is the core advantage over AI image generation:

1. **All visible text** must be HTML `<p>`, `<h1>`-`<h6>`, or `<span>` elements
2. **Logos** must be `<img src="...">` or inline `<svg>` — never drawn via canvas
3. **Icons** use Unicode characters or inline SVG — never AI-generated glyphs
4. **No `<canvas>` text rendering** — canvas cannot guarantee font fidelity

## Anti-patterns

- Do NOT use AI image generation for text or logos — that defeats the purpose
- Do NOT use external font CDNs — embed font-face declarations or use system fonts
- Do NOT create overly complex layouts — social media visuals should be scannable in 2 seconds
- Do NOT exceed 3 font sizes per visual — maintain visual hierarchy
