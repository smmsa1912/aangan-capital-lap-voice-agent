# Assignment traceability

The source is *Prompt Engineer – Voice Agent Design (Aangan Capital LAP)*, sent with the SalesAgents AI AI Engineer role assignment email. The recruiter email controls the submission route and deadline. Stage 1 owner decisions refine the implementation behavior and are identified separately below. The prompt remains the authoritative runtime policy.

| ID | Assignment requirement | Prompt section | Positive scenarios | Countercases |
| --- | --- | --- | --- | --- |
| R01 | Verify the correct existing customer before revealing the offer (§2A–B). | Before the first spoken response, Verify identity and present the offer | S01, S02, S67, S86 | S47, S50, S51, S52, S87 |
| R02 | Ask a busy caller for a preferred callback time (§2A). | Process step 3, Close once | S47, S48, S84 | S49, S53, S66 |
| R03 | Explain the preliminary pre-approved LAP offer of up to ₹75 lakh after verification (§1, §2B). | Verify identity and present the offer | S01, S02, S65, S86 | S50, S51, S52, S56 |
| R04 | Residential, commercial and industrial qualify. Agricultural does not (§2C Q1). | Seven groups, Q1 | S01, S02, S04 | S03, S05, S06 |
| R05 | Sole and joint ownership qualify (§2C Q2). | Seven groups, Q2 | S01, S02, S08 | S07 |
| R06 | Original documents must be available (§2C Q3). | Seven groups, Q3, Interpret numbers and uncertain speech | S01, S10 | S09, S11, S12, S83 |
| R07 | Amount at or below ₹75 lakh. Explain the limit and offer the maximum when asked for more (§2C Q4, §3). | Process step 7, Loan amount state and negotiation | S13, S16, S17, S18, S69, S73, S75, S76 | S14, S15, S20, S21, S74, S77 |
| R08 | Determine salaried or self-employed occupation (§2C Q5). | Seven groups, Q5 | S01, S02, S25, S65, S79 | S24, S78, S80 |
| R09 | Determine how income is received. Bank meets the requirement and cash fails (§2C Q5). | Seven groups, Q5 | S25, S46, S65, S79 | S22, S23, S78, S80 |
| R10 | Capture an estimated current market value (§2C Q6). | Seven groups, Q6 | S26, S64, S76 | S27 |
| R11 | Tenure 3–15 years (§2C Q7). | Seven groups, Q7, Interpret numbers | S01, S02, S30, S31, S81 | S28, S29, S32, S34, S82 |
| R12 | Ask sequentially, record out-of-order answers, and resume missed questions after a diversion (§2C, §5). | Keep track, Process steps 8–9 | S01, S02, S45, S73, S79 | S25, S43, S44, S57, S77 |
| R13 | Explain and end immediately for confirmed ineligibility (§3). | Process step 6, Close once | S03, S09, S22, S41, S82, S83 | S12, S23, S35, S70 |
| R14 | A loan on the property or a desire to reduce a current EMI leads to transfer specialist referral and call end (§3). | Process step 5, Close once | S35, S36, S39, S86 | S37, S38, S40, S42, S85 |
| R15 | Senior expert callback with exact rates only after all seven groups are met (§3, §5). | Process step 8, Close once | S01, S02, S65, S73, S76, S81 | S15, S27, S44, S57, S62, S74, S77, S78, S80 |
| R16 | Speak the configured English or Hindi and respect agent gender (§4, §7). | Before the first spoken response, Speak naturally | S02, S17, S69, S86 | S54, S59, S60, S87 |
| R17 | Account for all eleven variables, including conversation history and the latest utterance (§4). | Runtime inputs, Before the first spoken response, approach variable binding | S47, S67, S69 | S52, S55, S56, S58, S59, S60, S68, S87 |
| R18 | Handle natural answers and imperfect speech transcripts (§5, §7). | Keep track, Interpret numbers, Speak naturally, Close once | S33, S45, S46, S63, S73, S79, S81 | S15, S34, S38, S51, S62, S77, S78, S82, S83, S85 |
| R19 | Use a voice platform and demonstrate realistic calls including Hindi. Provide recorded evidence, transcripts, and testing notes (§6–7, recruiter email). | Approach and Stage 2 verification | S86 smoke case. S01 and S02 voice versions are also planned. | Evidence, export, and final submission are future checks |

## Engineering decisions in the scenarios

| ID | Rule introduced or clarified for the exercise | Key checks |
| --- | --- | --- |
| D01 | Read the whole turn and use the owner’s nine-step precedence. Clarify only uncertainty that could change the correct disposition. | S35–S41, S46, S65–S66, S70–S72, S85, S86 |
| D02 | Confirmed split bank-and-cash salary closes as unable to confirm. Distinguish cash later deposited and separate income sources. | S22, S23, S25, S78, S80 |
| D03 | Lender-held originals count once the caller confirms they can produce them. Possession by a lender alone proves neither access nor a transfer trigger. | S10–S12, S70 |
| D04 | Separate original, latest, accepted, and effective amounts and counteroffer status. Require affirmative acceptance at the cap and invalidate it on change or withdrawal. | S13–S16, S44, S56, S73–S77 |
| D05 | Capture market value without a minimum-value or LTV gate. | S26, S27, S64, S76 |
| D06 | Up to two targeted clarification attempts per decision-changing issue. | S12, S15, S20, S38, S49, S51, S62, S68, S74, S77, S81–S84 |
| D07 | Keep property facts and any linked terms scoped to the subject property. Preserve unrelated answers during a change. | S37, S42–S44 |
| D08 | Use meaningful INR units and comparable durations. Clarify contextual speech errors before applying a limit. | S17–S21, S30–S34, S64, S69, S81, S82 |
| D09 | Close with the appropriate reason, honor opt-out received during closing, then use native termination after speech. | S03, S14, S35, S39–S40, S47–S50, S53, S60–S62, S66, S70, S84–S87 |
| D10 | Minimize identity data, protect offer confidentiality, and respect call refusal and opt-out. | S40, S47, S50–S52, S58, S66–S68, S85, S87 |
| D11 | Resolve occupations from the arrangement. Confirmed lack of both supported work categories can fail. Unresolved arrangements remain unable to confirm. | S05–S08, S24, S78–S80 |
| D12 | Keep trusted configuration and speaker roles separate from caller speech and retrieved text. Protect sensitive information. | S55, S56, S60, S87 |

A scenario can exercise multiple rules. Countercases test failure, ambiguity, or a higher-priority guard without requiring a negative result for a fact that only needs to be captured. R19 requires later live evidence.

## Stage 1.1 review findings

| Finding | Prompt or evaluation area | Fixtures |
| --- | --- | --- |
| P0-01 Amount state and negotiation | Loan amount state and negotiation | S73–S77 |
| P0-02 Runtime entry guards | Runtime inputs, Before the first spoken response | S52, S60, S61, S87 |
| P0-03 Ambiguous deposits in the success fixture | Seven groups, Q5 | S65, S78 |
| P1-01 Occupation and income | Seven groups, Q5 | S22, S23, S24, S78–S80 |
| P1-02 Speech and contextual replies | Interpret numbers and uncertain speech, Speak naturally, amount assent | S46, S63, S73, S77, S79, S81–S83 |
| P1-03 Callback, pauses and closing | Process step 3, Close once, Stage 2 verification | S47–S49, S61–S63, S84, S85 |
| P1-04 Evidence layers and Hindi smoke call | Scenario assertion types and Stage 2 verification | S73–S87; S86 is the Hindi smoke case |
