---
type: skill-bundle
status: active
tags: [agent, automation, workflow, planning, tools]
project_type: "automation-agent"
created: "2026-05-11"
updated: "2026-05-11"
---

# Automation Agent

## Quando Usarlo

Usare questo bundle per agenti che eseguono workflow ripetibili, leggono file, chiamano tool locali, producono report o coordinano piu step.

## Skill Consigliate

| Area | Skill | Perche Serve |
|---|---|---|
| Planning | Cerca skill con tag `planning`, `agent-orchestration` | definire step e responsabilita |
| Tool Use | Cerca skill con tag `tools`, `cli`, `automation` | usare strumenti in modo coerente |
| File Processing | Cerca skill con tag `files`, `markdown`, `documents` | leggere e produrre artefatti |
| Error Handling | Cerca skill con tag `testing`, `validation` | gestire fallimenti e verifiche |
| Security | Cerca skill con tag `security`, `permissions` | evitare side effect indesiderati |
| Documentation | Cerca skill con tag `documentation` | documentare uso e limiti |

## Skill Opzionali

- Skill browser automation se l'agente deve usare siti o app web.
- Skill API integration se deve chiamare servizi esterni.

## Skill Da Evitare

- Skill con side effect esterni se l'agente non ha approval esplicita.

## Output Atteso Dal Planning Agent

- indicare workflow a step;
- separare skill core da skill opzionali;
- segnalare approval per side effect esterni.

