# Projet SNCF — Analyse de la fiabilité des TGV

## Présentation du projet

Ce projet a pour objectif d'analyser des données relatives aux TGV de la SNCF afin d'étudier leur fiabilité et d'identifier les facteurs qui influencent la qualité du service.

## Organisation du projet

Ce wiki centralise les informations utiles au travail collectif :
- Installation et exécution du projet.
- Conventions Git et workflow de développement.
- Documentation des données et des choix méthodologiques.
- Décisions techniques et résultats importants.

## Les questions du projet

| # | Question | Responsable |
|---|---|---|
| Q1 | Quelles liaisons sont les moins fiables, et la situation se dégrade-t-elle ? | Michelle |
| Q2 | Quelles gares de départ concentrent les retards, lesquelles les subissent ? | Éric |
| Q3 | Peut-on regrouper les liaisons par profil de ponctualité ? | Bachelard |
| Q4 | Quel score de fiabilité par liaison, représenté sur le réseau ? | Meryem |

## Documentation

**Démarrer**
- [Démarrage du projet](Démarrage-du-projet) : installation, configuration, lancement, tests.

**Données et analyses**
- [Données et méthodologie](Données-et-méthodologie) : une fiche par question (Q1 à Q4).
- [Décisions du projet](Décisions-du-projet) : journal des décisions et points à trancher.
- [Feuille de route — Pipeline de traitement des données](Feuille-de-route-—-Pipeline-de-traitement-des-données)
- `DATASHEET.md` (dans le dépôt) : documentation de référence du jeu de données.

**Développer**
- [Créer sa page d'analyse dans RailInsight](Créer-sa-page-d'analyse-dans-RailInsight)
- [Conventions de développement](Conventions-de-développement)
- [Workflow Git](Workflow-Git)
- [Mémo Git](Mémo-Git)
- [Bonnes pratiques : Pull Requests et Issues](Bonnes-pratiques-Pull-Requests-et-Issues)

## Principes de collaboration

1. Décomposer le travail en tâches identifiables dans les Issues GitHub.
2. Utiliser des branches dédiées pour les modifications.
3. Proposer les changements importants via des Pull Requests.
4. Vérifier les changements avant de les intégrer à la branche principale.
5. Documenter les décisions qui affectent les résultats ou la reproductibilité de l'analyse.
6. Maintenir cette documentation à jour.

## Maintenance du wiki

Chaque membre du groupe peut contribuer à la documentation. Les informations doivent être précises, compréhensibles et cohérentes avec le code et les résultats du projet.
