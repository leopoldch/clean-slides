# clean-slides

A Claude Code skill that builds Google Slides decks in a clean, minimal style: white page, Arial,
a short label title, one bold takeaway per slide, one native chart or light table, LaTeX equations,
a small grey footnote. Few words, lots of air.

## Install

In Claude Code:

```
/plugin marketplace add leopoldch/clean-slides
/plugin install clean-slides@clean-slides
```

Then just ask for a presentation ("fais-moi 5 slides sur…", "make a deck about…").

Update later with `/plugin marketplace update clean-slides`.

## Requirements

- **Google Slides + Google Drive connectors** enabled in Claude (the skill edits real Google Slides decks).
  Without them, it can fall back to a `.pptx` file in the same style.
- **Python 3** (scripts use the standard library).
- *Optional, for equations:* LaTeX with `dvipng` (MacTeX / TeX Live) and Pillow (`pip install pillow`).
  Without them, equations stay as text.
