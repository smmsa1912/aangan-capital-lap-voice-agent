# Aangan Capital LAP voice qualification

Stage 1 contains the first reviewable bilingual system prompt and offline acceptance scenarios for the hiring exercise.

| File | Purpose |
| --- | --- |
| [System prompt](prompts/system.md) | Canonical eligibility rules, call behavior, and closings |
| [Engineering approach](docs/approach.md) | Architecture, verification method, and Stage 2 setup instructions |
| [Traceability](docs/traceability.md) | Assignment requirements mapped to prompt sections and scenarios |
| [Decision log](docs/decisions.md) | Owner-approved assumptions, derived cases, and review boundaries |
| [Scenario matrix](tests/scenarios.json) | Synthetic conversations with expected behavior per turn |

## Review a scenario

1. Choose a scenario and combine the fixture defaults with its runtime overrides.
2. Reconstruct its opening conversation from the named starting point and its predecessors. Use the scenario language. Present each caller line or event in order.
3. Compare the response and next action with every per-turn expectation and the expected disposition. During text review, treat playback and hang-up as expected actions that still need voice verification.
4. For a future measured run, record the scenario ID, prompt revision, platform configuration, observed behavior, and evidence. The matrix contains expected behavior only.

## Delivery status

Stage 1 is the local review package. The next approval is for the Stage 2 browser-call setup and first synthetic test call. See [Stage 2 verification](docs/approach.md#stage-2-verification) for the steps and exit criteria.
