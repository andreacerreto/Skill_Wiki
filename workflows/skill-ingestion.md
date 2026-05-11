---
type: workflow
status: active
tags: [workflow, ingestion, skill]
created: "2026-05-11"
updated: "2026-05-11"
---

# Ingestione Skill

## Obiettivo

Trasformare una skill `.md` scaricata da internet in una scheda sintetica, cercabile e utile per il planning.

## Quando Usarlo

Usare quando aggiungi una nuova skill alla wiki.

## Passaggi

1. Metti il file scaricato in `inbox/`.
2. Cerca duplicati in `skills/`.
3. Scegli uno slug minuscolo con trattini.
4. Copia il file originale in `raw-skills/<slug>.md`.
5. Crea `skills/<slug>.md` da `templates/skill.md`.
6. Compila frontmatter e sezioni principali.
7. Aggiungi tag e tipi di progetto.
8. Aggiungi skill complementari solo se esistono o se il collegamento e evidente.
9. Aggiorna `skills/README.md`.
10. Aggiorna i bundle pertinenti.
11. Sposta la cartella sorgente da `inbox/<slug>/` a `inbox/esaminate/<slug>/`.
12. Aggiorna `meta/changelog.md`.
13. Fai commit Git.

## Controllo Qualita

- La skill ha uno scopo chiaro?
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

