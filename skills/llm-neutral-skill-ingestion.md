---
type: skill
status: active
name: "llm-neutral-skill-ingestion"
slug: "llm-neutral-skill-ingestion"
source_url: "not specified"
raw_file: "raw-skills/llm-neutral-skill-ingestion/llm-neutral-skill-ingestion.md"
tags: [agent, documentation, ingestion, planning, skills, workflow]
domains: ["agent", "documentation"]
project_types: [automation-agent, general]
technologies: ["LLM-neutral Markdown"]
skill_kind: "wiki-maintenance"
risk: medium
created: "2026-05-15"
updated: "2026-05-15"
---

# llm-neutral-skill-ingestion

## Cosa Fa

Normalizza le skill importate in una scheda model-neutral, leggibile e utilizzabile da LLM diversi senza dipendere da terminologia, tool o runtime specifici di un solo fornitore.

## Quando Usarla

- Usarla come passaggio di base durante ogni processo di ingestion.
- Usarla quando una raw skill contiene riferimenti specifici a Codex, Claude, ChatGPT, plugin, connector, MCP server, CLI o workflow proprietari.
- Usarla per separare la capacita reale della skill dagli esempi di tool o piattaforme con cui puo essere eseguita.

## Quando Non Usarla

- Non usarla per riscrivere o cancellare il raw originale.
- Non usarla per inventare compatibilita, prerequisiti o strumenti non indicati nel raw.
- Non usarla per rendere generica una skill quando il target specifico e parte essenziale della capacita, per esempio Sentry, GitHub, Figma o Virustotal.

## Progetti In Cui E Utile

- automation-agent
- general

## Input Tipici

- File raw in `inbox/` o `raw-skills/<slug>/<slug>.md`.
- Schema della wiki in `meta/schema.md`.
- Template `templates/skill.md`.

## Output Tipici

- Scheda curata in `skills/<slug>.md` con linguaggio model-neutral.
- Distinzione tra capacita richiesta, tool opzionali, tool obbligatori, credenziali, side effect e limiti.
- Note di rischio senza assunzioni non presenti nel raw.

## Tecnologie O Strumenti Collegati

- Markdown
- Agent Skills
- LLM-neutral documentation

## Skill Complementari

- [[writing-skills]]
- [[skill-creator]]
- [[security-best-practices]]

## Limiti E Rischi

- Rischio stimato: medium, perche influenza il modo in cui altre skill vengono interpretate ed eseguite.
- Richiede controllo umano quando il raw contiene istruzioni operative ad alto rischio, credenziali o side effect esterni.
- Non sostituisce la verifica del raw: serve a produrre una scheda curata portabile, non a validare automaticamente la sicurezza della skill.

## Fonte

- File raw: `raw-skills/llm-neutral-skill-ingestion/llm-neutral-skill-ingestion.md`
- URL: not specified
