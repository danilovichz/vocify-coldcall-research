# Vocify — Cold Call Research

276 llamadas en frío reales (B2B, España, Sales/Commercial Directors) hechas para validar el pain de Vocify (voz → actualización de CRM). Este repo es la referencia: el análisis, los datos que lo sustentan, y los transcripts completos.

> ⚠️ Contiene nombres reales, empresas, emails y teléfonos de prospectos (datos de cold calling B2B). Repo público por decisión explícita — tenlo en cuenta antes de enlazarlo o citarlo fuera de contexto.

## Empieza aquí

1. **[ANALYSIS.md](ANALYSIS.md)** — el análisis completo: dolor real vs confirmación educada, quién no es cliente, qué preguntas indican interés genuino, corte por sector, vocabulario del prospecto.
2. **[data/raw_for_llm/](data/raw_for_llm/)** — el dataset limpio y estructurado en el que se basa el análisis.
3. **[data/transcripts_raw_asr/](data/transcripts_raw_asr/)** — la fuente original: salida cruda del motor de transcripción (ASR) por llamada, en `.json` (con metadata/timestamps) y `.txt` (texto plano).

## Estructura del repo

```
.
├── README.md                     ← este archivo
├── ANALYSIS.md                   ← el informe completo
└── data/
    ├── raw_for_llm/               ← dataset estructurado (fuente de verdad para análisis)
    │   ├── README.md               ← qué es cada archivo
    │   ├── schema.json             ← mapa de archivos + orden de confianza
    │   ├── LABELING_CONTRACT.md    ← qué campo viene de dónde (transcript / HubSpot / modelo)
    │   ├── calls_catalog.json/csv  ← 1 fila por llamada, todos los campos, sin transcript completo
    │   ├── by_call/<call_id>.json  ← record completo por llamada, CON transcript íntegro
    │   ├── quote_bank_*.json       ← citas agrupadas por tipo (dolor, evasivas, preguntas de evaluación, ruido de logística)
    │   ├── counts_global.json      ← contadores agregados
    │   ├── counts_by_sector.json   ← contadores por sector
    │   ├── firmographics.json      ← datos de empresa/contacto normalizados desde HubSpot
    │   └── web_enrichment.json     ← datos de la web de la empresa cuando había dominio
    └── transcripts_raw_asr/       ← fuente cruda: 363 archivos, nombrados por call_id
        ├── <call_id>.json          ← salida completa del motor ASR (timestamps, confidence, speakers)
        └── <call_id>.txt           ← texto plano de la llamada
```

## Cómo se relacionan los datos

`transcripts_raw_asr/` es la fuente. `raw_for_llm/by_call/<call_id>.json` toma el texto de ahí y lo une con los datos de HubSpot (empresa, cargo, sector) y con etiquetas generadas por modelo (tipo de objeción, si hubo pregunta de evaluación, etc.) — esas etiquetas son low-cost, no ground truth, y `LABELING_CONTRACT.md` explica exactamente qué confiar y qué verificar contra el transcript. `quote_bank_*.json` son solo índices de citas hacia esos records, para no tener que releer 276 transcripts completos cada vez.

Nota: hay 363 archivos en `transcripts_raw_asr/` pero solo 276 llamadas en el análisis — el resto son llamadas fuera del alcance del estudio (pruebas, contactos sin match en HubSpot, etc.) y no están incluidas en `by_call/` ni en el análisis.

## Orden de confianza (si vas a citar algo de aquí)

1. El transcript (`by_call/*.json → transcript.text`, o los `.txt` en `transcripts_raw_asr/`)
2. Campos de HubSpot (`hubspot.*`, `firmographics.json`)
3. Datos de la web de la empresa, solo si `fetch_ok=true`
4. Etiquetas generadas por modelo (objeción, postura, tipo de evidencia) — útiles como índice, verificar contra el transcript antes de citarlas como hecho
