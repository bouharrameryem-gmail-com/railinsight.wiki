# Conventions de développement

Cette page définit les conventions communes du projet. Elles peuvent évoluer si le groupe adopte de meilleures pratiques.

## Nommage des branches

Utiliser un préfixe indiquant la nature du travail, suivi d'une description courte :

- `feature/` : nouvelle fonctionnalité.
- `fix/` : correction d'un problème.
- `analysis/` : analyse de données.
- `docs/` : documentation.
- `chore/` : maintenance sans changement fonctionnel (dépendances, CI, configuration, outillage).

Exemple : `analysis/taux-annulation`.

## Messages de commit

Format (inspiré de *Conventional Commits*, déjà utilisé dans le dépôt) :

`type(portée): description courte`

La portée est facultative (question, module ou dossier concerné). Types : `feat`, `fix`,
`docs`, `style`, `refactor`, `test`, `ci`, `chore`, `analysis`.

Exemples :
- `feat(q1): ajouter le calcul du taux d'incidents`
- `fix(nettoyage): corriger le traitement des valeurs manquantes`
- `docs(datasheet): documenter les décisions de nettoyage`
- `chore(deps): mettre à jour pillow`

La description doit préciser ce qui change. Éviter les messages vagues comme `update`, `fix` ou `modifications`.

## Issues

Une Issue doit décrire un objectif précis et vérifiable.

Privilégier :
- Un titre explicite.
- Un contexte suffisant pour comprendre le problème.
- Un résultat attendu.
- Des critères de validation.
- Des liens vers les tâches connexes.

## Pull Requests

Une Pull Request doit expliquer :
- Ce qui a été modifié.
- Pourquoi la modification est nécessaire.
- Comment elle a été vérifiée.
- Les éventuelles limites connues.

Éviter les Pull Requests trop volumineuses qui mélangent des changements sans rapport.

## Qualité du code

- Préférer un code lisible à des optimisations prématurées.
- Éviter de dupliquer inutilement la logique.
- Utiliser des noms explicites pour les variables et fonctions.
- Commenter les choix non évidents plutôt que chaque ligne.
- Ne pas intégrer de données sensibles, de secrets ou de chemins locaux personnels.
- Respecter les outils de formatage, de lint et de test configurés dans le dépôt.

## Nommage du code Python

Cette section distingue ce que **Ruff vérifie** de ce qui est **observé dans le code** de
`main` (non vérifié automatiquement).

### Imposé par Ruff (`pyproject.toml`)

Règles actives : `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `S` ; longueur de ligne 88 ; cible Python 3.14.

| Élément | Règle |
|---|---|
| Modules, fonctions, variables, arguments | `snake_case` (règles `N`) |
| Classes | `PascalCase` (règles `N`) |
| Imports | triés et groupés (règles `I`) |
| Exceptions | le suffixe `Error` n'est pas exigé (`N818` ignoré) : `ConfigInvalide`, `DonneesInvalides` |

Les règles de docstring (`D`) et d'annotations (`ANN`) **ne sont pas activées** : le style
« Google » est déclaré dans `pyproject.toml` mais pas contrôlé par Ruff. Un contrôle de
présence des docstrings (`interrogate`) est configuré, mais son étape est **commentée dans la
CI** : rien ne l'impose automatiquement aujourd'hui.

### Ce que la CI contrôle (`.github/workflows/ci.yml`)

| Étape | Bloquante ? |
|---|---|
| `ruff check .` (lint et sécurité) | Oui |
| `ruff format --check .` | Oui |
| `pytest` | Oui |
| Couverture ≥ 90 % | **Non** (`continue-on-error`) |
| Audit des dépendances (`pip-audit`) | Oui |
| `interrogate`, construction Sphinx | Non exécutés (étapes commentées) |

### Observé dans le code

| Élément | Usage constaté | Exemples |
|---|---|---|
| Constantes de module | `MAJUSCULES` | `SCHEMA`, `FEATURE_SETS`, `RETARD_MOYEN_MINIMUM` |
| Fonctions et variables privées | préfixe `_` | `_lire_csv`, `_exiger_colonnes` |
| Modules d'analyse et de back-end | `snake_case`, nom en français décrivant le contenu, sans accent | `lecture_donnees.py`, `nettoyage.py`, `score_fiabilite.py`, `retards_gares.py` |
| Fonctions récentes | verbe à l'infinitif en français | `lire_donnees`, `nettoyer_regularite`, `ajouter_liaison`, `retirer_sans_train` |
| Colonnes du schéma | `snake_case`, français, sans accent | `prevus`, `annules`, `retards_sup_15min`, `gare_depart` |
| Pages Streamlit | `q<N>_<nom>.py` et classe `Q<N><Nom>Page(BasePage)` | `q4_score_fiabilite.py`, `Q4ScoreFiabilitePage` |
| Composants d'interface | un fichier par composant dans `ui/components/`, fonction du même nom | `kpi_card.py` → `kpi_card()` |
| Tests | `tests/railinsight/` reflète `src/railinsight/`, fichier `test_<module>.py` | `test_nettoyage.py` |
| Notebooks | `Q<N>_<description>.ipynb` pour Q2, Q3 et Q4 ; le notebook Q1 (branche `analysis/question1`) s'appelle encore `Q1_liaisons_moins_fiables.ipynb` ; `notebook_example.ipynb` sert de modèle | `Q4_score_fiabilite.ipynb` |

### Langue

Le français est utilisé pour les docstrings, les messages d'erreur et les nouveaux noms de
modules et de fonctions. Du code plus ancien reste en anglais (`rank_stations`,
`late15_rate`, `InsufficientDataError`). Pour un nouveau code, suivre le français ; ne pas
renommer l'existant sans accord de son auteur.

## Évolution des conventions

Toute nouvelle convention doit être discutée par le groupe et documentée ici.