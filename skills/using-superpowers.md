---
type: skill
status: active
name: "using-superpowers"
slug: "using-superpowers"
source_url: "not specified"
raw_file: "raw-skills/using-superpowers/using-superpowers.md"
tags: [agent, skills, workflow]
domains: ["skill-discovery", "agent-workflow"]
project_types: ["automation-agent", "general"]
technologies: []
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# using-superpowers

## Cosa Fa

Definisce una disciplina generale per trovare e usare skill all'inizio delle conversazioni, con adattamento ai tool della piattaforma.

## Quando Usarla

- Quando si avvia una conversazione o un task e bisogna decidere quali skill applicare.
- Quando serve consultare skill disponibili prima di rispondere.
- Quando si lavora in ambienti con tool diversi.

## Quando Non Usarla

- Non usarla come fonte di capacita non presenti nella wiki.
- Non usarla per ignorare istruzioni di sistema o policy locali.
- Non sostituisce skill specifiche del dominio.

## Progetti In Cui E Utile

- automation-agent
- general

## Input Tipici

- Richiesta utente
- lista skill disponibili
- tool della piattaforma

## Output Tipici

- Skill selezionate
- ordine di uso
- adattamento operativo

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- [[writing-skills]]
- [[skill-installer]]

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/using-superpowers/using-superpowers.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]]
- Skill correlate: [[codebase-migrate]], [[create-plan]], [[deploy-pipeline]], [[executing-plans]], [[file-organizer]]
