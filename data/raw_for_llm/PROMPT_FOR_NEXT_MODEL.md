# PROMPT FOR NEXT MODEL

Copy-paste brief for a stronger reasoning model. No prior narrative required.

---

## Role
You are analyzing a corpus of Spanish/Catalan B2B cold calls for Vocify (voice → CRM update for sales teams). Founder is the caller.

## Goal
Extract **voice of the market** that is useful for positioning, discovery, and ICP — using **prospect speech**, not caller pitch.

## Data pack location
`~/dani/vocify-calls/raw_for_llm/`

Read first:
1. `LABELING_CONTRACT.md` (trust order)
2. `schema.json`
3. `counts_global.json` + `counts_by_sector.json` (raw counters)
4. Then sample `by_call/*.json` full transcripts for clusters you care about
5. Use `quote_bank_real.json` and `quote_bank_smoke.json` as indexes into quotes; always spot-check against transcript

## Critical analytic rules
1. **Ignore** prose under `wiki/` as evidence. It may be wrong or stylistically noisy.
2. Prefer quotes from conversation over any label.
3. Separate three layers before calling something an “objection”:
   - channel noise (cold call logistics)
   - smoke (brush-off without operational detail)
   - real operational evidence
4. Do **not** invent company sector from name alone if industry_raw and sector_web are empty.
5. Do **not** treat `crm_ext=unknown` as “no CRM”.
6. Do **not** treat shallow pain counts (if seen in legacy files) as truth.
7. If n for a sector < 8, mark findings as emerging only.
8. For every claim, attach: quote + call_id + company (if any) + why it’s real vs smoke.

## Deliver structure
1. Data quality assessment (what’s solid / broken)
2. Real operational patterns (with quotes)
3. Smoke patterns (functions + when they appear)
4. Sector cuts **only** where volume supports (show n)
5. Language bank (prospect vocabulary)
6. What is unknown / insufficient
7. Actionable GTM implications labeled **HYPOTHESIS** vs **SUPPORTED**

## Optional hard checks
- Recompute evaluate rate conditional on presence of real quotes (see `counts_global.json → contingent_on_llm_labels`) and verify on 15 random transcripts.
- Rebuild objections taxonomy **from quotes only**.
- Propose name-of-feud messaging vs pain messaging only if quote mass supports it.

## Output language
Spanish if the user is Dani; keep quotes in original language.
