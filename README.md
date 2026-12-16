# Mastering Claude: AI Training Guide for Biosteel

**English** · [Español](README.es.md)

Interactive training guide that teaches the staff of Biosteel de Colombia to use Claude, an AI assistant, at work. It turns the company's training material into a web course with 4 levels and 16 modules, plus a prompt cookbook, videos, a slide deck and an evaluation.

## Contents

| Level | Topics |
|---|---|
| 1. Fundamentals | What generative AI and Claude are, access and first conversation, anatomy of a good prompt (context · task · format), what to expect and not expect |
| 2. Daily productivity | Writing and improving documents, summaries, reusable templates, practical cases by area at Biosteel |
| 3. Expert work | Structured step-by-step prompts, analysis of Excel, PDF and CSV files, chained tasks with Projects, verification and quality control |
| 4. Mastery, ethics and application | Reusable prompts (Skills) for each role, information security and Colombian regulations, workplace ethics, final project: a personalized assistant |

Also included: a prompt cookbook, video lessons, a presentation deck, an evaluation and a downloadable manual (`assets/manual.pdf`).

## Tech stack

HTML · React (JSX loaded in the browser) · CSS · no build step

## Getting started

Open `index.html` in a browser, or serve the folder with any static server (for example `python3 -m http.server`).

## Project structure

```
index.html          # entry point
guia/data.js        # course content (levels, modules, cookbook)
guia/*.jsx          # views: core, evaluation, cookbook, videos, deck
guia/styles.css     # styles
assets/manual.pdf   # training manual
```

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
