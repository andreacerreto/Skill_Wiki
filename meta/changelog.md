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

## 2026-05-11 - Manutenzione mirata wiki

- Verificata coerenza tra schede skill, indice e raw skill.
- Corretto un esempio di link Obsidian nell'indice per evitare un backlink verso una skill inesistente.
- Registrata una domanda aperta sulla normalizzazione dei tag usati dai bundle.

## 2026-05-11 - Ingestion nuove skill da inbox

- Importate 38 nuove cartelle skill da inbox/ a raw-skills/.
- Create 38 schede sintetiche in skills/ e rigenerato skills/README.md con 94 righe totali.
- Archiviati 9 duplicati gia presenti nella wiki in inbox/esaminate/ con suffisso duplicate-20260511.
- Archiviato template-skill come placeholder non operativo.
- Lasciata in inbox/ la collezione annidata composio-skills per una ingestion dedicata.

## 2026-05-12 - Connessioni e sotto indici tematici

- Aggiunta la cartella indexes/ con 11 sotto indici per macroargomenti.
- Aggiunta una sezione Connessioni alle 94 schede skill, con link a indici tematici e skill correlate.
- Aggiornati README.md, meta/schema.md e skills/README.md per includere indexes/ nel workflow di discovery.
- Portate a zero le schede skill senza wikilink interni.

## 2026-05-12 - Rinomina raw skill e tag macro

- Rinominati i 94 file raw attivi da SKILL.md a raw-skills/<slug>/<slug>.md.
- Aggiornati i riferimenti raw_file e Fonte nelle schede skill curate.
- Aggiunti tag macro alle schede skill in base agli indici tematici collegati.
- Rinominati i 941 file SKILL.md rimasti in inbox/ usando il nome della cartella contenitore.
- Aggiornati template, workflow e prompt di ingestion per il nuovo schema di naming raw.

## 2026-05-12 - Ingestion composio-skills

- Eliminata la cartella inbox/esaminate/ con skill gia importate o archiviate.
- Importate 832 skill dalla collezione inbox/composio-skills/ in raw-skills/ e skills/.
- Create schede curate con skill_kind composio-automation, tag macro e collegamenti agli indici tematici.
- Rigenerati skills/README.md e indexes/ sui 926 record skill totali.
- Verificati raw_file, conteggi e collegamenti interni dopo l'import.

## 2026-05-15 - Collaborazione e skill LLM-neutral

- Confermata la scelta di condividere anche `inbox/` e `raw-skills/` per collaborazione, provenance e manutenzione.
- Aggiornato `.gitignore` per escludere segreti e artefatti locali senza nascondere inbox e raw skill.
- Aggiunta la skill [[llm-neutral-skill-ingestion]] come controllo base del processo di ingestion.
- Aggiornati workflow, prompt, README e indice skill per richiedere schede model-neutral utilizzabili da piu LLM.
