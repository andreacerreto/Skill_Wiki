---
type: skill
status: active
name: "executing-plans"
slug: "executing-plans"
source_url: "not specified"
raw_file: "raw-skills/executing-plans/executing-plans.md"
tags: [agent, execution, planning, workflow]
domains: ["implementation", "workflow"]
project_types: ["general", "automation-agent"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# executing-plans

## Cosa Fa

Esegue un piano scritto in una sessione separata, caricando il contesto, avanzando per task e usando checkpoint di review.

## Quando Usarla

- Quando esiste gia un piano di implementazione scritto.
- Quando bisogna eseguire task ordinati con checkpoint.
- Quando serve sapere quando fermarsi e chiedere aiuto.

## Quando Non Usarla

- Non usarla per progettare da zero: prima serve una skill di planning.
- Non usarla se il piano e obsoleto o incoerente con il codice.
- Non usarla per saltare test o verifica finale.

## Progetti In Cui E Utile

- general
- automation-agent

## Input Tipici

- Piano di implementazione
- repository o workspace
- criteri di completamento

## Output Tipici

- Task implementati
- checkpoint di stato
- handoff o completamento

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[writing-plans]]
- [[verification-before-completion]]
- [[finishing-a-development-branch]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/executing-plans/executing-plans.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]]
- Skill correlate: [[brainstorming]], [[codebase-migrate]], [[create-plan]], [[deploy-pipeline]], [[dispatching-parallel-agents]]
