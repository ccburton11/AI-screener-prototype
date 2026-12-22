# AI-screener-prototype

**This is a prototype, not a working tool.** It is a demonstration of a role-based screener: short workplace scenarios whose answer choices are converted into levels on four scales, reported as scores from 1 to 100.

It is not a validated assessment. Do not use it to judge anyone.

## What it does

- Lets you choose a role (classroom teacher or school leader).
- Presents short, workplace-style scenarios. Each answer is a choice, not free text.
- Tags each option to one of four scales and one of four levels (Starting, Developing, Established, Leading).
- Reports a score from 1 to 100 for each scale, plus an overall score, and shows how each choice was scored.
- Runs entirely in the browser as one static HTML file, with no server, no backend, no external requests, and no analytics.

## What it does not do

- It does not collect, store, or transmit any choice or personal detail. Answers live only in the open browser tab and are discarded on reload.
- It does not include student scenarios, free-text responses, or transcript analysis.
- It does not validate scenarios, scoring keys, or scale conversions. All of them are placeholders written for this demo.
- It does not roll results up to a school, district, or state. A school-level roll-up is a later design step.

## Scoring (placeholder)

1. Each choice carries a scale and a level from 1 to 4.
2. For each scale, the levels you chose are averaged.
3. Each scale score is `1 + 99 × (average − 1) / 3`, rounded.
4. The overall score is the average of the scales assessed in your role.

Scales not covered by a role's scenarios are shown as "not assessed in this role." Weights, keys, and conversions are design decisions for later work.

## Running it

Open `index.html` in a browser. No build step or installation is required.

## Limitations

- Scores describe responses to hypothetical scenarios. They do not describe actual practice.
- Scoring keys are shown in the results for transparency in this prototype. A live tool would need to decide whether to show them.
- Assessing individuals raises consent, fairness, and employment questions that a live tool would need to address before use.
