---
type: skill
status: active
name: "codebase-migrate"
slug: "codebase-migrate"
source_url: ""
raw_file: "raw-skills/codebase-migrate/codebase-migrate.md"
tags: [agent, backend, code-review, deployment, github, integrations, testing, tools, workflow]
domains: []
project_types: [automation-agent, deployment]
technologies: [Composio CLI, GitHub, Linear, Jira]
skill_kind: "operational"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# codebase-migrate

## Cosa Fa

Run large codebase migrations and multi-file refactors. Uses the Composio CLI to coordinate issue tracking, batched PRs, and CI verification while the agent executes the transforms locally across hundreds of files.

## Quando Usarla

- Quando serve la capacita descritta dalla skill raw: Run large codebase migrations and multi-file refactors. Uses the Composio CLI to coordinate issue tracking, batched PRs, and CI verification while the agent executes the transforms locally across hundreds of files.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita o se mancano gli strumenti/prerequisiti indicati nel raw.

## Progetti In Cui E Utile

- automation-agent
- deployment

## Input Tipici

- Contesto utente, servizio target e Composio CLI configurata.

## Output Tipici

- Azioni eseguite o report prodotti tramite Composio CLI.

## Tecnologie O Strumenti Collegati

- Composio CLI, GitHub, Linear, Jira

## Skill Complementari

- not specified

## Limiti E Rischi

- Verificare prerequisiti e accessi indicati nel raw prima dell'uso.
- Rischio classificato come high in base a side effect, integrazioni esterne o modifica di file/dati.

## Fonte

- File raw: raw-skills/codebase-migrate/codebase-migrate.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/backend-api-devtools]], [[indexes/integrations-tools]]
- Skill correlate: [[issue-triage]], [[sentry-triage]], [[pr-review-ci-fix]], [[deploy-pipeline]], [[connect]]
