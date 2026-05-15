---
type: skill
status: active
name: "sentry-triage"
slug: "sentry-triage"
source_url: ""
raw_file: "raw-skills/sentry-triage/sentry-triage.md"
tags: [agent, backend, code-review, deployment, github, integrations, testing, tools, workflow]
domains: []
project_types: [automation-agent]
technologies: [Composio CLI, Sentry]
skill_kind: "operational"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# sentry-triage

## Cosa Fa

Diagnose Sentry issues without copy-pasting stack traces. Uses the Composio CLI to pull issue details, events, breadcrumbs, and suspect commits, then maps the frames to local source so the agent can propose a fix directly.

## Quando Usarla

- Quando serve la capacita descritta dalla skill raw: Diagnose Sentry issues without copy-pasting stack traces. Uses the Composio CLI to pull issue details, events, breadcrumbs, and suspect commits, then maps the frames to local source so the agent can propose a fix directly.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita o se mancano gli strumenti/prerequisiti indicati nel raw.

## Progetti In Cui E Utile

- automation-agent

## Input Tipici

- Contesto utente, servizio target e Composio CLI configurata.

## Output Tipici

- Azioni eseguite o report prodotti tramite Composio CLI.

## Tecnologie O Strumenti Collegati

- Composio CLI, Sentry

## Skill Complementari

- not specified

## Limiti E Rischi

- Verificare prerequisiti e accessi indicati nel raw prima dell'uso.
- Rischio classificato come high in base a side effect, integrazioni esterne o modifica di file/dati.

## Fonte

- File raw: raw-skills/sentry-triage/sentry-triage.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]], [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/backend-api-devtools]], [[indexes/integrations-tools]]
- Skill correlate: [[codebase-migrate]], [[issue-triage]], [[pr-review-ci-fix]], [[deploy-pipeline]], [[connect]]
