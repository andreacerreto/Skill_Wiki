---
type: skill
status: active
name: "requesting-code-review"
slug: "requesting-code-review"
source_url: "not specified"
raw_file: "raw-skills/requesting-code-review/requesting-code-review.md"
tags: [agent, code-review, testing, workflow]
domains: ["code-review", "development-workflow"]
project_types: ["general", "automation-agent"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# requesting-code-review

## Cosa Fa

Definisce quando e come richiedere una code review al termine di task importanti, feature maggiori o prima del merge.

## Quando Usarla

- Quando un cambiamento e pronto per una seconda valutazione.
- Quando una feature o fix ha impatto non banale.
- Prima di merge o consegna se serve controllo indipendente.

## Quando Non Usarla

- Non usarla per micro-cambiamenti senza rischio.
- Non usarla prima di avere verificato localmente cio che si dichiara.
- Non sostituisce la responsabilita di correggere problemi evidenti.

## Progetti In Cui E Utile

- general
- automation-agent

## Input Tipici

- Diff implementato
- requisiti
- test eseguiti

## Output Tipici

- Richiesta di review
- prompt reviewer
- lista rischi da controllare

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[receiving-code-review]]
- [[verification-before-completion]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/requesting-code-review/requesting-code-review.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]]
- Skill correlate: [[codebase-migrate]], [[issue-triage]], [[receiving-code-review]], [[sentry-triage]], [[support-ticket-triage]]
