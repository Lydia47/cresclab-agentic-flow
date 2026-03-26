---
description: Generate an HTML presentation from a topic, outline, or brain dump — brand-consistent, offline-capable, keyboard-navigable
argument-hint: "<topic, outline, or paste content>"
---

# /make-slides -- HTML Presentation Generator

Create a self-contained HTML slide deck from any input. Replaces Gamma/PowerPoint with unlimited creative capability.

## Invocation

```
/make-slides Q3 product review for the board
/make-slides [paste meeting notes or outline]
/make-slides pitch deck for Series A investors, 12 slides, formal tone
/make-slides                    # starts interactive collection
```

## Workflow

### Step 1: Understand the Input

Accept any form: topic, outline, notes, document, or raw ideas. Extract the core message and structure.

### Step 2: Brand Setup

Apply the **brand-asset-kit** skill:
- Check for existing `brand-kit.json`
- If found, apply automatically
- If not, offer to set up or use a clean default theme

### Step 3: Outline First

Apply the **html-presentation** skill:
- Generate a numbered slide outline
- Present for user review and modification
- Only proceed to HTML generation after confirmation

### Step 4: Generate & Iterate

- Produce the complete HTML file
- Open for review
- Accept targeted edits: "change slide 5", "add a slide after 3", "make it more visual"

## Output

A single `.html` file saved to the current directory, viewable in any browser with keyboard navigation (arrow keys, spacebar, escape for overview).

## Next Steps

After generating, offer:
- `/social-visual` — Extract key slides as social media graphics
- Export to PDF via browser print
