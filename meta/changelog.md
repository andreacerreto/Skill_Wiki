---
type: changelog
status: active
tags: [changelog]
created: "2026-05-11"
updated: "2026-05-11"
---

# Changelog

## 2026-05-11

- Creata struttura iniziale della Skill Wiki.
- Aggiunti template per skill e bundle.
- Aggiunti bundle iniziali: web app, finance app, data dashboard, automation agent, document generation.
- Aggiunti prompt per planning e importazione skill.
- Aggiunti workflow di ingestion e manutenzione.

## 2026-05-11 - Import batch skill

- Importate 42 cartelle skill da inbox/ a raw-skills/.
- Create 42 schede sintetiche in skills/.
- Aggiornato skills/README.md come indice consultabile dal Planning Agent.
- Esclusa la cartella .system/ per evitare duplicati di skill gia presenti al livello principale.
## 2026-05-11 - Policy inbox/esaminate

- Registrata la policy: dopo un import riuscito, le cartelle sorgente vengono spostate da inbox/ a inbox/esaminate/.
- Aggiunto inbox/esaminate/README.md come promemoria operativo tracciato.
- Aggiornati workflow, prompt e schema della vault per rendere il passaggio automatico nei prossimi import.
## 2026-05-11 - Import skill operative da inbox

- Importate 14 cartelle skill operative da inbox/ a raw-skills/.
- Create 14 schede sintetiche in skills/: brainstorming, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills.
- Rigenerato skills/README.md con le nuove righe e i tag di discovery.
- Spostate le cartelle sorgente importate in inbox/esaminate/.
- Bundle non modificati: le nuove skill sono scopribili tramite tag planning, workflow, testing, git e agent-orchestration.