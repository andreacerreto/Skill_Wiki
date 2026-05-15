---
type: skill
status: active
name: "skill-installer"
slug: "skill-installer"
source_url: "not specified"
raw_file: "raw-skills/skill-installer/skill-installer.md"
tags: [agent, deployment, github, integrations]
domains: ["agent", "github"]
project_types: ["automation-agent"]
technologies: ["GitHub"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# skill-installer

## Cosa Fa

Install Codex skills into $CODEX_HOME/skills from a curated list or a GitHub repo path. Use when a user asks to list installable skills, install a curated skill, or install a skill from another repo (including private repos).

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

- File raw: raw-skills/skill-installer/skill-installer.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/devops-deployment]], [[indexes/integrations-tools]]
- Skill correlate: [[codebase-migrate]], [[connect]], [[connect-apps]], [[gh-address-comments]], [[issue-triage]]
