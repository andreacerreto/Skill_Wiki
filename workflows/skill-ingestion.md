---
type: workflow
status: active
tags: [workflow, ingestion, skill]
created: "2026-05-11"
updated: "2026-05-15"
---

# Ingestione Skill

## Obiettivo

Trasformare una skill `.md` scaricata da internet in una scheda sintetica, cercabile e utile per il planning.

## Quando Usarlo

Usare quando aggiungi una nuova skill alla wiki.

## Passaggi

1. Metti il file scaricato in `inbox/`.
2. Applica [[llm-neutral-skill-ingestion]] come controllo di base: la scheda curata deve descrivere capacita, input, output, rischi e requisiti in modo utilizzabile da LLM diversi.
3. Cerca duplicati in `skills/`.
4. Scegli uno slug minuscolo con trattini.
5. Copia il file originale in `raw-skills/<slug>/<slug>.md`.
6. Crea `skills/<slug>.md` da `templates/skill.md`.
7. Compila frontmatter e sezioni principali senza inventare capacita assenti dal raw.
8. Aggiungi tag e tipi di progetto.
9. Aggiungi skill complementari solo se esistono o se il collegamento e evidente.
10. Aggiorna `skills/README.md`.
11. Aggiorna i bundle pertinenti.
12. Sposta la cartella sorgente da `inbox/<slug>/` a `inbox/esaminate/<slug>/`.
13. Aggiorna `meta/changelog.md`.
14. Fai commit Git.

## Controllo Qualita

- La skill ha uno scopo chiaro?
- La scheda e model-neutral e utilizzabile da Claude, Codex, Kimi, DeepSeek, ChatGPT e altri LLM?
- I tool specifici sono descritti come requisiti reali solo quando il raw lo richiede?
- La scheda dice quando usarla?
- La scheda dice quando non usarla?
- Tags e tecnologie sono utili alla ricerca?
- Il file raw e linkato?
- Il planning puo capire a quali progetti serve?
- Eventuali limiti o rischi sono indicati?

## Output Finale

- file in `raw-skills/`;
- scheda in `skills/`;
- index aggiornato;
- bundle eventualmente aggiornati;
- changelog aggiornato;
- cartella sorgente archiviata in `inbox/esaminate/`.
