---
type: skill
status: active
name: "figma-use"
slug: "figma-use"
source_url: "not specified"
raw_file: "raw-skills/figma-use/figma-use.md"
tags: [agent, design, figma, frontend]
domains: ["agent", "figma"]
project_types: ["automation-agent"]
technologies: ["Figma"]
skill_kind: "agent-skill"
risk: medium
created: "2026-05-11"
updated: "2026-05-12"
---

# figma-use

## Cosa Fa

**MANDATORY prerequisite** Ã¢â‚¬â€ you MUST invoke this skill BEFORE every `use_figma` tool call. NEVER call `use_figma` directly without loading this skill first. Skipping it causes common, hard-to-debug failures. Trigger whenever the user wants to perform a write action or a unique read action that requires JavaScript execution in the Figma file context Ã¢â‚¬â€ e.g. create/edit/delete nodes, set up variables or tokens, build components and variants, modify auto-layout or fills, bind variables to properties, or inspect file structure programmatically.

## Quando Usarla

- Usarla quando il progetto richiede la capacita descritta nel file raw originale.
- Usarla quando nel brief compaiono tag o tecnologie compatibili: agent, figma.

## Quando Non Usarla

- Non usarla se il progetto non richiede questa capacita.
- Non usarla se serve una capacita non descritta nel raw.
- Non usarla se il rischio medium non e accettabile per il progetto.

## Progetti In Cui E Utile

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

- File raw: raw-skills/figma-use/figma-use.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/frontend-web]], [[indexes/design-media]]
- Skill correlate: [[figma-generate-design]], [[figma-generate-library]], [[brainstorming]], [[mcp-builder]], [[speech]]
