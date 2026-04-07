# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a set of HTML/CSS lab exercises (task1.html through task17.html) for a web development student (Faheem Naveed). There is no build system, package manager, or JavaScript framework — files open directly in a browser.

## Running the Project

Open any `.html` file directly in a browser, or use a local dev server:

```bash
# Python (no install needed)
python3 -m http.server 8080

# Then open http://localhost:8080/taskN.html
```

## File Structure

- `task1.html` – task16.html: Individual lab exercises, each self-contained with inline `<style>` blocks
- `task17.html`: CSS debugging exercise
- `style.css`: External stylesheet used only by `task6.html` (demonstrates external CSS linking)

## Task Topics

| Task | Topic |
|------|-------|
| 1 | HTML boilerplate, basic structure |
| 2 | Semantic HTML (article/movie page) |
| 3 | Lists (ordered/unordered) |
| 4 | Tables |
| 5 | Forms |
| 6 | CSS selectors + external stylesheet (`style.css`) |
| 7 | CSS box model |
| 8 | Navigation menu styling |
| 9 | Flexbox |
| 10 | Blog layout |
| 11 | Polished table styling |
| 12 | CSS transitions/hover effects |
| 13 | Portfolio page |
| 14 | Pricing cards layout |
| 15 | Login form |
| 16 | SaaS landing page |
| 17 | CSS debugging exercise |

## Conventions

- All CSS (except task6) is inline in `<style>` tags within each HTML file — do not extract to external files unless asked.
- Each file is independent; do not share styles across tasks.
- The student name used in content is "Ali Hassan" (persona used in exercises) / "Faheem Naveed" (real student name in task1).
