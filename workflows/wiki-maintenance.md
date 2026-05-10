---
type: workflow
status: active
tags: [workflow, maintenance]
created: "2026-05-11"
updated: "2026-05-11"
---

# Manutenzione Della Skill Wiki

## Obiettivo

Mantenere la vault semplice, cercabile e utile per scegliere skill durante la progettazione.

## Routine Settimanale

1. Svuota o riduci `inbox/`.
2. Controlla skill con `status: draft`.
3. Controlla skill con `status: needs-review`.
4. Aggiorna `skills/README.md` se mancano righe.
5. Cerca duplicati evidenti.
6. Aggiorna bundle se sono state aggiunte skill nuove.
7. Aggiorna `meta/open-questions.md`.
8. Aggiorna `meta/changelog.md`.
9. Fai commit Git.

## Routine Mensile

1. Archivia skill inutili o superate.
2. Rivedi tag ricorrenti.
3. Rivedi `bundles/`.
4. Aggiorna `meta/glossary.md`.
5. Testa il prompt `prompts/plan-with-skill-wiki.md` con almeno 3 brief.

## Controllo Qualita

- Le skill hanno frontmatter valido?
- Ogni skill ha `tags`, `technologies`, `project_types`, `risk`, `status`?
- I bundle linkano o descrivono aree davvero utili?
- Il modello segnala gap invece di inventare skill?
- La wiki resta semplice?

## Output Finale

- vault piu pulita;
- skill index aggiornato;
- bundle piu utili;
- changelog aggiornato.

