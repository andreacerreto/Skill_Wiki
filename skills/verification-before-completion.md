---
type: skill
status: active
name: "verification-before-completion"
slug: "verification-before-completion"
source_url: "not specified"
raw_file: "raw-skills/verification-before-completion/verification-before-completion.md"
tags: [agent, frontend, testing, verification, workflow]
domains: ["quality-assurance", "development-workflow"]
project_types: ["general", "web-app", "automation-agent"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# verification-before-completion

## Cosa Fa

Impone evidenza prima delle dichiarazioni di completamento: eseguire verifiche, leggere output e confermare risultati prima di dire che qualcosa e fatto.

## Quando Usarla

- Prima di dichiarare lavoro completato, fixato o test passante.
- Prima di commit, PR o handoff.
- Quando serve distinguere ipotesi da evidenza verificata.

## Quando Non Usarla

- Non usarla come sostituto dei test corretti.
- Non usarla se non c'e nulla da verificare, ma va dichiarata la mancanza di verifica.
- Non permette affermazioni di successo senza output controllato.

## Progetti In Cui E Utile

- general
- web-app
- automation-agent

## Input Tipici

- Comandi di verifica
- output test
- criteri di completamento

## Output Tipici

- Evidenza verificata
- rischi residui
- stato finale onesto

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[requesting-code-review]]
- [[finishing-a-development-branch]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/verification-before-completion/verification-before-completion.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]], [[indexes/frontend-web]]
- Skill correlate: [[systematic-debugging]], [[test-driven-development]], [[webapp-testing]], [[codebase-migrate]], [[finishing-a-development-branch]]
