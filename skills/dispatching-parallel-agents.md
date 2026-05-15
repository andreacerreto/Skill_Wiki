---
type: skill
status: active
name: "dispatching-parallel-agents"
slug: "dispatching-parallel-agents"
source_url: "not specified"
raw_file: "raw-skills/dispatching-parallel-agents/dispatching-parallel-agents.md"
tags: [agent, agent-orchestration, parallelism, planning, workflow]
domains: ["agent-orchestration", "workflow"]
project_types: ["automation-agent", "general"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# dispatching-parallel-agents

## Cosa Fa

Guida la suddivisione di due o piu attivita indipendenti in incarichi paralleli per agenti, con review e integrazione finale.

## Quando Usarla

- Quando ci sono task indipendenti senza stato condiviso o dipendenze sequenziali.
- Quando ricerca, implementazione o verifica possono procedere in parallelo.
- Quando serve accelerare lavoro multi-area mantenendo responsabilita chiare.

## Quando Non Usarla

- Non usarla se il prossimo step e bloccato dal risultato di un solo task.
- Non usarla per task strettamente accoppiati o con write set sovrapposti.
- Non usarla quando il coordinamento costa piu del lavoro locale.

## Progetti In Cui E Utile

- automation-agent
- general

## Input Tipici

- Lista task
- confini di ownership
- dipendenze note

## Output Tipici

- Task paralleli assegnati
- risultati integrabili
- review finale

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[subagent-driven-development]]
- [[verification-before-completion]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/dispatching-parallel-agents/dispatching-parallel-agents.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]]
- Skill correlate: [[subagent-driven-development]], [[brainstorming]], [[executing-plans]], [[codebase-migrate]], [[create-plan]]
