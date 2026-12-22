# AI-screener-prototype


**This is a prototype, not a working tool.** It demonstrates how one school unit could be scored on a 1–100 scale from four lenses. It is not connected to any real data source.

## What it does

- Lets you enter illustrative values for one school across four lenses: conditions, empowerment and sentiment, capability, and implementation evidence.
- Calculates a demonstration score from 1 to 100 with placeholder equal weights.
- Runs entirely in the browser as a single static HTML file, with no server, no backend, no external requests, and no analytics.

## What it does not do

- It does not collect, store, or transmit any data you enter. Values exist only in the open browser tab and are discarded on reload.
- It does not use real school, student, or staff data.
- It does not validate the measures, items, or scale conversions. These are drafts drawn from the Index measures and rubrics.
- It does not implement the screening agent, usage logging, or transcript scoring.

## Scoring (placeholder)

1. Each lens is scaled to 0–1:
   - Rubric levels 1–4: `(level − 1) / 3`
   - Likert items 1–5: `(value − 1) / 4`
   - Percentages: `value / 100`
2. Capability is the mean of three parts: student agency, applied literacy, and staff technical literacy.
3. The composite is the weighted sum of lenses, with equal weights of 0.25 each.
4. The 1–100 score is `1 + 99 × composite`, rounded.

Weights and conversions are a solutions-design decision and are expected to change.

## Running it

Open `index.html` in a browser. No build step or installation is required.

## Status and limitations

- Concept demonstration only. Not for decisions about schools, educators, or students.
- Usage-based inputs measure implementation, not impact, and can be gamed.
- Scores are not comparable to any real school, district, or state measure.

