# Skill Esaminate

Questa cartella contiene le cartelle skill gia processate dall'inbox.

## Regole

- Le cartelle qui dentro sono materiale sorgente gia importato.
- Non usarle per il planning: il Planning Agent deve consultare `skills/` e `bundles/`.
- La copia conservata e versionata delle skill importate vive in `raw-skills/`.
- Questa cartella serve solo come archivio locale temporaneo per capire cosa e gia stato esaminato.
- I contenuti di questa cartella non vengono tracciati da Git, tranne questo README.

## Policy Operativa

Dopo ogni import riuscito:

1. copiare o aggiornare la skill in `raw-skills/<slug>/`;
2. creare o aggiornare la scheda `skills/<slug>.md`;
3. aggiornare `skills/README.md`;
4. spostare la cartella sorgente da `inbox/<slug>/` a `inbox/esaminate/<slug>/`;
5. aggiornare `meta/changelog.md`;
6. fare commit Git dei file curati e dei raw importati.