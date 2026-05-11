---
type: prompt
status: active
tool: codex
tags: [ingestion, skill]
created: "2026-05-11"
updated: "2026-05-11"
---

# Importare Una Skill

## Prompt

```text
Devo importare una Agent Skill in questa Skill Wiki.

Ordine:
1. Leggi `README.md`, `AGENTS.md` e `meta/schema.md`.
2. Controlla se esiste gia una skill simile in `skills/`.
3. Leggi il file in `inbox/`.
4. Verifica che sia una skill operativa e non solo un articolo.
5. Sposta o copia il raw in `raw-skills/<slug>.md`.
6. Crea `skills/<slug>.md` usando `templates/skill.md`.
7. Compila la scheda in modo sintetico:
   - cosa fa;
   - quando usarla;
   - quando non usarla;
   - input;
   - output;
   - tecnologie;
   - limiti e rischi;
   - fonte.
8. Aggiorna `skills/README.md`.
9. Aggiorna eventuali bundle in `bundles/`.
10. Sposta la cartella sorgente da `inbox/<slug>/` a `inbox/esaminate/<slug>/`.
11. Aggiorna `meta/changelog.md`.

Non inventare capacita non presenti nel file raw.
Se un campo non e chiaro, scrivi `not specified`.
```

