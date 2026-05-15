---
type: skill
status: active
name: "using-git-worktrees"
slug: "using-git-worktrees"
source_url: "not specified"
raw_file: "raw-skills/using-git-worktrees/using-git-worktrees.md"
tags: [agent, git, isolation, workflow]
domains: ["git", "development-workflow"]
project_types: ["general"]
technologies: ["Git"]
skill_kind: "agent-skill"
risk: high
created: "2026-05-11"
updated: "2026-05-12"
---

# using-git-worktrees

## Cosa Fa

Stabilisce un workspace isolato per feature work tramite strumenti nativi o fallback `git worktree`, prima di eseguire piani di implementazione.

## Quando Usarla

- Quando si inizia lavoro feature che deve restare isolato dal workspace corrente.
- Prima di eseguire piani lunghi o rischiosi.
- Quando bisogna evitare interferenze con modifiche esistenti.

## Quando Non Usarla

- Non usarla se il repository non usa Git o non serve isolamento.
- Non usarla se creare branch/worktree non e consentito.
- Non usarla per modificare o pulire worktree senza consenso.

## Progetti In Cui E Utile

- general

## Input Tipici

- Repository Git
- nome feature o branch
- workspace corrente

## Output Tipici

- Worktree o workspace isolato
- branch dedicata
- indicazioni operative

## Tecnologie O Strumenti Collegati

- Git

## Skill Complementari

- [[executing-plans]]
- [[finishing-a-development-branch]]

## Limiti E Rischi

- Rischio stimato: high.
- La scheda e generata dall'inbox e dal raw; verificare il file raw prima dell'esecuzione.
- Non assumere capacita ulteriori rispetto al raw.

## Fonte

- File raw: raw-skills/using-git-worktrees/using-git-worktrees.md
- URL: not specified

## Connessioni

- Indici tematici: [[indexes/agent-automation]], [[indexes/planning-workflow]]
- Skill correlate: [[finishing-a-development-branch]], [[codebase-migrate]], [[create-plan]], [[deploy-pipeline]], [[executing-plans]]
