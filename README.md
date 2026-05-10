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
- `bundles/`: combinazioni consigliate per tipi di progetto ricorrenti.
- `prompts/`: prompt riusabili per importazione e planning.
- `workflows/`: procedure operative ricorrenti.
- `templates/`: template Markdown.
- `meta/`: schema, glossario, changelog e domande aperte.

## Regole Di Base

- Prima di creare una skill, cercare se esiste gia una scheda simile in `skills/`.
- Conservare il file originale in `raw-skills/`.
- Non trasformare `raw-skills/` nella fonte principale per il planning.
- Usare `skills/` e `bundles/` per la discovery.
- Non inventare capacita non presenti nella scheda skill o nel raw.
- Se una skill utile manca, indicarla come gap.
- Usare nomi file minuscoli, descrittivi e con trattini.
- Aggiornare `meta/changelog.md` per cambi rilevanti.

## Workflow Minimo

1. Scarica una skill `.md` e mettila in `inbox/`.
2. Valuta se e davvero una skill utile.
3. Sposta la copia originale in `raw-skills/<slug>.md`.
4. Crea una scheda sintetica in `skills/<slug>.md`.
5. Compila tag, tecnologie, progetti utili, limiti e rischi.
6. Aggiorna `skills/README.md`.
7. Aggiorna eventuali bundle in `bundles/`.
8. Aggiorna `meta/changelog.md`.
9. Fai commit Git.

## Uso Per Il Planning

Quando chiedi a un LLM di progettare un progetto:

1. dagli accesso a questa vault;
2. chiedigli di leggere `README.md`, `AGENTS.md` e `meta/schema.md`;
3. chiedigli di cercare prima in `bundles/`, poi in `skills/`;
4. chiedigli di restituire skill consigliate, skill opzionali e skill mancanti.

