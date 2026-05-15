---
type: skill
status: active
name: "pr-review-ci-fix"
slug: "pr-review-ci-fix"
source_url: ""
raw_file: "raw-skills/pr-review-ci-fix/pr-review-ci-fix.md"
tags: [agent, backend, code-review, data, deployment, github, integrations, testing, tools]
domains: []
project_types: [automation-agent, data-dashboard, deployment]
technologies: [Composio CLI, GitHub, GitLab]
skill_kind: "operational"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# pr-review-ci-fix

## Cosa Fa

Automated PR review and CI auto-fix for GitHub and GitLab using the Composio CLI. Pulls diffs, fetches failing job logs, posts review comments, and loops fix commits until checks go green.

## Quando Usarla

- Quando serve la capacita descritta dalla skill raw: Automated PR review and CI auto-fix for GitHub and GitLab using the Composio CLI. Pulls diffs, fetches failing job logs, posts review comments, and loops fix commits until checks go green.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita o se mancano gli strumenti/prerequisiti indicati nel raw.

## Progetti In Cui E Utile

- automation-agent
- data-dashboard
- deployment

## Input Tipici

- Contesto utente, servizio target e Composio CLI configurata.

## Output Tipici

- Azioni eseguite o report prodotti tramite Composio CLI.

## Tecnologie O Strumenti Collegati

- Composio CLI, GitHub, GitLab

## Skill Complementari

- not specified

## Limiti E Rischi

- Verificare prerequisiti e accessi indicati nel raw prima dell'uso.
- Rischio classificato come high in base a side effect, integrazioni esterne o modifica di file/dati.

## Fonte

- File raw: raw-skills/pr-review-ci-fix/pr-review-ci-fix.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/backend-api-devtools]], [[indexes/data-analytics-finance]], [[indexes/integrations-tools]]
- Skill correlate: [[codebase-migrate]], [[issue-triage]], [[sentry-triage]], [[deploy-pipeline]], [[connect]]
