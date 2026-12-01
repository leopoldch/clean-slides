# clean-slides

A Claude Code skill that builds Google Slides decks in a clean, minimal style: white page, Arial,
a short label title, one bold takeaway per slide, one native chart or light table, LaTeX equations,
a small grey footnote. Few words, lots of air.

<p align="center">
  <img src="assets/example-bars.svg" alt="Example slide: horizontal bar chart comparing latencies, the highlighted method in blue" width="720">
</p>

<p align="center">
  <img src="assets/example-line.svg" alt="Example slide: line chart of validation error over epochs with a dashed baseline" width="355">
  <img src="assets/example-table.svg" alt="Example slide: table of hypotheses with coloured statuses" width="355">
</p>

Every slide follows the same anatomy, so the eye always finds the message at the same spot:

| | |
|---|---|
| **Label title** | 1 to 5 words naming the topic |
| **Message** | the takeaway, in bold, one line |
| **Why line** | optional grey context |
| **One visual** | bars, line, table, two columns or 3–5 bullets, built from native shapes so it stays editable |
| **Footnote** | source and caveats, small and grey |

Colour carries meaning, never decoration: blue for your method, greys for the alternatives and baselines.

*The examples above use illustrative data.*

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
