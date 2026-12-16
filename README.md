# Faithful — translation-fidelity gate

Faithful is a GenLayer Intelligent Contract that decides whether a translation can be trusted. It is built for documentation, announcements and product copy that must not change meaning — or numbers — when they cross languages.

## Why this needs GenLayer

Whether a translation preserves meaning is a judgement call: negation, obligations, conditions and tone cannot be checked with a hash. Faithful therefore splits the decision into two layers:

1. **Deterministic invariants.** Numbers, dates, times, URLs and email addresses found in the source must survive in the translation. A missing invariant caps the score at 59 (`DISTORTED`), however fluent the translation sounds. `preview_invariants` exposes this layer as a free read-only pre-check.
2. **Validator consensus.** Validators judge meaning preservation with a strict auditor prompt. The equivalence principle requires the same verdict, a score within 20 points, and — for `DISTORTED` — the same main error type. Reason wording may differ.

The stored verdict is always derived from the final score, so verdict and score can never contradict each other.

## Verdict bands

- `FAITHFUL` (85–100): meaning, numbers, names, negation and obligations preserved.
- `MINOR_ERRORS` (60–84): meaning mostly preserved with small omissions, additions or awkward wording.
- `DISTORTED` (0–59): meaning changed, critical detail lost or invented, or a deterministic invariant is missing.

Error types: `NONE`, `OMISSION`, `ADDITION`, `MISTRANSLATION`, `NUMBER_OR_NAME`, `NEGATION`, `TONE`, `INVARIANT`.

## Methods

- `check_translation(source_text, translated_text, source_language, target_language) -> str`
  Returns `VERDICT|SCORE|ERROR_TYPE|reason`. Inputs are validated (10–4000 characters per text, distinct languages, translation must differ from the source) and both texts are treated as data, never as instructions.
- `preview_invariants(source_text, translated_text) -> str` — deterministic pre-check.
- `get_last_result()`, `get_summary()`, `get_verdict_guide()` — read-only state and guidance.

State keeps counters per verdict, invariant-failure count, and the last result with its languages and missing invariants.

## Deployment and test evidence (GenLayer Studio)

- Contract: `0x9356F486e9643dd4453758EF1743cFf354124b05`
- Deploy transaction: `0xd8a13318f94b64ba8ad339323701245e8d6cb459c490f13e199645bf65127d74` (FINALIZED)
- Test `check_translation` transaction: `0xfd05f6e5a278ffe3710f90bc3735e8ceea2d926f7002a1448392604462f354c8` (ACCEPTED, then FINALIZED)
  - Source (English): "The workshop starts on 15 December 2026 at 09:30 and registration closes after 100 participants."
  - Translation (Indonesian): "Lokakarya dimulai pada 15 Desember 2026 pukul 09:30 dan pendaftaran ditutup setelah 100 peserta."
  - Stored result from `get_last_result`: `FAITHFUL|100|NONE|English -> Indonesian|The translation accurately preserves the workshop date, time, and registration condition without any factual changes or omissions.`

## Limitations

- Invariants must be preserved literally: reformatting a date (15/12/2026 → 2026-12-15) or spelling out a number will be flagged as a missing invariant. That strictness is intentional for gated documents, and `preview_invariants` lets callers check before submitting.
- The semantic layer is an LLM judgement under validator consensus, not a proof. Borderline translations can land in adjacent bands; the equivalence principle only requires material agreement.
- Texts are limited to 4000 characters per check.

## Fix after steward review (16 Dec 2026)
Score/verdict/error-type normalization now runs inside the function passed to `prompt_comparative`, so validators compare exactly the verdict that will be stored. Scores are also canonicalized away from band boundaries (FAITHFUL >=88, MINOR_ERRORS 63-82, DISTORTED <=56), so a raw 84 vs 85 disagreement can never be stored as the other band.
