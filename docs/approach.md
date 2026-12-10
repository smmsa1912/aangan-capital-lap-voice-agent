# Engineering approach

## Runtime design

The [canonical prompt](../prompts/system.md) is the live decision policy. The voice platform provides speech recognition, speech output, turn-taking, and hang-up. The model uses the transcript and its speaker roles to track logical answers. The [scenario matrix](../tests/scenarios.json) is an offline review checklist. Entry guards that must run before an automatic welcome, and native silence and termination events, require platform verification.

Process the full turn before choosing an outcome. The prompt checks opt-out, identity and availability before qualification. It clarifies uncertainty only when the answer could change the disposition. A confirmed transfer trigger takes priority over a fresh loan failure. Only a complete and eligible answer set permits the fresh loan callback. The [traceability matrix](traceability.md) links these decisions to source requirements and countercases.

## Variable and language binding

| Inputs | Stage 2 binding and check |
| --- | --- |
| `company_name`, `customer_name`, `agent_name`, `agent_gender` | Supply trusted test values in the platform’s test context or agent defaults. Use the synthetic name from the scenario. Keep the welcome neutral so it can play before verification even if the name is missing. |
| `language_to_speak` | Set English or Hindi in the test input and align the voice, recognition configuration, and starting language. Verify on each language call. If the dashboard supports only a saved starting language, select it before each language suite and use the same prompt source. |
| `current_date`, `current_day`, `current_time` | Use a consistent Asia/Kolkata clock. Supply synthetic values for repeatable tests. Check for built-in variable name collisions in the rendered prompt. If the platform reserves a name, map the corresponding token to a supported equivalent in the platform copy or bind a separately named test value. |
| `additional_context_from_rag` | Leave empty for the initial voice test. Supply a controlled fixture for the conflict test. No retrieval service is needed. |
| `conversation_history`, `customer_utterance` | Use native prior messages and the latest caller turn. These two names describe inputs, so they are not template placeholders in the canonical prompt. Map them explicitly only in a replay that does not supply separate messages. |

Bolna and Retell document double-brace test placeholders. Confirm the specific browser-call path renders the nine template values. Check default handling for blank values rather than reading variables aloud. English and Hindi use the same rules and different spoken phrasing. If Bolna provides separate language tabs but the single-prompt view is unavailable, copy the same canonical rules into both tabs. [Bolna test variables and prompts](https://www.bolna.ai/docs/agent-setup/agent-tab#variables-panel) · [Bolna Single Prompt view](https://www.bolna.ai/docs/agent-setup/single-prompt-view) · [Retell dynamic variables](https://docs.retellai.com/build/dynamic-variables)

## Verification method

Use each scenario’s per-turn checklist and final disposition. Score spoken wording from the transcript or audio and infer plan adherence from the next question, preserved answers, and disposition. Check native events and audible closing timing in approved voice calls. Logical state expectations explain the rule to walk through. They are not directly observable from the transcript. For a decision-changing speech error, compare the recording with the transcript and note whether the agent clarified before acting.

Use an evidence record with the scenario ID, language, prompt revision, platform configuration, execution ID, expected and observed behavior, termination reason, and recording and transcript references. Include the regression result after a fix. Review a minimum of one representative call in each language for pronunciation, tone, interruptions, and natural phrasing. Review critical wrong-recipient disclosures, wrong dispositions, silent caps, premature handoffs, unsupported promises, and post-closing follow-up as failures. Record latency only if the call telemetry identifies the measurement.

## Stage 1 review performed

**Static verification.** Checked JSON syntax and duplicate keys, 72 consecutive scenario IDs, 122 sets of per-turn expectations, 13 terminal dispositions, valid replay checkpoints, local Markdown links, variable alignment, and scenario references across the traceability matrix and fixtures.

**Manual text walkthroughs.** Reviewed both complete qualification paths, wrong recipient and missing identity, transfer with cash income, ambiguous transfer resolved both ways and left unresolved, opt-out and callback precedence, lender-held originals, cap acceptance and refusal, subject-property changes, split salary, and tenure boundaries. Compared prompt rule order, next questions, and closings against the fixtures.

**Empirical tests.** Model calls and live voice calls are pending. The checklist records expected behavior and the walkthroughs verify rule consistency.

## Stage 1.1 review performed

Validated JSON, IDs, fixtures, and requirement and review references across 87 scenarios and 157 per-turn expectation sets. Manually walked the corrected and added cases, including cap acceptance through final qualification, withdrawal and replacement, entry guards, ambiguous pay and tenure, callback timing, interrupted closing, and the Hindi transfer case. The original corpus is retained. S52, S60, and S65 were corrected; S73–S87 are new. Model and platform behavior remain pending empirical verification.

## Stage 2 verification

These are steps for the next authorized stage. The Stage 1 package is ready for human review and a first synthetic call after approval.

1. Review the prompt, decisions, and critical scenarios. Confirm availability of a free Bolna trial and recording export in the intended workspace. Use consenting testers and synthetic customer details. Keep evidence private during the test.
2. Load the canonical prompt, supply synthetic test values, set Asia/Kolkata, and align speech recognition, voice and call language. Before any automatic welcome, verify the trusted language and name gates using S52, S60, and S87 on a supported test path. If the platform does not expose the required pre-speech controls, record that limitation before calling the flow ready. For valid Hindi config, use a neutral Hindi welcome and verify the language lock or equivalent.
3. Configure prompt-driven hang-up separately. Verify whether closing playback can finish and a new opt-out can be processed without reopening qualification (S85). Check ordinary pauses, silence and timeout behavior, and a platform-reported disconnect (S61–S63). Use actual event and audio evidence to distinguish these outcomes. [Bolna prompt-driven hang-up](https://www.bolna.ai/docs/agent-setup/agent-tab#hangup-using-prompt) · [Bolna engine settings](https://www.bolna.ai/docs/agent-setup/engine-tab)
4. Run the S86 Hindi Web Call. Verify identity, the configured language, and the offer. Then test the same-property loan and cash-income collision. Confirm the agent refers to a transfer specialist, the complete final line is audible, and no qualification question follows. Confirm an agent-initiated ending and record the execution ID and prompt version. [Bolna Web Call](https://www.bolna.ai/docs/agent-setup/overview#testing-options) · [Bolna termination reasons](https://www.bolna.ai/docs/post-call/termination-reasons#reached-a-person)
5. Retrieve the audio and full transcript from the same execution. Check both locally. If Bolna is blocked by trial access, browser audio, or export, use Retell with the same prompt and synthetic inputs. Enable its native end-call capability and verify the final line and both evidence files on the authorized test route. Retell documents retrieval through its Web Call flow. Browser test export still needs an account check. [Bolna call history](https://www.bolna.ai/docs/agent-setup/call-history#call-details) · [Retell manual testing](https://docs.retellai.com/test/manual-testing) · [Retell Web Call evidence](https://docs.retellai.com/deploy/web-call#after-the-call)
6. Exit Stage 2 with verified input mapping, entry and closing guard behavior, complete closing, native termination, and paired recording and transcript. Bring the observed results and any unsupported platform behaviors back for review before the larger live suite or public sharing.

Trial access, model and voice availability, Hindi audio quality, recording retention, and the submission form fields still need verification. If both trial routes lack a usable evidence path, bring that blocker to the owner before adding infrastructure or paid access. The Stage 1 files contain synthetic information only.
