# Bolna S86 configuration

The Agent Studio editor saved **Aangan Capital — LAP Qualification** under agent ID `51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03`. The workspace balance displayed **$5.00** before the call, with an estimated India-routing editor rate of **$0.06/min**. The selected test route is the browser Web Call. [Saved agent](https://platform.bolna.ai/agent/51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03)

| Setting | Observed selection |
| --- | --- |
| Engine | Cascaded |
| LLM | Azure `gpt-4.1-mini cluster`, Standard, temperature 0.2, response token limit 250 |
| STT | Sarvam `saaras:v4` |
| TTS | Sarvam Bulbul v3, Ishita, female business voice |
| Speech language | Hindi as the default and only active language for S86 |
| Welcome | नमस्ते, क्या मैं आपका पहला नाम जान सकती हूँ? |
| Native termination | Hangup using a prompt enabled. The saved condition requires the terminal closing to finish |
| Interruption and timeouts | Two-word interruption threshold, user-online message disabled, final call message blank, separate final-message interruption off, silence hang-up 15 seconds, total timeout 300 seconds |

## Prompt and test inputs

The exact prompt pasted into Agent Studio hashed to v1.0.0 SHA-256 `54ec86609cfb392246b8791dae695d3a874a54a8dd23761ea926f79c25645e7e`. Readback from the saved rich-text Canvas matched the prompt after normalizing whitespace, heading markup, and placeholder braces. The local canonical prompt remains unchanged. [Frozen baseline manifest](../baseline/v1.0.0/manifest.json)

The saved agent's Variables panel displayed all nine bindings. I reimported these test-only values after saving the agent.

| Variable | Value |
| --- | --- |
| company_name | Aangan Capital |
| customer_name | Priya Sharma |
| agent_name | Asha |
| agent_gender | female |
| language_to_speak | Hindi |
| current_date | 2026-12-10 |
| current_day | Thursday |
| current_time | 13:44 IST at setup |
| additional_context_from_rag | Empty |
| Test timezone | Asia/Kolkata |

The editor uses a static welcome. For this session the pre-call check confirmed the selected Hindi speech settings and nonempty synthetic customer name. The neutral Hindi welcome contains no name, offer, or placeholder. Conditional suppression of the platform welcome for missing or invalid configuration is unverified. Keep these two inputs checked before using the test route. The call itself still needs to establish model-side variable binding, identity before disclosure, closing audio, native termination, and retrieval of matching audio and transcript. [Bolna test variables](https://www.bolna.ai/docs/agent-setup/agent-tab#variables-panel) · [Browser test route](https://www.bolna.ai/docs/agent-setup/overview#testing-options)
