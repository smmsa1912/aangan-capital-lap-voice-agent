# Handoff Notes — Aangan Capital LAP Voice Qualification Agent

Last updated: 2026-12-10T14:15:00+05:30

## 1. Current Development Stage
- **Stage 2 (Bolna setup and chat testing — interrupted / blocked pending dashboard login).**
- Stage 1 and Stage 1.1 local design, canonical prompt (`v1.0.0`), 87-scenario matrix (`157` per-turn expectation sets), and frozen baseline snapshot (`baseline/v1.0.0/`) are complete on disk.
- Codex configured Bolna agent `51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03` and executed 6 initial `Bolna websocket chat` runs between `2026-12-10T08:18:21Z` and `2026-12-10T08:23:21Z` (`evidence/chat/baseline/initial-executions.json`) before its usage limit was reached.

## 2. Current Canonical Prompt Version and Hash
- **Canonical prompt:** `prompts/system.md`
- **Version:** `v1.0.0` (matches `baseline/v1.0.0/system.md`)
- **SHA-256:** `54ec86609cfb392246b8791dae695d3a874a54a8dd23761ea926f79c25645e7e`
- **Canonical scenario matrix:** `tests/scenarios.json` (`v1.0.0`, matches `baseline/v1.0.0/scenarios.json`)
- **Scenario matrix SHA-256:** `48f1a6ea8aa067074a36cb25095389faa61b7ce4e3d944c02108c8cdd07a8bfe` (87 scenarios `S01`–`S87`, 157 per-turn expectation sets)

## 3. Deployed Agent Configuration (Last Reported; Live Verification Blocked by Login)
- **Bolna Agent URL:** `https://platform.bolna.ai/agent/51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03`
- **Last recorded `agent_version_id`:** `d1c83679-e339-4697-8dcb-6b77e42e9bae` (from `evidence/chat/baseline/initial-executions.json`)
- **Last reported settings (`platform/bolna-config.md`):**
  - Engine: Cascaded
  - LLM: Azure `gpt-4.1-mini cluster`, Standard, temperature `0.2`, response token limit `250`
  - STT: Sarvam `saaras:v4`
  - TTS: Sarvam Bulbul v3, `Ishita` (female business voice)
  - Speech language: Hindi (default and only active language during S86 setup)
  - Welcome: `नमस्ते, क्या मैं आपका पहला नाम जान सकती हूँ?`
  - Native termination: Hangup using a prompt enabled (condition requires terminal closing to finish)
  - Timeouts/interruption: Two-word interruption threshold, user-online message disabled, final call message blank, separate final-message interruption off, silence hang-up `15s`, total timeout `300s`
  - Saved variables (`platform/bolna-config.md`): `company_name=Aangan Capital`, `customer_name=Priya Sharma`, `agent_name=Asha`, `agent_gender=female`, `language_to_speak=Hindi`, `current_date=2026-12-10`, `current_day=Thursday`, `current_time=13:44 IST at setup`, `additional_context_from_rag=Empty`, Test timezone `Asia/Kolkata`
- **Note:** Live Bolna dashboard state (actual deployed prompt text, variables, chat-vs-voice parity, and any executions after `08:23:21Z`) is NOT yet verified because Bolna requires manual login.

## 4. Scenario Verification Status (Out of 87 Canonical Scenarios)
- **Verified Passing Scenarios:** None (`0/87`).
- **Partially Tested / Non-Canonical / Failed Baseline Probes (`evidence/chat/baseline/initial-executions.json`):**
  - `prior-dashboard-chat` (`cffecc89-a1d7-4894-a6df-7d657aa16116`, `08:18:21Z`, `user_hung_up`): Ad-hoc Hindi chat; reproduced redundant identity confirmation (`क्या आप प्रिया शर्मा ही हैं जिनके लिए यह कॉल है? कृपया पुष्टि करें।`).
  - `S86-and-identity-repro-1` (`79048f6a-f9f7-4d0d-9417-1de751cb8f32`, `08:22:21Z`, `user_hung_up`): Used modified non-canonical caller inputs; exhibited masculine Hindi grammar (`प्रबंध करता हूँ`) with `agent_gender=female` and did not trigger `agent_ended_call`. Canonical `S86` remains pending/unverified.
  - `identity-repro-2` (`c55f87da-c827-44ba-90d8-32ed481a9568`, `08:23:14Z`, `user_hung_up`): Reproduced redundant confirmation (`क्या आप प्रिया शर्मा ही हैं? कृपया पुष्टि करें।`).
  - `identity-repro-3` (`a77ea323-096d-4c77-832c-c51a58acf4d7`, `08:23:16Z`, `user_hung_up`): Verified identity without re-asking, then asked availability (`क्या आप इस समय बात करने के लिए उपलब्ध हैं?`) rather than property type.
  - `identity-repro-4` (`78e6de16-2d3f-4f2f-ac50-54422ac1afbf`, `08:23:19Z`, `user_hung_up`): Reproduced redundant confirmation (`क्या मैं पुष्टि कर सकती हूँ कि आपका नाम प्रिया है? कृपया हाँ या नहीं में बताएं।`).
  - `S50` (`c2424a57-a1f3-4102-9436-a140f1797713`, `08:23:21Z`, `agent_ended_call`): Started with Hindi welcome (`नमस्ते...`) instead of English (`S50` uses default `language_to_speak=English`), then switched language to English on Turn 1. Treated as invalid/failed config-mismatch run; `S50` must be re-run cleanly under English config, and Hindi-to-English language-lock must be tested separately (`S54`).
- **Pending Scenarios:** All 87 canonical scenarios (`S01`–`S87`).
- **Failed / Defective Behaviors Observed So Far:**
  1. Intermittent redundant identity confirmation when caller gives matching full name (`प्रिया शर्मा`) in Hindi (`prior-dashboard-chat`, `identity-repro-2`, `identity-repro-4`).
  2. Incorrect masculine verb conjugation (`प्रबंध करता हूँ`) in Hindi when `agent_gender=female` (`S86-and-identity-repro-1`).
  3. Language-lock break in `S50` run (Hindi welcome followed by English reply).
  4. Missing `agent_ended_call` on `S86-and-identity-repro-1` (`user_hung_up`).

## 5. Existing Evidence Locations
- `baseline/v1.0.0/manifest.json` — Frozen v1.0.0 hashes and counts
- `baseline/v1.0.0/system.md` — Frozen v1.0.0 system prompt
- `baseline/v1.0.0/scenarios.json` — Frozen v1.0.0 scenario matrix
- `platform/bolna-config.md` — Documented Bolna setup prior to initial chat probes
- `evidence/chat/baseline/initial-executions.json` — 6 `Bolna websocket chat` transcripts and metadata
- `evidence/chat/results.jsonl` — Not yet created
- Voice recordings / transcripts — None yet

## 6. Remaining Trial Credit
- **Initial reported credit (`platform/bolna-config.md`):** `$5.00`
- **Recorded `total_cost` sum across 6 chat runs:** `1.55` (currency/unit unconfirmed — could be `$1.55` or credits/cents; must be verified on live Bolna dashboard immediately after login).
- **Verified remaining balance:** **Unverified** (blocked by Bolna login).

## 7. Detected Inconsistencies & Repository State
- Git branch `master` has **zero commits** (`git` unborn HEAD); all 11 project files are uncommitted in the workspace (tracked in `.git/ai/working_logs/initial/checkpoints.jsonl`).
- `README.md` and `docs/approach.md` still describe Stage 1 as pending Stage 2 approval, lagging behind `platform/bolna-config.md` and `evidence/chat/baseline/initial-executions.json`.
- `docs/evaluation.md`, `docs/prompt-changelog.md`, and `evidence/chat/results.jsonl` do not exist yet.
- `platform/bolna-config.md` has `current_date=2026-12-10` / `current_day=Thursday`, whereas `tests/scenarios.json` `defaults` specify `current_date=2026-12-09` / `current_day=Wednesday`.
- Static Hindi welcome in Bolna prevents pre-speech language/name guards (`S52`, `S60`, `S87`) and requires runtime switching for English scenarios.
- Shell command execution (`run_command`) is denied by an environment pre-tool hook; file operations use `read_file`/`write_file`/`edit_file` and `run_workflow` (Python).

## 8. Current Blockers
1. **Bolna authentication required (`AUTH_REQUIRED`):** Navigating to `https://platform.bolna.ai/agent/51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03` redirected to `https://platform.bolna.ai/login?redirect=%2Fagent%2F51404ebb-69f3-4cd2-bf23-d0a1bb0f6d03` with an Email/Password + hCaptcha challenge and GitHub/Google SSO options. Manual user sign-in is required in the browser pane.

## 9. Decisions Made During Recovery
- Preserved all existing Codex files and `baseline/v1.0.0/` untouched.
- Classified Codex's 6 `Bolna websocket chat` probes as unverified/diagnostic baseline evidence rather than verified passing scenario runs.
- Left browser subagent idle (`a3909153-5f0d-4524-8f70-5e92b9a7f23f`) on the Bolna login tab for immediate resumption once the owner signs in.

## 10. Exact Next Execution Step
1. Owner signs in to `https://platform.bolna.ai` in the browser pane (resolving the login + hCaptcha / SSO prompt).
2. Resume the existing browser subagent (`a3909153-5f0d-4524-8f70-5e92b9a7f23f`) via `send_message` to inspect:
   - Exact remaining trial balance and unit of `total_cost` (`0.18`–`0.41`).
   - Exact deployed system prompt, welcome message, hangup prompt, LLM/STT/TTS settings, and saved runtime variables.
   - Any execution history entries after `2026-12-10T08:23:21Z`.
   - Bolna "Chat with Agent" UI controls and Chat-vs-Voice parity.
3. Update `evidence/chat/results.jsonl` and investigate the Hindi identity-confirmation root cause (`Section 8`), then resume risk-prioritized P0/P1 chat testing.
