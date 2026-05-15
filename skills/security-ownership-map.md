---
type: skill
status: active
name: "security-ownership-map"
slug: "security-ownership-map"
source_url: "not specified"
raw_file: "raw-skills/security-ownership-map/security-ownership-map.md"
tags: [deployment, frontend, security, testing]
domains: ["security", "testing"]
project_types: ["web-app"]
technologies: ["not specified"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# security-ownership-map

## Cosa Fa

Analyze git repositories to build a security ownership topology (people-to-file), compute bus factor and sensitive-code ownership, and export CSV/JSON for graph databases and visualization. Trigger only when the user explicitly wants a security-oriented ownership or bus-factor analysis grounded in git history (for example: orphaned sensitive code, security maintainers, CODEOWNERS reality checks for risk, sensitive hotspots, or ownership clusters). Do not trigger for general maintainer lists or non-security ownership questions.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: security, testing.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita.
- Non usarla se serve una capacita non descritta nel raw.
- Non usarla se il rischio high non e accettabile per il progetto.

## Progetti In Cui E Utile

- web-app

## Input Tipici

- not specified

## Output Tipici

- not specified

## Tecnologie O Strumenti Collegati

- not specified

## Skill Complementari

- not specified

## Limiti E Rischi

- Rischio stimato: high.
- La scheda e generata automaticamente dal frontmatter e dalla descrizione del raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/security-ownership-map/security-ownership-map.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/frontend-web]], [[indexes/cybersecurity]]
- Skill correlate: [[security-threat-model]], [[aspnet-core]], [[cli-creator]], [[codebase-migrate]], [[finishing-a-development-branch]]
