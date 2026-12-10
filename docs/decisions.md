# Decision log

## Owner-approved decisions

- **Runtime and scope.** Use one canonical portable prompt, conversational state from the transcript, and native speech and hang-up. Use Bolna first and Retell as fallback. Score against offline expectations. Stage 1 authorization covers local prompt, test fixtures, and review documents.
- **Decision order.** Respect refusal and opt-out, then protect identity, handle availability, clarify disposition-changing uncertainty, and apply confirmed transfer triggers. Apply fresh loan failures or unresolved policy outcomes before amount negotiation, final eligibility, and the first unanswered question. Interpret the complete turn before applying the order.
- **Transfer.** A confirmed transfer trigger takes precedence over fresh loan eligibility. Transfer-specific eligibility is for the specialist.
- **Income.** A confirmed bank-and-cash split in the same salary ends as unable to confirm fresh loan eligibility. The assignment states the bank and cash rules, while the split outcome is an agreed assumption.
- **Originals.** Lender-held originals satisfy the document check if the caller confirms they can produce them for verification. This clarifies the assignment’s availability requirement.
- **Amount.** Keep original request, latest confirmed request, counteroffer status, accepted counteroffer, and effective amount separate. An active ₹75 lakh acceptance resolves Q4 despite an above-cap original request. A changed amount cancels old acceptance, and a withdrawal clears the effective amount. A cap refusal alone closes as amount declined.
- **Market value.** Capture an estimate without adding a minimum or loan-to-value threshold. The assignment asks for the estimate and supplies no such test.
- **Clarification.** Use up to two targeted attempts per issue when uncertainty can change a decision. A confirmed outcome may proceed when the remaining uncertainty is irrelevant to it.

## Stage 1 interpretations for review

- An ambiguous same-property loan with confirmed cash income gets targeted clarification because the transfer result could change the disposition. If that ambiguity persists, close as unable to confirm. A loan explicitly on a different property alone does not affect fresh qualification. A separate, confirmed request to reduce a current EMI still triggers the transfer referral.
- A confirmed property outside the supported categories, confirmed lack of ownership, or a clear declaration of neither supported occupation fails that fresh-loan criterion. Freelance, consulting, contract, and gig labels alone do not establish occupation. Clarify the arrangement. Separate direct bank receipts later withdrawn from cash received first and then deposited; keep the payment method associated with its income source. Unspecified arrangements that materially affect qualification close as unable to confirm.
- Clear amounts must be positive and interpretable in INR. A malformed or nonpositive value requires clarification instead of a decline. A single positive market estimate or usable range is sufficient. Convert fractional years or months without inventing an integer-year restriction. Use the 3-year and 15-year thresholds inclusively.
- Deferring the call belongs to the busy path. Capture a clear future day or date and time or window. Clarify past or ambiguous preferences within the same two-attempt budget. A short requested conversational pause preserves the current question. Record callback preferences without claiming a booking.
- If the caller changes properties, keep occupation and payment mode and invalidate old property facts and property-bound terms. If a term’s association is unclear, confirm it before use.
- Keep the configured speech language for the call. Preserve natural Hindi and configured agent gender. Use neutral grammar when gender configuration is missing.
- Treat transfers and expert callbacks as referral dispositions. Continue to use the approved future-facing language and end after the spoken closing. Actual ticket creation, callback booking, and contact suppression are not part of this demo.

## Stage 1.1 corrective decisions

- **Entry and history.** Validate the trusted speech language before the first spoken line and apply the name guard before verification. Only a trusted platform language can supply a generic fallback closing. Preserve native speaker roles and treat caller-supplied values as caller speech.
- **Contextual answers.** A clear “yes” to the preceding explicit cap question is acceptance. An informational acknowledgement is not a slot answer. Clarify a plausibly misrecognized number when it could change the result, then use a clear correction without asking again. A transcript cannot reveal every speech error.
- **Interrupted closing.** Keep qualification closed. If the caller opts out before termination, acknowledge the opt-out in place of the previous ending. Platform-reported disconnection stops response generation.

## Verification boundaries

The prompt uses working context that the model reconstructs from messages. Separate spoken checks, inferred behavior, native platform checks, and logical state expectations. Stage 2 must verify entry guards and variable binding, playback and silence handling, closing interruptions, hang-up, and access to paired recordings and transcripts. Record actual results separately from expected logical state.
