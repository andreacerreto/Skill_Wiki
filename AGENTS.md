# AGENTS.md - Skill Wiki

## Ruolo

Questa wiki e un catalogo locale di Agent Skills. Serve a scegliere quali skill usare quando si progetta un nuovo software, agente o workflow.

## Ordine Di Lettura

1. Leggi `README.md`.
2. Leggi questo `AGENTS.md`.
3. Leggi `meta/schema.md`.
4. Cerca in `bundles/` se il progetto rientra in un tipo ricorrente.
5. Cerca in `skills/` usando parole chiave, tag, tecnologie e tipo di progetto.
6. Leggi `raw-skills/` solo dopo aver scelto una skill o se serve verificare un dettaglio.

## Regole Di Consultazione

- Usa ricerca testuale prima di concludere che una skill manca.
- Cerca nei bundle per capire quali aree servono al progetto.
- Cerca nelle schede skill per trovare skill realmente presenti.
- Preferisci skill con `status: active`.
- Usa skill `needs-review` solo segnalando che richiedono controllo.
- Non usare skill `archived` salvo richiesta esplicita.
- Se manca una skill utile, indicarla come gap.

## Regole Anti-Invenzione

- Non inventare skill non presenti nella wiki.
- Non dire che una skill fa qualcosa se non e scritto nella scheda.
- Non inventare strumenti, prerequisiti, compatibilita o rischi.
- Se un campo e vuoto o assente, trattarlo come informazione non specificata.
- Separare cio che e scritto nella wiki da inferenze ragionevoli.

## Output Atteso Quando Si Pianifica Un Progetto

Restituire:

- skill consigliate;
- skill opzionali;
- skill mancanti da cercare o creare;
- motivazione sintetica per ogni skill;
- ordine consigliato di utilizzo;
- rischi o attenzioni principali;
- piano sintetico del progetto.

## Regole Di Modifica

- Preferire modifiche piccole, tracciabili e reversibili.
- Mantenere frontmatter YAML valido.
- Aggiornare `updated` quando si modifica una nota.
- Aggiornare `skills/README.md` quando si aggiunge, archivia o rinomina una skill.
- Durante ogni ingestion, applicare `skills/llm-neutral-skill-ingestion.md` prima di finalizzare la scheda curata.
- Le schede in `skills/` devono essere model-neutral e utilizzabili da LLM diversi, salvo requisiti specifici indicati nel raw.

- Dopo un import riuscito, spostare la cartella sorgente da inbox/<slug>/ a inbox/esaminate/<slug>/.
- Non eliminare raw skill senza conferma.

## Quando Chiedere Conferma

Chiedi conferma prima di:

- eliminare file;
- rinominare molte note;
- cambiare struttura cartelle;
- trasformare molte skill in `archived`;
- introdurre automazioni, script o plugin.
