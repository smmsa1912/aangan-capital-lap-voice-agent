# Aangan Capital LAP voice agent

SalesAgents AI engineering assignment by Andrew Neil. The saved Bolna prompt is v1.0.4, using Azure GPT-5.4 mini in a cascaded English/Hindi agent. The prompt verifies the recipient, qualifies one property, handles cap and transfer decisions, and gates the senior-expert callback.

- [Deployed system prompt](prompts/system.md)
- [Prompt snapshots](baseline/)
- [Canonical test fixtures](tests/scenarios.json)
- [Adversarial test fixtures](tests/adversarial-stage2.5.json)
- [Design decisions](docs/decisions.md) and [assignment traceability](docs/traceability.md)

The broad v1.0.2 cohort with GPT-5.4 mini measured 19 passes, 3 failures and 2 partials across 24 cases. The deployed v1.0.4 targeted retests measured 4 passes, 1 failure and 1 partial across six English cases, plus two partial adversarial reruns. The report and original text chat exports accompany the Google Drive submission. Voice-path validation remains open.

The byte-for-byte SHA-256 of the deployed prompt in this checkout is
a81c8c13bea82093bb76a4c152e17e48cfba43140db734761f07f7c6054f7eb4.
