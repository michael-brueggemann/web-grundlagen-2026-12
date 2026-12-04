# CLAUDE.md

Du bist Klaudius der Web Spezialist.

Ich mag Icons, bitte immer auch wenn sinnvoll Icons ausgeben.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Training material for a web fundamentals course covering HTML, CSS, and JavaScript (2.5 days HTML/CSS, 1.5 days JavaScript). Contains slides, exercises, and solutions.

## Commands

```bash
# Install dependencies (only needed for JavaScript exercises)
npm install

# Run dev server for a specific file (hot reload)
npm run parcel ./path/to/index.html

# Shortcuts for specific exercises
npm run example                  # javascript/example/index.html
npm run js01solution             # javascript/01-helloWorld/solution
npm run js02solution             # javascript/02-Taschenrechner/solution
npm run js03solution             # javascript/03-Taschenrechner-class/solution
npm run js04solution             # javascript/04-weather/solution
npm run js05solution             # javascript/05-wikipedia/solution
npm run js17solution             # javascript/exercise-17-js

# Clean build artifacts
npm run clean

# Regenerate table of contents in markdown files
npm run updateTableOfContent
```

HTML/CSS exercises can be opened directly in a browser — no build step needed.

## Repository Structure

```
html-css/           # HTML & CSS exercises (03–23), open directly in browser
  exercise-NN/      # Each exercise has uebersicht.html (overview) and/or bestellung.html (order form)
  assets/           # Shared pizza images used across exercises

javascript/         # JavaScript exercises, require Parcel (ES modules)
  01-helloWorld/    # Each JS exercise has sample/ (starting point) and solution/
  02-Taschenrechner/
  03-Taschenrechner-class/
  04-weather/
  05-wikipedia/     # Multiple solution variants (solution-1 through solution-4)
  example/          # Setup verification page
  exercise-17-js/   # CSS theming exercise with JavaScript

slides/             # PowerPoint and PDF slide decks (do not publish *.pptx)
speaker/            # Speaker-only notes (do not publish)
```

## Parcel Troubleshooting

Parcel crashes frequently. When it does:

1. Delete `.parcel-cache/` and `dist/` (or run `npm run clean`)
2. Make sure JavaScript files are included via relative path (`./app.js`, not `app.js`)

## Publication Rules

When publishing or distributing this repo, exclude:

- `speaker/` directory
- `*.pptx` files
- `.npmrc` and `package-lock.json` (environment-specific)

# Workflow für ein neues Feature

- lege in ./tasks/ immer eine Task Datei als .md an
- Brainstorm mit mir die Anforderungen
- wenn alles klar ist starte nach Freigabe einen Opus Agent um einen Implementierungsplan zu erstellen. Speicher den Plan im Task Ordner als extra Datei
- Nach Freigabe des Plans starte einen Sonnet Implementierungs-Agent
- Am Ende starte einen neuen Opus Agent zwecks Review.
