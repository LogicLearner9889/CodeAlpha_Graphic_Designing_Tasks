# Task 4: Storyboarding Design

A storyboard that visualizes a narrative and user journey as a sequence of visual scenes: **"The Last-Minute Gift"**, following one shopper (Maya) from need to delight in 8 frames.

## Objective

Design storyboards to visualize narratives and user journeys.

| Key focus area | How this project covers it |
|---|---|
| Break concepts into visual scenes or frames | 8 frames, one idea each, with shot type and timing |
| Develop compelling sequences for videos, animations, or user flows | Need > Search > Browse > Decide > Obstacle > Resolution > Payoff > Emotional close |
| Collaborate with content creators and animators | Shot list, style guide, asset list and handoff steps |

## Story Summary

**Persona:** Maya, 28, a busy professional who needs a birthday gift for a friend by tomorrow.

| Frame | Shot | Scene | Time |
|---|---|---|---|
| 1 | Medium | Maya sees a reminder: Sam's birthday is tomorrow | 3s |
| 2 | Close-up | She searches "gift" in the shopping app and applies filters | 3s |
| 3 | Over-the-shoulder | She scrolls results and taps a product | 4s |
| 4 | Close-up | Product page: photo, price, delivery, Add to Cart | 4s |
| 5 | Split frame | Cart error: "Out of stock" (the obstacle) | 3s |
| 6 | Close-up | App suggests a similar gift with next-day delivery | 3s |
| 7 | Wide | Checkout completes, confirmation appears | 3s |
| 8 | Medium | Next day: Sam opens the gift and smiles | 4s |

**Total running time:** 27 seconds

## Files

| File | Description |
|---|---|
| `Task4_Storyboard_Design.pdf` | Final storyboard (6 pages) |
| `generate_storyboard.py` | Python script that generates the PDF |
| `README.md` | This file |

### PDF contents

1. Cover
2. Project overview, persona and emotional journey curve
3. Frames 1-4
4. Frames 5-8
5. Shot list (action, on-screen text/audio, camera/transitions, timing)
6. Production notes (style guide, asset list, audio, tool workflow, collaboration, deliverables)

## Tools

- **Storyboard That**: quick first draft of the scenes
- **Procreate**: loose hand-drawn thumbnails
- **Adobe Illustrator**: clean vector characters and UI frames
- **Photoshop**: lighting, color grading and key-frame polish

The PDF in this submission was generated with Python and ReportLab. The scenes are simple vector drawings meant to be redrawn in the tools above for final production.

## Style Guide

- **Aspect ratio:** 16:9 for video, 9:19.5 for UI frames
- **Palette:** Navy `#1F2A44`, Teal `#14B8A6`, Amber `#F59E0B`, Coral `#EF4444`
- **Typography:** Clean sans-serif (Helvetica / Inter)
- **Characters:** Flat vector style, consistent outfit colors (Maya wears teal)
- **Mood:** Warm and friendly, with a cooler tone only for the obstacle frame

## Regenerate the PDF

Requirements: Python 3.8+ and ReportLab.

```bash
pip install reportlab
python generate_storyboard.py
```

This creates `Task4_Storyboard_Design.pdf` in the same folder.

## Collaboration and Handoff

1. Share the storyboard with the content creator to confirm script and tone.
2. The animator reviews timing and transitions (Frames 2, 5 and 7).
3. Hold one feedback round, then lock the frames.
4. Build an animatic (storyboard with timing and audio) before final animation.

## Deliverables

- Storyboard PDF
- Shot list with timing
- Character and asset list
- Style guide
- Source script and README
