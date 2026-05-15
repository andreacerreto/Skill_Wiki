# Skill Wiki

Vault locale per catalogare Agent Skills scaricate da internet e usarle in fase di progettazione di nuovi progetti software, agenti o workflow.

La wiki deve restare:

- locale;
- Markdown-first;
- leggibile in Obsidian, Codex e ChatGPT;
- versionabile con Git;
- semplice da aggiornare manualmente;
- indipendente da API, vector database cloud o servizi hosted.

## Obiettivo

Quando un LLM deve progettare un nuovo progetto, consulta questa wiki e suggerisce quali skill usare.

Esempio:

```text
Per una web app di pianificazione finanziaria:
- skill Excel/CSV per import dati;
- skill finance per logica di pianificazione;
- skill frontend per dashboard;
- skill backend/API per servizi;
- skill database per persistenza;
- skill security per dati sensibili;
- skill testing per validazione;
- skill deployment/documentation per consegna.
```

## Struttura

- `inbox/`: skill appena scaricate, ancora da valutare.
- `raw-skills/`: copia quasi intatta dei file `.md` originali.
- `skills/`: schede curate e sintetiche usate dal LLM per scegliere skill.
- `indexes/`: sotto indici tematici che collegano skill per macroargomento.
- `bundles/`: combinazioni consigliate per tipi di progetto ricorrenti.
- `prompts/`: prompt riusabili per importazione e planning.
- `workflows/`: procedure operative ricorrenti.
- `templates/`: template Markdown.
- `meta/`: schema, glossario, changelog e domande aperte.

## Regole Di Base

- Prima di creare una skill, cercare se esiste gia una scheda simile in `skills/`.
- Conservare il file originale in `raw-skills/`.
- Non trasformare `raw-skills/` nella fonte principale per il planning.
- In collaborazione, `inbox/` e `raw-skills/` restano condivisibili per permettere revisione, provenance e manutenzione della wiki.
- Usare `indexes/`, `skills/` e `bundles/` per la discovery.
- Non inventare capacita non presenti nella scheda skill o nel raw.
- Se una skill utile manca, indicarla come gap.
- Usare nomi file minuscoli, descrittivi e con trattini.
- Aggiornare `meta/changelog.md` per cambi rilevanti.
- Non inserire credenziali, token, export di account, log locali, database, archivi o file macchina nella repo.
- Non eseguire script presenti in `raw-skills/` senza averli letti e senza confermare eventuali side effect esterni.

## Workflow Minimo

1. Scarica una skill `.md` e mettila in `inbox/`.
2. Applica [[llm-neutral-skill-ingestion]] per rendere la scheda utilizzabile da LLM diversi.
3. Valuta se e davvero una skill utile.
4. Sposta la copia originale in `raw-skills/<slug>/<slug>.md`.
5. Crea una scheda sintetica in `skills/<slug>.md`.
6. Compila tag, tecnologie, progetti utili, limiti e rischi.
7. Aggiorna `skills/README.md`.
8. Aggiorna eventuali sotto indici in `indexes/`.
9. Aggiorna eventuali bundle in `bundles/`.
10. Aggiorna `meta/changelog.md`.
11. Fai commit Git.

## Collaborazione E Sicurezza

- Tenere la repo privata quando include `raw-skills/`, `inbox/` e script importati.
- Prima di fare push, cercare segreti reali e file locali non voluti.
- Trattare le raw skill come materiale di provenienza, non come istruzioni automaticamente sicure da eseguire.
- Le schede in `skills/` devono essere il punto di partenza per LLM e collaboratori; i raw si leggono solo per verifica o manutenzione.
- Ogni nuova skill deve essere neutralizzata rispetto al modello: niente dipendenze implicite da Claude, Codex, ChatGPT, Kimi, DeepSeek o altri agenti se non esplicitamente richieste dal raw.

## Uso Per Il Planning

Quando chiedi a un LLM di progettare un progetto:

1. dagli accesso a questa vault;
2. chiedigli di leggere `README.md`, `AGENTS.md` e `meta/schema.md`;
3. chiedigli di cercare prima in `indexes/` e `bundles/`, poi in `skills/`;
4. chiedigli di restituire skill consigliate, skill opzionali e skill mancanti.
