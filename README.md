# AI Tech Radar

A weekly, evidence-graded intelligence board for AI product managers. It tracks changes in model capability boundaries, pricing, API limits, agent workflows and real-world evaluations, and keeps a personal annotation layer on top.

Live site: https://shikezhang-lab.github.io/ai-tech-radar/

## What it is

- **Five source lanes**: L1 official first-party / L2 practitioner communities / L3 benchmarks & evaluation / L4 papers / L5 newsletters & media.
- **Evidence tiers**: T1 (primary) / T2 (secondary) / unverified. Every item carries a primary-source link.
- **Three workflow layers**: 30-minute weekly radar, five-step deep dive, capability-bounds checklist.
- **Four views**: `#/radar`, `#/dig`, `#/bounds`, `#/notes`.
- **Pitfall fields**: `limits` and `pit` are first-class card fields, not slogans — release notes state the limits that marketing posts omit.

## Tech

- Vanilla HTML/CSS/JS, zero dependencies, no build step.
- Pure hash routing; all asset and data paths are relative.
- Bilingual EN / 中文 via an `I18N` dictionary and `translateText()` TreeWalker. **Every load defaults to English**; language is never persisted.
- `assets/portfolio.css` is a verbatim copy of the inline stylesheet from https://shikezhang-lab.github.io/portfolio/ . `assets/radar.css` only adds structure and reuses the same design tokens. Strict visual parity is intentional.
- `.nojekyll` disables Jekyll processing.

## Deploy

Hosted on GitHub Pages from the `main` branch root. Any push to `main` rebuilds the site.

Local preview:

python3 -m http.server 8000

Then open http://localhost:8000/ . Opening `index.html` via `file://` will not work, because the board fetches `data/*.json` over HTTP.

## Weekly update (no push notifications)

There is deliberately no scheduler, no email, no IM and no document push. Add one week by hand:

1. Create `data/YYYY-Wxx.json` following the existing schema (`week`, `sample`, `label`, `summary`, `items[]`). Each item has `id`, `lane`, `tier`, `source`, `date`, `url`, `tags`, and bilingual `title`, `summary`, `pm`, `limits`, `pit`.
2. Prepend the new week id to `weeks` in `data/manifest.json`.
3. Commit and push to `main`.

`manifest.json` declares `cadence: weekly`, `push: false`, `defaultLang: en`. Keep those values unchanged.

## Data vs annotations

Weekly data lives in this repository and is public. Highlights, notes, starred items and deep-dive queue entries are stored **only in the visitor's browser** under the localStorage key `ai-tech-radar-board-v1`. They are not committed, not synced and not shared across devices. Because localStorage is scoped to an origin, annotations made on another hostname are not visible here.

## Current status

`sample: true` — all shipped weekly data is illustrative sample content, not real intelligence. No live source ingestion is wired up yet. The source whitelist (`sources.md`) is still to be finalised.
