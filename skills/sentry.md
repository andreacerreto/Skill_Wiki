---
type: skill
status: active
name: "sentry"
slug: "sentry"
source_url: "not specified"
raw_file: "raw-skills/sentry/sentry.md"
tags: [agent, data, integrations, testing]
domains: ["agent", "data"]
project_types: ["data-dashboard", "automation-agent"]
technologies: ["Sentry"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# sentry

## Cosa Fa

Use when the user asks to inspect Sentry issues or events, summarize recent production errors, or pull basic Sentry health data via the Sentry CLI; perform read-only queries using the `sentry` command.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: agent, data.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita.
- Non usarla se serve una capacita non descritta nel raw.
- Non usarla se il rischio high non e accettabile per il progetto.

## Progetti In Cui E Utile

- data-dashboard
- automation-agent

## Input Tipici

- not specified

## Output Tipici

- not specified

## Tecnologie O Strumenti Collegati

- Sentry

## Skill Complementari

- not specified

## Limiti E Rischi

- Rischio stimato: high.
- La scheda e generata automaticamente dal frontmatter e dalla descrizione del raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/sentry/sentry.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/testing-debugging-review]], [[indexes/data-analytics-finance]], [[indexes/integrations-tools]]
- Skill correlate: [[pr-review-ci-fix]], [[datadog-logs]], [[helium-mcp]], [[meeting-notes-and-actions]], [[paperjsx]]
