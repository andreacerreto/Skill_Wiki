# Schema Della Skill Wiki

Questo file definisce le convenzioni minime della vault.

## Tipi Di Nota

- `skill`: scheda sintetica di una Agent Skill.
- `index`: sotto indice tematico che collega skill per macroargomento.
- `skill-bundle`: combinazione consigliata di skill per un tipo di progetto.
- `prompt`: prompt riusabile.
- `workflow`: procedura operativa.
- `glossary`: voce breve di glossario.
- `open-question`: dubbio o decisione aperta.

## Status

- `draft`: appena creata, incompleta.
- `needs-review`: utile ma da controllare.
- `active`: usabile nei piani.
- `archived`: non consigliata, mantenuta per storico.

## Risk

- `low`: uso informativo o locale, basso rischio.
- `medium`: puo modificare file o influenzare architettura.
- `high`: puo gestire credenziali, dati sensibili, sicurezza, deploy o side effect esterni.

## Frontmatter Skill

```yaml
---
type: skill
status: draft
name: ""
slug: ""
source_url: ""
raw_file: "raw-skills/<slug>/<slug>.md"
tags: []
domains: []
project_types: []
technologies: []
skill_kind: ""
risk: low
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
---
```

## Frontmatter Bundle

```yaml
---
type: skill-bundle
status: active
tags: []
project_type: ""
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
---
```

## Frontmatter Index

```yaml
---
type: index
status: active
tags: []
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
---
```

## Naming

- Usare minuscole e trattini: `excel-processing.md`.
- Evitare spazi, accenti e titoli vaghi.
- Usare nomi brevi e descrittivi.
- Non cambiare slug senza aggiornare link e index.

## Cartelle

- `inbox/`: skill non ancora lavorate.
- `inbox/esaminate/`: archivio locale delle cartelle skill gia importate; non e usato per il planning.
- `raw-skills/`: file originali.
- `skills/`: schede curate.
- `indexes/`: sotto indici tematici.
- `bundles/`: combinazioni per tipi di progetto.
- `prompts/`: prompt riusabili.
- `workflows/`: procedure.
- `templates/`: modelli.
- `meta/`: schema e manutenzione.

## Regola Di Planning

Il Planning Agent consulta prima `indexes/`, `bundles/` e `skills/`.
Legge `raw-skills/` solo dopo aver selezionato una skill o se serve verificare una capacita specifica.
