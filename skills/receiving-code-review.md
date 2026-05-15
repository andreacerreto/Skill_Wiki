---
type: skill
status: active
name: "receiving-code-review"
slug: "receiving-code-review"
source_url: "not specified"
raw_file: "raw-skills/receiving-code-review/receiving-code-review.md"
tags: [agent, code-review, testing, workflow]
domains: ["code-review", "development-workflow"]
project_types: ["general"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# receiving-code-review

## Cosa Fa

Struttura la risposta a feedback di code review con verifica tecnica, chiarimento delle ambiguita e implementazione solo dei rilievi validi.

## Quando Usarla

- Quando arrivano commenti di review umani o automatici.
- Quando un suggerimento sembra ambiguo, discutibile o rischioso.
- Quando bisogna distinguere accordo, chiarimento e controproposta tecnica.

## Quando Non Usarla

- Non usarla per accettare feedback alla cieca.
- Non usarla se non c'e alcun feedback da valutare.
- Non sostituisce test dopo le modifiche richieste.

## Progetti In Cui E Utile

- general

## Input Tipici

- Commenti di review
- diff o codice interessato
- contesto tecnico

## Output Tipici

- Analisi del feedback
- fix selezionati
- risposta motivata

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[requesting-code-review]]
- [[verification-before-completion]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/receiving-code-review/receiving-code-review.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]]
- Skill correlate: [[codebase-migrate]], [[requesting-code-review]], [[finishing-a-development-branch]], [[issue-triage]], [[sentry-triage]]
