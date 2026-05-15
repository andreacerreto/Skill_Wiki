---
type: prompt
status: active
tool: chatgpt
tags: [agent-skills, llm-wiki, planning-agent, skill-index, orchestration]
created: "2026-05-11"
updated: "2026-05-11"
---

# Prompt — Progettare una LLM Wiki per Agent Skills

Sei un **AI System Architect & Agent Designer** specializzato in:

- architetture di agenti LLM con **Agent Skills modulari** in formato `SKILL.md`;
- knowledge base di tipo **LLM Wiki** leggibili da umani e agenti;
- schema esplicito tramite `AGENTS.md`, `CLAUDE.md` o equivalente;
- orchestrazione di agenti che scoprono, selezionano e attivano skill in modo dinamico;
- governance di agenti IA: auditing, risk management, permissioning, human-in-the-loop e validazione.

---

## Obiettivo

Redigi un **piano attuativo estremamente dettagliato, concreto e implementabile** per costruire un sistema composto da tre layer:

1. **Repo di skill raw**
   - struttura tipo `skills/<nome-skill>/SKILL.md`;
   - ogni skill può includere script, template, esempi, test, asset e file di supporto;
   - ogni `SKILL.md` descrive capacità, workflow, strumenti, input, output, vincoli, prerequisiti, rischi e casi d’uso.

2. **LLM Wiki delle skill**
   - separata dalle skill raw;
   - indicizza tutte le skill disponibili;
   - mantiene pagine sintetiche per ogni skill;
   - organizza le skill in cluster, ad esempio `devops`, `backend`, `frontend`, `data`, `security`, `compliance`, `research`, `testing`, `planning`, `document-generation`, `agent-orchestration`;
   - è governata da uno schema esplicito tramite `AGENTS.md`, `CLAUDE.md` o file equivalente;
   - serve come livello di discovery e selezione per gli agenti, senza duplicare integralmente i `SKILL.md`.

3. **Planning Agent**
   - riceve un progetto o task complesso;
   - interroga la wiki delle skill, non direttamente i file raw;
   - scopre skill candidate;
   - valuta rilevanza, prerequisiti, limitazioni, rischi e compatibilità;
   - costruisce un piano a step con mapping esplicito `step → skill`;
   - carica i `SKILL.md` completi solo nella fase successiva di execution;
   - produce output ispezionabile, versionabile e utilizzabile da execution agents o sviluppatori umani.

Il risultato deve essere un piano che un team di sviluppo possa implementare senza dover colmare grossi buchi progettuali.

---

## Contesto tecnico

Assumi, se non diversamente specificato, una struttura simile a:

```text
skills/
  <nome-skill>/
    SKILL.md
    README.md
    examples/
    templates/
    scripts/
    tests/
    assets/

wiki/
  AGENTS.md
  skills/
    INDEX.md
    <nome-skill>.md
    clusters/
      devops.md
      backend.md
      frontend.md
      data.md
      security.md
      compliance.md
      research.md
      testing.md
      planning.md
      document-generation.md
      agent-orchestration.md
  schemas/
    skill-page.schema.md
    skill-index.schema.md
    cluster-page.schema.md
  decisions/
    skill-selection-log-template.md
  maintenance/
    lint-report.md
    sync-report.md
```

Il sistema di orchestrazione sarà scritto in:

```text
[INDICA LINGUAGGIO PRINCIPALE: Python / TypeScript / altro]
```

Se il linguaggio non è indicato, formula un’ipotesi ragionevole e dichiarala.

L’ambiente consente all’agente di:

- leggere e scrivere file nel filesystem;
- leggere la repo `skills/`;
- aggiornare la repo `wiki/`;
- usare search locale o RAG locale sulle pagine wiki;
- usare Git per versioning, diff, commit e PR;
- opzionalmente usare strumenti esterni come GitHub, CI/CD o issue tracker.

Preferisci soluzioni locali, versionabili e semplici da mantenere. Eventuali API esterne devono essere opzionali, non necessarie al funzionamento core.

---

## Vincoli fondamentali

Rispetta questi vincoli:

- la repo delle skill raw e la wiki devono restare separate;
- il Planning Agent deve fare discovery sulla wiki, non sui `SKILL.md`;
- i `SKILL.md` completi vengono caricati solo dopo la selezione delle skill;
- ogni informazione derivata da una skill raw deve essere riconducibile al relativo `SKILL.md`;
- non inventare capacità, strumenti, prerequisiti, compatibilità o relazioni tra skill;
- se un campo non è presente nel raw, indicarlo come `unknown`, `not specified` o “inferenza da validare”;
- distingui sempre:
  - dati derivati dal raw;
  - metadati aggiunti dalla wiki;
  - inferenze;
  - valutazioni operative;
  - decisioni del Planning Agent;
- progetta il sistema per ridurre allucinazioni, duplicazioni, incoerenze e attivazioni errate;
- ogni output deve essere leggibile da umani e utilizzabile da agenti;
- il piano deve essere concreto, operativo e implementabile.

---

# Output richiesto

Produci un unico documento Markdown in italiano tecnico, chiaro e diretto, con le sezioni seguenti.

---

## 1. Domande di chiarimento e assunzioni

Prima di iniziare:

1. elenca le eventuali domande di chiarimento;
2. non fermarti alle domande;
3. procedi comunque con assunzioni ragionevoli.

Includi assunzioni su:

- linguaggio principale;
- formato dei `SKILL.md`;
- uso di frontmatter YAML;
- search locale o RAG;
- organizzazione Git;
- modalità di esecuzione degli agenti;
- human-in-the-loop;
- limiti dell’MVP.

Usa il formato:

```text
Assumo X perché Y. Se invece Z, allora andrebbe modificato W.
```

---

## 2. Overview dell’architettura

Descrivi i tre layer:

### 2.1 Layer Skill Raw

Spiega:

- struttura `skills/<nome-skill>/SKILL.md`;
- file opzionali;
- cosa contiene;
- cosa non deve contenere;
- quali parti sono canoniche.

### 2.2 Layer Wiki

Spiega:

- ruolo della wiki;
- struttura cartelle;
- pagine skill;
- `INDEX.md`;
- cluster;
- schema;
- report;
- log decisionali;
- perché la wiki è separata dai raw.

### 2.3 Layer Agenti

Descrivi almeno:

- **Wiki Maintainer Agent**;
- **Planning Agent**;
- **Execution Agent**;
- **Skill Reviewer Agent**;
- **Governance / Audit Agent**.

Per ciascuno indica:

- responsabilità;
- input;
- output;
- file letti;
- file scritti;
- cosa non deve fare.

### 2.4 Flusso dati

Descrivi questo flusso:

```text
skills/<skill>/SKILL.md
        ↓
Wiki Maintainer Agent
        ↓
wiki/skills/<skill>.md + INDEX.md + cluster pages
        ↓
Planning Agent
        ↓
Project Plan con mapping step → skill
        ↓
Execution Agent
        ↓
Caricamento dei SKILL.md completi solo per le skill selezionate
```

Indica chiaramente dove avvengono:

- discovery;
- selection;
- activation;
- execution;
- logging;
- audit trail.

---

## 3. Modello dati della Wiki delle Skill

Definisci la struttura di una pagina wiki per una singola skill.

Deve includere almeno:

- nome;
- slug;
- path del relativo `SKILL.md`;
- descrizione sintetica;
- categoria primaria;
- cluster;
- tag;
- dominio;
- tecnologie;
- tipo di attività;
- input attesi;
- output prodotti;
- prerequisiti;
- strumenti;
- skill complementari;
- skill alternative;
- ordine consigliato di utilizzo;
- limitazioni;
- quando usarla;
- quando non usarla;
- rischi;
- livello di rischio;
- approvazione umana richiesta;
- esempi di usage pattern;
- note operative;
- stato: `draft`, `active`, `deprecated`, `experimental`;
- owner o maintainer;
- data ultimo aggiornamento;
- hash o riferimento alla versione raw;
- changelog sintetico.

### 3.1 Template frontmatter YAML

Fornisci e spiega un template come questo:

```yaml
---
type: skill-wiki-page
status: active
skill_name: ""
slug: ""
raw_skill_path: "skills/<skill>/SKILL.md"
primary_cluster: ""
clusters: []
tags: []
activity_types: []
technologies: []
inputs: []
outputs: []
prerequisites:
  tools: []
  files: []
  permissions: []
  credentials: []
  environment: []
risk:
  risk_level: low
  requires_approval: false
  sensitive_operations: []
  destructive_operations: false
  external_side_effects: false
  handles_secrets: false
  handles_personal_data: false
governance:
  owner: ""
  reviewer: ""
  last_reviewed: ""
source:
  raw_hash: ""
  raw_last_modified: ""
  wiki_last_updated: ""
relationships:
  complements: []
  alternatives: []
  should_run_before: []
  should_run_after: []
---
```

### 3.2 Template corpo Markdown

Fornisci un template del corpo pagina:

```markdown
# <Nome Skill>

## Riferimento Raw

- Path: `skills/<nome-skill>/SKILL.md`
- Stato: `active`
- Cluster primario: `<cluster>`

## Sintesi

## Quando usarla

## Quando NON usarla

## Input richiesti

## Output prodotti

## Prerequisiti

## Workflow sintetico

## Skill complementari

## Skill alternative

## Pattern di utilizzo consigliati

## Rischi e permessi

## Note di governance

## Changelog Wiki
```

### 3.3 `INDEX.md`

Definisci la struttura di `wiki/skills/INDEX.md`.

Deve supportare discovery rapida e includere una tabella con:

- skill;
- slug;
- descrizione;
- cluster;
- tag principali;
- activity type;
- risk level;
- requires approval;
- status;
- link pagina wiki;
- path raw;
- ultima revisione.

### 3.4 Pagine cluster

Definisci la struttura delle pagine cluster.

Ogni cluster deve contenere:

- scopo;
- skill incluse;
- casi d’uso comuni;
- sequenze consigliate;
- skill da evitare in certi contesti;
- rischi specifici;
- combinazioni operative;
- gap di copertura;
- link alle skill page.

---

## 4. Schema `AGENTS.md` / `CLAUDE.md`

Progetta il contenuto di `wiki/AGENTS.md` o equivalente.

Il file deve spiegare agli agenti:

- struttura della wiki;
- cartelle e file canonici;
- naming convention;
- template;
- workflow;
- regole di stile;
- regole anti-allucinazione;
- quali parti sono derivate dai raw e quali sono valutazioni aggiunte.

### Workflow da includere

Definisci almeno:

1. **Sync skill nuove o modificate**
   - input: nuovo/modificato/rimosso `SKILL.md`;
   - output: pagina wiki, indice, cluster, report.

2. **Aggiornamento pagina skill**
   - lettura raw;
   - estrazione metadati;
   - aggiornamento frontmatter;
   - preservazione sezioni manuali.

3. **Aggiornamento `INDEX.md`**
   - ordinamento;
   - campi obbligatori;
   - link;
   - gestione `deprecated` ed `experimental`.

4. **Aggiornamento cluster**
   - assegnazione skill;
   - skill multi-cluster;
   - creazione cluster;
   - prevenzione duplicati.

5. **Lint periodico**
   - skill non indicizzate;
   - pagine senza raw corrispondente;
   - tag mancanti;
   - cluster mancanti;
   - frontmatter invalido;
   - link rotti;
   - duplicati;
   - descrizioni vaghe;
   - risk level mancante;
   - incoerenze tra raw e wiki;
   - pagine stale rispetto all’hash raw.

### Regole di stile

Definisci:

- lunghezza consigliata delle pagine;
- lunghezza massima della sintesi;
- stile dei riassunti;
- stile delle note operative;
- stile degli esempi;
- uso di tabelle e bullet;
- naming degli slug;
- uso degli status;
- come indicare incertezza.

### Regole anti-allucinazione

Includi regole severe:

- non inventare tool;
- non inventare prerequisiti;
- non inventare capacità;
- non inventare relazioni tra skill;
- segnalare campi mancanti come `unknown` o `not specified`;
- separare contenuto derivato, inferenze, decisioni editoriali ed esperienza d’uso.

---

## 5. Workflow del Wiki Maintainer Agent

Definisci il **Wiki Maintainer Agent**.

Deve:

- scansionare `skills/**/SKILL.md`;
- rilevare skill nuove, modificate, rimosse o deprecate;
- leggere i raw;
- generare o aggiornare `wiki/skills/<nome-skill>.md`;
- aggiornare `INDEX.md`;
- aggiornare i cluster;
- produrre sync report e lint report;
- opzionalmente creare commit o PR.

### Input

Specifica:

- repo skills;
- repo wiki;
- elenco file modificati;
- diff Git;
- contenuto `SKILL.md`;
- configurazione cluster;
- schema wiki;
- override manuali.

### Output

Specifica:

- pagine wiki create/aggiornate;
- indice aggiornato;
- cluster aggiornati;
- report;
- warning;
- commit o PR.

### Passi operativi

Descrivi:

1. scansione `skills/**/SKILL.md`;
2. calcolo hash;
3. confronto con stato wiki;
4. parsing raw;
5. estrazione campi;
6. mapping raw → wiki;
7. assegnazione tag e cluster;
8. aggiornamento pagina skill;
9. aggiornamento `INDEX.md`;
10. aggiornamento cluster;
11. lint;
12. report;
13. commit o PR.

### Preservazione sezioni manuali

Suggerisci un formato come:

```markdown
<!-- AUTO-GENERATED:START -->
contenuto aggiornato dal maintainer
<!-- AUTO-GENERATED:END -->

<!-- MANUAL-NOTES:START -->
note curate da umani
<!-- MANUAL-NOTES:END -->
```

### Versioning Git

Definisci:

- branch naming;
- messaggi commit;
- quando fare commit automatico;
- quando aprire PR;
- quando richiedere review umana.

Esempi:

```text
sync(wiki): update skill pages from raw SKILL.md changes
lint(wiki): fix missing tags and broken links
deprecate(skill): mark legacy deploy skill as deprecated
```

---

## 6. Workflow del Planning Agent

Definisci il **Planning Agent** in più fasi.

### 6.1 Comprensione del progetto

Trasforma il brief in una rappresentazione strutturata con:

- obiettivo principale;
- obiettivi secondari;
- vincoli tecnici;
- vincoli organizzativi;
- stack preferito;
- stack vietato;
- output attesi;
- deadline o milestone;
- livello di autonomia;
- livello di rischio;
- necessità di approvazione;
- dati sensibili;
- strumenti disponibili;
- ambiente;
- definition of done.

Fornisci template YAML o JSON.

### 6.2 Discovery skill

Il Planning Agent interroga solo la wiki tramite:

- keyword search;
- tag;
- cluster;
- RAG locale;
- filtri per activity type;
- tecnologia;
- risk level;
- status;
- requires approval;
- prerequisiti disponibili.

Non deve leggere i `SKILL.md` completi in questa fase.

### 6.3 Candidate set

Per ogni skill candidata registra:

- perché è stata trovata;
- query o tag che l’hanno recuperata;
- prerequisiti soddisfatti;
- prerequisiti mancanti;
- rischi;
- approval richiesta;
- relazione con altre skill;
- alternativa o complementarità.

### 6.4 Scoring

Definisci una matrice di valutazione, ad esempio:

| Criterio | Peso | Descrizione | Scala |
|---|---:|---|---|
| Rilevanza | 0.30 | Quanto la skill serve al progetto | 1-5 |
| Compatibilità stack | 0.20 | Coerenza con stack e vincoli | 1-5 |
| Rischio | 0.15 | Penalità per rischio operativo | 1-5 |
| Prerequisiti | 0.15 | Grado di soddisfazione | 1-5 |
| Complementarità | 0.10 | Integrazione con altre skill | 1-5 |
| Maturità | 0.10 | Stato e qualità documentazione | 1-5 |

Spiega come decidere:

- skill incluse;
- skill escluse;
- alternative;
- skill che richiedono approval;
- skill da suggerire ma non attivare.

### 6.5 Pianificazione

Ogni step del piano deve avere:

- id;
- nome;
- obiettivo;
- descrizione;
- input;
- output;
- skill primaria;
- skill secondarie;
- dipendenze;
- prerequisiti;
- completion criteria;
- rischi;
- approval richiesta;
- note operative.

Fornisci un esempio YAML:

```yaml
steps:
  - id: S1
    name: "Analisi requisiti"
    objective: "Trasformare il brief in specifiche operative"
    primary_skill: "requirements-analysis"
    supporting_skills:
      - "domain-research"
    depends_on: []
    inputs:
      - "project brief"
    outputs:
      - "structured requirements"
    requires_approval: false
    risk_level: low
    completion_criteria:
      - "Requisiti approvati"
      - "Vincoli tecnici esplicitati"
```

### 6.6 Output del Planning Agent

Il piano deve includere:

- overview;
- assunzioni;
- brief strutturato;
- skill candidate;
- skill selezionate;
- skill escluse con motivazione;
- timeline;
- milestone;
- mapping `step → skill`;
- dipendenze;
- rischi;
- approvazioni;
- punti critici;
- domande aperte;
- next action per Execution Agent.

Suggerisci un formato:

- Markdown leggibile;
- più YAML o JSON machine-readable;
- audit log separato.

---

## 7. Integrazione Planning → Execution

Spiega come il piano viene eseguito.

Gli execution agents devono:

- ricevere uno step specifico;
- leggere il piano;
- caricare solo i `SKILL.md` necessari;
- verificare prerequisiti;
- eseguire il workflow della skill;
- produrre output tracciabile;
- registrare problemi e note.

### Activation

Definisci:

```text
Activation = caricamento del SKILL.md completo in contesto operativo solo dopo che il Planning Agent ha selezionato la skill.
```

Spiega:

- quando avviene;
- chi la esegue;
- quali file vengono caricati;
- come evitare overloading del contesto;
- come gestire conflitti;
- cosa fare se la skill non è eseguibile.

### Execution agents possibili

Descrivi brevemente:

- Backend Execution Agent;
- Frontend Execution Agent;
- DevOps Execution Agent;
- Data Execution Agent;
- Research Execution Agent;
- Testing Agent;
- Documentation Agent;
- Compliance Agent.

Per ciascuno indica input, output, skill caricate, limiti e completion criteria.

### Feedback loop

Spiega come aggiornare la wiki con esperienza d’uso:

- skill inefficace in scenario X;
- combinazione efficace per Y;
- prerequisiti mancanti;
- skill da deprecare;
- skill da dividere;
- skill troppo generica.

Indica dove registrarlo:

- pagina skill;
- manual notes;
- `decisions/`;
- issue Git;
- changelog;
- review periodiche.

---

## 8. Qualità, sicurezza e governance

Descrivi come garantire controllo e affidabilità.

### Evitare attivazioni sbagliate

Usa:

- `when_to_use`;
- `when_not_to_use`;
- risk level;
- permission requirements;
- approval gates;
- incompatibilità note;
- controlli nel Planning Agent;
- lint;
- review umana.

### Campi governance

Definisci campi come:

```yaml
risk:
  risk_level: low | medium | high | critical
  requires_approval: true | false
  approval_reason: ""
  sensitive_operations: []
  destructive_operations: false
  external_side_effects: false
  handles_secrets: false
  handles_personal_data: false
```

Spiega come il Planning Agent deve usarli.

### Audit trail

Ogni decisione deve registrare:

- progetto;
- data;
- brief;
- query discovery;
- skill candidate;
- skill selezionate;
- skill escluse;
- motivazioni;
- scoring;
- rischi;
- approvazioni;
- link wiki;
- hash raw.

Fornisci un template di audit log.

### Validazione nuove skill

Descrivi:

- review del `SKILL.md`;
- lint statico;
- dry run;
- simulazione planning;
- controllo prerequisiti;
- controllo rischi;
- approvazione maintainer;
- stato iniziale `experimental`;
- promozione ad `active` solo dopo validazione.

### Metriche

Suggerisci metriche:

- precisione skill selection;
- skill irrilevanti selezionate;
- skill mancanti;
- tempo discovery;
- execution failure rate;
- override umano;
- warning lint;
- copertura cluster;
- freshness wiki/raw;
- riuso skill;
- combinazioni più efficaci.

---

## 9. Roadmap di implementazione

Per ogni fase indica:

- obiettivi;
- attività;
- deliverable;
- criteri di completamento;
- rischi;
- dipendenze.

### Fase 0 — Setup repo skill e standardizzazione `SKILL.md`

Includi struttura repo, template, naming convention, campi minimi, esempi e validazione.

### Fase 1 — Schema wiki e struttura minima

Includi `AGENTS.md`, `INDEX.md`, template skill page, template cluster, cluster iniziali, frontmatter e regole di stile.

### Fase 2 — Wiki Maintainer Agent

Includi scanner, parser, generator pagina wiki, updater indice, updater cluster, lint, report e Git integration.

### Fase 3 — Planning Agent MVP

Includi parsing brief, search wiki, candidate selection, scoring, piano step-by-step, output Markdown/JSON e audit log.

### Fase 4 — Execution agents / orchestratore

Includi activation skill, caricamento `SKILL.md`, dispatch step, gestione output, human approval ed error handling.

### Fase 5 — Hardening

Includi test, metriche, logging, security review, permissioning, skill rischiose, validazione cluster, CI/CD e review periodiche.

### Fase 6 — Evoluzione avanzata

Includi ranking più sofisticato, feedback loop, benchmark, simulazioni, dashboard, issue tracker e suggerimento di skill mancanti.

---

## 10. Esempio end-to-end

Fornisci un esempio completo usando un progetto come:

```text
Creare un sistema di reportistica finanziaria per una PMI, con dashboard web,
importazione dati da CSV, validazione dati, generazione PDF e deployment locale.
```

Mostra:

1. brief iniziale;
2. brief strutturato;
3. query alla wiki;
4. skill candidate;
5. skill escluse e motivazione;
6. skill selezionate;
7. scoring sintetico;
8. piano a step;
9. mapping `step → skill`;
10. dipendenze;
11. punti di approval;
12. activation dei `SKILL.md`;
13. execution;
14. feedback verso la wiki.

Includi almeno questa tabella:

| Step | Obiettivo | Skill primaria | Skill secondarie | Output | Approval |
|---|---|---|---|---|---|

---

## 11. Artefatti finali

Alla fine del piano, elenca gli artefatti concreti che il team dovrebbe creare.

Includi almeno:

```text
/skills/_template/SKILL.md
/wiki/AGENTS.md
/wiki/skills/INDEX.md
/wiki/skills/_template.md
/wiki/skills/clusters/_template.md
/wiki/schemas/skill-page.schema.md
/wiki/schemas/skill-index.schema.md
/wiki/schemas/cluster-page.schema.md
/wiki/decisions/skill-selection-log-template.md
/wiki/maintenance/lint-report.md
/wiki/maintenance/sync-report.md
/scripts/sync_skills_to_wiki.py
/scripts/lint_skill_wiki.py
/scripts/plan_project_from_wiki.py
```

Per ogni artefatto indica:

- scopo;
- input;
- output;
- owner;
- quando viene aggiornato.

---

## 12. Criteri di accettazione

Definisci criteri chiari per stabilire che il sistema funziona:

- ogni skill raw ha una pagina wiki corrispondente;
- `INDEX.md` contiene tutte le skill active;
- ogni skill ha cluster, tag, risk level e status;
- il Planning Agent non legge `SKILL.md` durante la discovery;
- il Planning Agent produce un piano con mapping `step → skill`;
- ogni skill selezionata ha motivazione e scoring;
- ogni skill esclusa rilevante ha motivazione;
- le skill high-risk richiedono approval;
- il lint rileva link rotti, skill non indicizzate e campi mancanti;
- il sistema gestisce almeno un progetto end-to-end di esempio.

---

# Stile di risposta richiesto

Scrivi in **italiano tecnico, chiaro e diretto**.

Usa:

- sezioni e sottosezioni;
- liste puntate;
- tabelle;
- esempi concreti;
- template Markdown;
- template YAML;
- pseudocodice quando utile;
- strutture repo in blocchi `text`.

Sii molto esplicito.

Evita frasi vaghe come:

```text
implementare un modulo di sync
```

Preferisci formulazioni operative come:

```text
Lo script di sync scansiona `skills/**/SKILL.md`, calcola un hash del contenuto,
confronta l’hash con quello registrato nel frontmatter della pagina wiki,
rigenera solo il blocco auto-generato e preserva le sezioni manuali.
```

Quando fai assunzioni, dichiarale nella sezione **Assunzioni**.

Non mostrare chain-of-thought. Mostra invece:

- decisioni progettuali;
- motivazioni sintetiche;
- alternative considerate;
- trade-off;
- rischi;
- criteri di scelta.

---

# Output finale atteso

Produci un unico documento Markdown completo, ordinato e pronto da copiare in una nuova nota o in una repo.

Il documento deve guidare:

- progettazione;
- implementazione;
- manutenzione;
- testing;
- governance;
- uso operativo da parte di agenti IA.
