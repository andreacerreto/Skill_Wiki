---
type: skill
status: active
name: "issue-triage"
slug: "issue-triage"
source_url: ""
raw_file: "raw-skills/issue-triage/issue-triage.md"
tags: [agent, backend, code-review, deployment, github, integrations, testing, tools, workflow]
domains: []
project_types: [automation-agent]
technologies: [Composio CLI, Linear, Jira, Sentry]
skill_kind: "operational"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# issue-triage

## Cosa Fa

Triage Linear or Jira backlogs and run bug sweeps via the Composio CLI. Bulk-fetch issues, dedupe, relabel, reassign, and post summaries - all from the shell without clicking through the UI.

## Quando Usarla

- Quando serve la capacita descritta dalla skill raw: Triage Linear or Jira backlogs and run bug sweeps via the Composio CLI. Bulk-fetch issues, dedupe, relabel, reassign, and post summaries - all from the shell without clicking through the UI.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita o se mancano gli strumenti/prerequisiti indicati nel raw.

## Progetti In Cui E Utile

- automation-agent

## Input Tipici

- Contesto utente, servizio target e Composio CLI configurata.

## Output Tipici

- Azioni eseguite o report prodotti tramite Composio CLI.

## Tecnologie O Strumenti Collegati

- Composio CLI, Linear, Jira, Sentry

## Skill Complementari

- not specified

## Limiti E Rischi

- Verificare prerequisiti e accessi indicati nel raw prima dell'uso.
- Rischio classificato come high in base a side effect, integrazioni esterne o modifica di file/dati.

## Fonte

- File raw: raw-skills/issue-triage/issue-triage.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/backend-api-devtools]], [[indexes/integrations-tools]]
- Skill correlate: [[codebase-migrate]], [[sentry-triage]], [[pr-review-ci-fix]], [[deploy-pipeline]], [[connect]]
