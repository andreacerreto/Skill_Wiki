---
type: skill
status: active
name: "security-threat-model"
slug: "security-threat-model"
source_url: "not specified"
raw_file: "raw-skills/security-threat-model/security-threat-model.md"
tags: [deployment, frontend, security, testing]
domains: ["frontend", "security"]
project_types: ["web-app"]
technologies: ["not specified"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# security-threat-model

## Cosa Fa

Repository-grounded threat modeling that enumerates trust boundaries, assets, attacker capabilities, abuse paths, and mitigations, and writes a concise Markdown threat model. Trigger only when the user explicitly asks to threat model a codebase or path, enumerate threats/abuse paths, or perform AppSec threat modeling. Do not trigger for general architecture summaries, code review, or non-security design work.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: frontend, security.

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

- File raw: raw-skills/security-threat-model/security-threat-model.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/testing-debugging-review]], [[indexes/devops-deployment]], [[indexes/frontend-web]], [[indexes/cybersecurity]]
- Skill correlate: [[security-ownership-map]], [[aspnet-core]], [[cli-creator]], [[playwright]], [[playwright-interactive]]
