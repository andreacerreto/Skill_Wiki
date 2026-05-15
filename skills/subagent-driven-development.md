---
type: skill
status: active
name: "subagent-driven-development"
slug: "subagent-driven-development"
source_url: "not specified"
raw_file: "raw-skills/subagent-driven-development/subagent-driven-development.md"
tags: [agent, agent-orchestration, implementation, planning, workflow]
domains: ["agent-orchestration", "implementation"]
project_types: ["automation-agent", "general"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# subagent-driven-development

## Cosa Fa

Coordina implementazioni con subagent su task indipendenti, includendo template per implementer, spec reviewer e code-quality reviewer.

## Quando Usarla

- Quando un piano contiene task indipendenti eseguibili nella stessa sessione.
- Quando si possono assegnare ownership separate a piu agenti.
- Quando serve integrare risultati paralleli in modo controllato.

## Quando Non Usarla

- Non usarla se il lavoro e sequenziale o fortemente accoppiato.
- Non usarla se i subtask scrivono sugli stessi file.
- Non usarla senza review e integrazione finale locale.

## Progetti In Cui E Utile

- automation-agent
- general

## Input Tipici

- Piano di implementazione
- task indipendenti
- ownership file o moduli

## Output Tipici

- Subtask eseguiti
- patch integrate
- review qualita

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[dispatching-parallel-agents]]
- [[executing-plans]]
- [[requesting-code-review]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/subagent-driven-development/subagent-driven-development.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]]
- Skill correlate: [[dispatching-parallel-agents]], [[brainstorming]], [[executing-plans]], [[codebase-migrate]], [[create-plan]]
