---
type: prompt
status: active
tool: codex
tags: [planning, skill-selection]
created: "2026-05-11"
updated: "2026-05-11"
---

# Pianificare Con La Skill Wiki

## Prompt

```text
Consulta questa Skill Wiki locale per scegliere le skill piu adatte al progetto.

Ordine:
1. Leggi `README.md`, `AGENTS.md` e `meta/schema.md`.
2. Cerca in `bundles/` un tipo di progetto simile.
3. Cerca in `skills/` usando parole chiave del progetto.
4. Considera solo skill presenti nella wiki.
5. Preferisci skill con status `active`.
6. Usa skill `needs-review` solo segnalandolo.
7. Se una skill utile manca, indicala come gap.
8. Non leggere `raw-skills/` nella fase iniziale di progettazione, salvo richiesta esplicita.

Dato il progetto dell'utente, produci:

## Skill Consigliate

| Area | Skill | Perche Serve | Priorita |
|---|---|---|---|

## Skill Opzionali

## Skill Mancanti Da Cercare O Creare

## Ordine Consigliato Di Utilizzo

## Rischi O Attenzioni

## Piano Sintetico Di Progetto
```

## Note

- Non inventare skill non presenti in `skills/`.
- I bundle possono suggerire aree, ma le skill consigliate devono esistere nella wiki oppure essere marcate come gap.

