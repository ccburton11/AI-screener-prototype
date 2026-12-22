# AI-screener-prototype

**This is a prototype, not a working tool.** It is a demonstration of a role-based screener: short workplace scenarios whose answer choices are converted into levels on four scales, reported as scores from 1 to 100.

It is not a validated assessment. Do not use it to judge anyone.

## What it does

- Staff choose a role (classroom teacher or school leader) and work through short, workplace-style scenarios. Each answer is a choice, not free text.
- Each choice is tagged to one of four scales and one of four levels (Starting, Developing, Established, Leading).
- Responses from everyone who completes the screener are **combined into one school-level score** from 1 to 100, with a score for each scale.
- **Individual scores are never calculated or shown.** Role breakdowns are not shown either, because small groups could identify people.
- A school score is shown only when at least 5 responses exist (a placeholder threshold).
- A "Load demo group" button adds 5 synthetic responses (3 teachers, 2 leaders) so the school view can be seen. They do not represent real people.
- Runs entirely in the browser as one static HTML file, with no server, no backend, no external requests, and no analytics.

## What it does not do

- It does not collect, store, or transmit any choice or personal detail. Responses live only in the open browser tab and are discarded on reload.
- It does not include student scenarios, free-text responses, or transcript analysis.
- It does not validate scenarios, scoring keys, scale conversions, or the minimum group size.
- It does not roll results up to a district or state. A school-to-district roll-up is a later design step.

## Scoring (placeholder)

1. Each choice carries a scale and a level from 1 to 4.
2. For each scale, the levels from all responses are pooled and averaged.
3. Each scale score is `1 + 99 × (average − 1) / 3`, rounded.
4. The school score is the average of the scales that have responses.

Weights, keys, minimum group size, and conversions are design decisions for later work.

## Running it

Open `index.html` in a browser. No build step or installation is required.

## Limitations

- Scores describe responses to hypothetical scenarios. They do not describe actual practice.
- Scoring keys are not shown to participants in this prototype. A live tool would need to decide what, if anything, to disclose about scoring.
- Even with individual scores hidden, responses come from individuals. Consent, fairness, and governance questions must be resolved before a live tool is used.
