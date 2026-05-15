---
type: skill
status: active
name: "figma-generate-design"
slug: "figma-generate-design"
source_url: "not specified"
raw_file: "raw-skills/figma-generate-design/figma-generate-design.md"
tags: [agent, design, figma, frontend]
domains: ["frontend", "agent", "figma"]
project_types: ["web-app", "automation-agent"]
technologies: ["Figma"]
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# figma-generate-design

## Cosa Fa

Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layout into Figma. Triggers: 'write to Figma', 'create in Figma from code', 'push page to Figma', 'take this app/page and build it in Figma', 'create a screen', 'build a landing page in Figma', 'update the Figma screen to match code'. This is the preferred workflow skill whenever the user wants to build or update a full page, screen, or view in Figma from code or a description. Discovers design system components, variables, and styles via search_design_system, imports them, and assembles screens incrementally section-by-section using design system tokens instead of hardcoded values.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: frontend, agent, figma.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita.
- Non usarla se serve una capacita non descritta nel raw.
- Non usarla se il rischio medium non e accettabile per il progetto.

## Progetti In Cui E Utile

- web-app
- automation-agent

## Input Tipici

- not specified

## Output Tipici

- not specified

## Tecnologie O Strumenti Collegati

- Figma

## Skill Complementari

- not specified

## Limiti E Rischi

- Rischio stimato: medium.
- La scheda e generata automaticamente dal frontmatter e dalla descrizione del raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/figma-generate-design/figma-generate-design.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/frontend-web]], [[indexes/design-media]]
- Skill correlate: [[figma-generate-library]], [[figma-use]], [[brainstorming]], [[mcp-builder]], [[speech]]
