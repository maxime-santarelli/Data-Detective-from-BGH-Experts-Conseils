# Data Detective

Défi de BGH Experts & Conseils pour la Nuit de l’Info 2026. Data Detective explique le compteur d’archives de [MÉMORIA](https://github.com/maxime-santarelli/Defi-de-la-Nuit-de-l-info-2026), simule une incohérence et conserve le choix motivé du visiteur.

- [Ouvrir Data Detective seul](https://mastr00.github.io/nuit-info-2026-pages/data-detective/)
- [Ouvrir les archives de MÉMORIA](https://maxime-santarelli.github.io/Defi-de-la-Nuit-de-l-info-2026/memoria/#chronologie)

## Rejouer le cas depuis le musée

1. Dans **Archives**, sélectionner **Au-delà du ciel** et cliquer sur **Vérifier le compteur**. Les quatre lignes du catalogue expliquent le résultat **4 archives sur 17**.
2. Cliquer sur **Rejouer le cas**, puis **Simuler un doublon**. Les lignes 1 et 5 ont les mêmes champs. La copie contient **5 archives** et l’estimation après suppression du doublon est de **4**.
3. Cliquer sur **Examiner l’anomalie**, saisir le motif, puis **Accepter la correction** ou **Laisser à vérifier**. Le journal conserve la décision, le motif et les compteurs. Une acceptation ramène la copie à 4. Une mise en attente la laisse à 5.

**Restaurer le résultat initial** permet de rejouer le cas. Dans la démo autonome, cliquer sur **Vérifier ce résultat**. Le catalogue complet contient **17 archives**. La simulation affiche **18 archives**, avec un retour estimé à **17**.

## Preuves en trois captures

**1. Résultat et sources.** Les quatre lignes du catalogue filtré expliquent le compteur.

![Source du résultat de quatre archives](docs/captures/data-detective.webp)

**2. Incohérence et estimation.** La duplication du boson de Higgs ajoute une ligne. Retirer cette ligne ramènerait le compteur à quatre.

![Les trois valeurs 4, 5 et 4 avec les numéros des lignes identiques](docs/captures/data-detective-doublon.webp)

**3. Décision enregistrée.** Le journal montre le motif de l’acceptation et les valeurs observées avant et après.

![Correction acceptée et compteur passé de cinq à quatre](docs/captures/data-detective-decision.webp)

## Données et modes d’exécution

Les cinq champs contrôlés sont l’identifiant, le titre, l’année, la salle et le type. Le compteur compte les lignes retenues par les filtres. Un doublon exact répète les cinq champs. Un identifiant partagé par des lignes différentes exige une vérification de la source.

Dans le musée en ligne, l’API Data Detective calcule et vérifie le résultat côté serveur. Les choix motivés sont enregistrés dans PostgreSQL et l’API contrôle la signature de chaque entrée du journal. Le navigateur conserve un identifiant de session pour retrouver le journal.

La démo autonome sur GitHub Pages utilise le même moteur de règles dans le navigateur, avec un journal local. Le serveur Python reste disponible pour une exécution locale avec un journal SQLite signé. Dans tous les cas, les simulations s’effectuent sur une copie du résultat.

Le dossier `data-detective/hosted/` contient le code de l’API Supabase et le schéma isolé du journal.

Lancer le serveur local depuis la racine du dépôt avec Python 3.9 ou une version ultérieure.

```sh
python data-detective/server.py
```

Ouvrir [Data Detective en local](http://127.0.0.1:8080/detective/). Le journal et sa clé sont créés dans `data-detective/private/`.

## Maintenance

| Pour modifier | Fichier |
| --- | --- |
| Règles de contrôle utilisées dans le navigateur et par l’API hébergée | [engine.js](data-detective/static/engine.js) |
| Simulation, correction et décision sur l’instantané | [workflow.js](data-detective/static/workflow.js) |
| Présentation des preuves et du journal | [report-view.js](data-detective/static/report-view.js), [journal-view.js](data-detective/static/journal-view.js) |
| Actions de l’interface et sélection du mode d’exécution | [ui.js](data-detective/static/ui.js) |
| Serveur Python de démonstration et journal local | [server.py](data-detective/server.py), [audit.py](data-detective/audit.py) |
| Fonction hébergée et schéma du journal | [data-detective/hosted](data-detective/hosted) |
| Fichiers statiques publics inclus dans la distribution | [public_files.py](data-detective/public_files.py) |

Ce dépôt contient la source du module. Pour mettre à jour le musée après une modification, suivre les [commandes de synchronisation](https://github.com/maxime-santarelli/Defi-de-la-Nuit-de-l-info-2026#maintenance).

## Construire la version Pages

Depuis la racine, fournir un nouveau dossier de sortie.

```sh
python data-detective/build_pages.py detective ../data-detective-pages
```

Le dossier obtenu est la version statique à publier depuis la racine de la branche `gh-pages`. Les commandes suivantes vérifient les règles communes et le serveur Python local.

```sh
node --test data-detective/tests/engine.test.js
cd data-detective
python -m unittest discover -s tests
```
