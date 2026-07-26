# raw_for_llm — pack pre-razonamiento

Export **antes** de mi narrativa del wiki. Hecho para que otro LLM (más fuerte) razone por su cuenta.

## Contenido

```
raw_for_llm/
├── README.md                     ← este archivo
├── LABELING_CONTRACT.md          ← qué es observación vs label LLM
├── PROMPT_FOR_NEXT_MODEL.md      ← brief listo para pegar
├── schema.json                   ← mapa de archivos + trust order
├── calls_catalog.json            ← 276 filas slim + quotes (sin transcript completo)
├── calls_catalog.csv             ← misma vista tabular
├── by_call/<call_id>.json        ← record completo + TRANSCRIPT full
├── quote_bank_smoke.json
├── quote_bank_real.json
├── quote_bank_channel_noise.json
├── quote_bank_eval_questions.json
├── quote_bank_pain_evidence.json
├── counts_global.json            ← contadores crudos
├── counts_by_sector.json
├── web_enrichment.json           ← solo domains que existían
└── firmographics.json
```

## Trust order (copy)

1. transcript  
2. HubSpot fields  
3. web title/meta si fetch_ok  
4. deep tags (smoke/real/posture) — verificar  
5. shallow outcome/crm — ruidoso  
6. `wiki/` — **no** es evidencia primaria  

## Regenerar

```bash
python3 /tmp/build_raw_for_llm.py
# or re-run the builder block if present under /tmp
```

Si no está el script, el pack ya está materializado aquí.

## Relación con el resto del folder

| path | rol |
|---|---|
| `raw_for_llm/` | input neutro para otro modelo |
| `wiki/` | síntesis mía (puede estar sesgada; no feed as gospel) |
| `analysis_joined.json` | join usado para construir este pack |
| `transcripts/` | fuente original; by_call embebe copia |

## Conteos al generar (recheck in counts_global.json)

- calls: 276  
- by_call files: 276  
- smoke quote items: 331  
- real quote items: 344  
- channel_noise items: 457  
- eval_questions items: 54  
- pain_evidence items: 62  
