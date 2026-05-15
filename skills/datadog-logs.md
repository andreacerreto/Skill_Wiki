---
type: skill
status: active
name: "datadog-logs"
slug: "datadog-logs"
source_url: ""
raw_file: "raw-skills/datadog-logs/datadog-logs.md"
tags: [agent, backend, data, integrations, tools]
domains: []
project_types: [automation-agent, data-dashboard]
technologies: [Composio CLI, Datadog]
skill_kind: "operational"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# datadog-logs

## Cosa Fa

Query and filter Datadog logs from the shell using the Composio CLI. Run scoped log searches, pivot across services/environments, and export structured JSON for downstream agents instead of click-driving the Datadog UI.

## Quando Usarla

- Quando serve la capacita descritta dalla skill raw: Query and filter Datadog logs from the shell using the Composio CLI. Run scoped log searches, pivot across services/environments, and export structured JSON for downstream agents instead of click-driving the Datadog UI.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita o se mancano gli strumenti/prerequisiti indicati nel raw.

## Progetti In Cui E Utile

- automation-agent
- data-dashboard

## Input Tipici

- Contesto utente, servizio target e Composio CLI configurata.

## Output Tipici

- Azioni eseguite o report prodotti tramite Composio CLI.

## Tecnologie O Strumenti Collegati

- Composio CLI, Datadog

## Skill Complementari

- not specified

## Limiti E Rischi

- Verificare prerequisiti e accessi indicati nel raw prima dell'uso.
- Rischio classificato come high in base a side effect, integrazioni esterne o modifica di file/dati.

## Fonte

- File raw: raw-skills/datadog-logs/datadog-logs.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/backend-api-devtools]], [[indexes/data-analytics-finance]], [[indexes/integrations-tools]]
- Skill correlate: [[helium-mcp]], [[pr-review-ci-fix]], [[deploy-pipeline]], [[paperjsx]], [[codebase-migrate]]
