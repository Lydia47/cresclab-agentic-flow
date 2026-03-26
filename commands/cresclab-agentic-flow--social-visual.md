---
description: Create brand-consistent social media graphics as HTML/SVG with pixel-perfect text — for Threads, Instagram, LinkedIn, and more
argument-hint: "<platform> <content description>"
---

# /social-visual -- Social Media Visual Generator

Generate social media graphics using HTML/SVG rendering for 100% accurate text and logos. No AI image generation hallucinations.

## Invocation

```
/social-visual instagram post announcing our new feature launch
/social-visual threads carousel 5 slides about Q3 highlights
/social-visual linkedin banner for product launch, professional tone
/social-visual                  # starts interactive collection
```

## Workflow

### Step 1: Platform & Content

Determine platform, format, and content from the user's input. If not specified, ask.

### Step 2: Brand Integration

Apply the **brand-asset-kit** skill:
- Auto-load `brand-kit.json` if available
- Otherwise collect brand basics interactively

### Step 3: Generate

Apply the **social-media-visual** skill:
- Produce HTML file(s) at exact platform dimensions
- All text as HTML elements (never AI-generated images)
- Logos as `<img>` or inline SVG

### Step 4: Export Guidance

Provide conversion instructions:
- Manual: open in browser → screenshot
- Automated: puppeteer one-liner if Node.js available

## Output

One HTML file per visual (or multiple for carousels), saved to current directory.
