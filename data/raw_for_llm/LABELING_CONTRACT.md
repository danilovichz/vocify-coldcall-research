# LABELING CONTRACT — how fields were produced

This pack mixes **observed data** and **LLM labels**. A stronger model must not collapse the two.

## Trust order (hard)

1. **Transcript text** (`by_call/<id>.json` → `transcript.text`)  
2. **HubSpot structured** (`hubspot.*`, `firmographics.json`)  
3. **Web fetch residue** (`web_enrichment.json` title/meta/evidence_from_page when `fetch_ok=true`)  
4. **Deep tags** (`layered_quotes`, `buying_posture`) — model-labeled  
5. **Shallow extract** (`outcome`, `crm_ext`, `sentiment`) — weaker model-labeled  
6. **Wiki markdown under `wiki/`** — human+assistant narrative. **Not primary evidence.**

## Field origins

| Field | Origin | Noise risk |
|---|---|---|
| `hubspot.*` | HubSpot CRM API | list/enrichment quality (Apollo-like industry labels) |
| `sector_hs` | rule map on HubSpot `industry` string | bad industry → bad sector |
| `sector_web` | LLM on fetched homepage | only if domain exists + fetch OK |
| `sector_final` | usually = sector_hs; web only fills unknown/other or is flagged on conflict | conflicts exist (~26 calls) |
| `outcome` | shallow extract LLM on transcript | ok-ish; verify on important calls |
| `crm_ext` | shallow extract | `unknown` ≠ no CRM |
| `buying_posture` | deep tag LLM | verify vs transcript |
| `smoke[]` / `real_evidence[]` | deep tag LLM | **quotes are the value**; type/function is a guess |
| `llm_note` inside quote items | deep tag LLM rationale | optional; can ignore |
| `business_pain_evidence` | deep tag LLM | can still be contaminated — check transcript |
| `web_*.llm` | LLM on page text | do not extrapolate to calls without domain |

## Deep-tag definitions used (for audit, not gospel)

```
channel_noise  = cold-call logistics (don't know you, bad time to talk, vacation, number origin)
smoke          = social close WITHOUT operational substance
                 functions: status_protect | kill | delay | handoff | polite_exit
real_evidence  = prospect gives operational substance
                 types: process_control | stack_crm | team_structure | buying_process
                        | fit_break | pain | budget | eval_question | other
buying_posture = kill | delay | evaluate | champion_no_authority | fit_break | unclear | handoff
```

These were applied by `google/gemini-3.1-flash-lite` over full transcripts.  
They are **scalable labels**, not hand-coded ground truth.

## Known failure modes

1. Shallow `pain_points` / older wiki text over-counted caller pitch as prospect pain. Prefer transcript.  
2. Diarization / ASR errors (names, brands).  
3. Industry labels in EN mixture from enrichment tools.  
4. Company→domain missing for ~57% of calls; no URL analysis there.  
5. Call not always associated to Company object in HubSpot (name often on Contact.company text only).

## Counts files

`counts_*.json` are **counters only**.  
Any percentage or “insight” must be recomputed by the reading model if it disagrees with labeling quality.
