---
type: skill
status: active
name: "buildkite-automation"
slug: "buildkite-automation"
source_url: ""
raw_file: "raw-skills/buildkite-automation/buildkite-automation.md"
tags: [agent, automation, integrations, tools, deployment, backend]
domains: []
project_types: [automation-agent, web-app, deployment]
technologies: [Composio CLI, Buildkite]
skill_kind: "composio-automation"
risk: high
created: "2026-05-12"
updated: "2026-05-12"
---

# buildkite-automation

## Cosa Fa

"Automate Buildkite tasks via Rube MCP (Composio). Always search tools first for current schemas."

## Quando Usarla

- Quando serve automatizzare o integrare il servizio indicato tramite Composio CLI.
- Quando il progetto richiede azioni operative, lettura dati o workflow esterni collegati a questa integrazione.

## Quando Non Usarla

- Non usarla se il progetto non usa Composio CLI o non richiede questa integrazione specifica.
- Non usarla senza verificare credenziali, permessi e side effect del servizio esterno.

## Progetti In Cui E Utile

- automation-agent
- web-app
- deployment

## Input Tipici

- Contesto operativo, account o servizio target, credenziali/permessi Composio e parametri dell'azione.

## Output Tipici

- Azioni eseguite sul servizio esterno, dati recuperati, report o conferma operativa.

## Tecnologie O Strumenti Collegati

- Composio CLI, Buildkite

## Skill Complementari

- [[connect]]

## Limiti E Rischi

- Skill importata dalla collezione composio-skills; verificare il raw prima dell'uso operativo.
- Rischio classificato come high perche puo coinvolgere servizi esterni, credenziali, dati o side effect.

## Fonte

- File raw: raw-skills/buildkite-automation/buildkite-automation.md
- URL:

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/integrations-tools]], [[indexes/devops-deployment]], [[indexes/backend-api-devtools]]
- Skill correlate: [[connect]], [[deploy-pipeline]]
