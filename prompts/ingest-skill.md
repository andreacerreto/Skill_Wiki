---
type: prompt
status: active
tool: codex
tags: [ingestion, skill]
created: "2026-05-11"
updated: "2026-05-15"
---

# Importare Una Skill

## Prompt

```text
Devo importare una Agent Skill in questa Skill Wiki.

Ordine:
1. Leggi `README.md`, `AGENTS.md` e `meta/schema.md`.
2. Controlla se esiste gia una skill simile in `skills/`.
3. Leggi il file in `inbox/`.
4. Applica `skills/llm-neutral-skill-ingestion.md`: la scheda curata deve essere utilizzabile da Claude, Codex, Kimi, DeepSeek, ChatGPT e altri LLM.
5. Verifica che sia una skill operativa e non solo un articolo.
6. Sposta o copia il raw in `raw-skills/<slug>/<slug>.md`.
7. Crea `skills/<slug>.md` usando `templates/skill.md`.
8. Compila la scheda in modo sintetico e model-neutral:
   - cosa fa;
   - quando usarla;
   - quando non usarla;
   - input;
   - output;
   - tecnologie;
   - limiti e rischi;
   - fonte.
9. Distingui tool obbligatori da esempi o implementazioni opzionali.
10. Aggiorna `skills/README.md`.
11. Aggiorna eventuali bundle in `bundles/`.
12. Sposta la cartella sorgente da `inbox/<slug>/` a `inbox/esaminate/<slug>/`.
13. Aggiorna `meta/changelog.md`.

Non inventare capacita non presenti nel file raw.
Se un campo non e chiaro, scrivi `not specified`.
Non trasformare riferimenti a un modello specifico in requisiti generali se non sono essenziali alla skill.
```
