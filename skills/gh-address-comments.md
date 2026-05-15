---
type: skill
status: active
name: "gh-address-comments"
slug: "gh-address-comments"
source_url: "not specified"
raw_file: "raw-skills/gh-address-comments/gh-address-comments.md"
tags: [agent, deployment, github, integrations]
domains: ["agent", "github"]
project_types: ["automation-agent"]
technologies: ["GitHub"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# gh-address-comments

## Cosa Fa

Help address review/issue comments on the open GitHub PR for the current branch using gh CLI; verify gh auth first and prompt the user to authenticate if not logged in.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: agent, github.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita.
- Non usarla se serve una capacita non descritta nel raw.
- Non usarla se il rischio high non e accettabile per il progetto.

## Progetti In Cui E Utile

- automation-agent

## Input Tipici

- not specified

## Output Tipici

- not specified

## Tecnologie O Strumenti Collegati

- GitHub

## Skill Complementari

- not specified

## Limiti E Rischi

- Rischio stimato: high.
- La scheda e generata automaticamente dal frontmatter e dalla descrizione del raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/gh-address-comments/gh-address-comments.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/devops-deployment]], [[indexes/integrations-tools]]
- Skill correlate: [[codebase-migrate]], [[connect]], [[connect-apps]], [[issue-triage]], [[pr-review-ci-fix]]
