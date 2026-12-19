# Art Kliatchko

I ran operations for 16 years at the Director and VP level. Now I build software with AI agents, and I run those builds the way I ran operations: a written plan, a gate for every stage, an independent review and a record of every decision.

San Francisco Bay Area · [art@kliatch.co](mailto:art@kliatch.co) · [LinkedIn](https://www.linkedin.com/in/art-kliatchko/)

## What I'm building

### RadFeedback

AI-assisted feedback for radiology residents, built with an academic radiologist who owns the clinical side. It compares each resident's preliminary report with the attending's final version and shows which edits would change patient management.

- A diff in the browser, a model that grades each edit and is allowed to abstain, and every number on screen computed in code, never taken from a model response.
- Built for a hospital setting: one HTML file, no backend, and data that stays in the browser.
- One live run over a de-identified export: 1,117 report pairs in 3 minutes 52 seconds for about $0.27, with none lost.
- 18 release slices, each reviewed at the commit level. Selected for presentation at a medical education symposium.

Status: version 3.8, demo on synthetic data. Not for clinical use.

### Go2Town

Plans a full night out in San Francisco in about 90 seconds: dinner, then drinks or an event, each stop walkable from the last, with a reason for every stop. I am the product owner. My co-founder owns the backend engine and the ranking algorithm.

- A Claude agent picks and explains the stops under a strict contract: its answer must match a schema, gets one retry, then falls back to a deterministic engine, so there is always a plan.
- Anything that has to be trusted (timing, scores, quota) is computed on the server.
- React, TypeScript, FastAPI and Firestore.
- Built by a team of four AI agent roles (orchestrator, builder, auditor, decider) with tests-first enforced by commit order and 146 recorded decisions.

Status: MVP built through slice 5 of 6. Not yet released.

### Dilemma

A party game for opinions. Two choices go head to head, everyone votes, the winner stays on, and the last one standing takes the crown. Solo against the crowd, or with a group voting in real time from their phones.

- React, TypeScript and Firebase, with an Ionic and Capacitor shell for iOS.
- 212 test files, security rules tested on emulators, and simulated playtests where a panel of personas plays the build in a browser and reports back.

Status: in playtesting. Not yet released.

## How I run a build

- **The plan comes first.** One file holds the facts, one the sequence and gates, one the decisions and one the log. Each fact lives in exactly one place.
- **Separate roles.** One agent builds. A different one reviews with fresh context and cannot edit the code.
- **Gates with numbers.** A stage is done when every gate line passes with a measured result, not when it looks done.
- **Guard rails in code.** Hooks stop agents from deploying, pushing, reading secrets or adding a dependency without a recorded decision.
- **People decide what matters.** Money, security, live systems and anything that cannot be undone wait for me.

## Before this

I led a service organization of up to 75 people in regulated financial services, owned finance, IT, HR and the P&L for a 92-person agency, and directed operations at a company as it grew from under $1M to $16M in revenue. That is where the habits above come from.

## Code

These repos are private while the products are in development. I am glad to give read access for a review, or to walk through any of them live.
