---
type: skill
status: active
name: "finishing-a-development-branch"
slug: "finishing-a-development-branch"
source_url: "not specified"
raw_file: "raw-skills/finishing-a-development-branch/finishing-a-development-branch.md"
tags: [agent, deployment, git, testing, workflow]
domains: ["git", "development-workflow"]
project_types: ["general", "deployment"]
technologies: ["Git"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# finishing-a-development-branch

## Cosa Fa

Guida la chiusura di una branch di sviluppo dopo implementazione e test, scegliendo tra merge, pull request, cleanup o ulteriori verifiche.

## Quando Usarla

- Quando l'implementazione e completa e i test passano.
- Quando bisogna decidere come integrare o pubblicare il lavoro.
- Quando serve controllare stato Git, base branch e opzioni di consegna.

## Quando Non Usarla

- Non usarla prima di avere evidenza di test o verifica.
- Non usarla per forzare merge o cleanup non richiesti.
- Non usarla se ci sono modifiche non comprese nel working tree.

## Progetti In Cui E Utile

- general
- deployment

## Input Tipici

- Working tree Git
- risultati test
- base branch
- policy di integrazione

## Output Tipici

- Opzioni di completamento
- PR o merge plan
- cleanup controllato

## Tecnologie O Strumenti Collegati

- Git

## Skill Complementari

- [[verification-before-completion]]
- [[requesting-code-review]]

## Limiti E Rischi

- Rischio stimato: high.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/finishing-a-development-branch/finishing-a-development-branch.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]], [[indexes/devops-deployment]]
- Skill correlate: [[codebase-migrate]], [[issue-triage]], [[sentry-triage]], [[deploy-pipeline]], [[receiving-code-review]]
