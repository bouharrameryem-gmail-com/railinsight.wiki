# Décisions du projet

> Journal des décisions qui affectent les résultats ou leur reproductibilité. Une décision
> **adoptée** s'applique à tout le projet ; une décision **à trancher** doit être discutée en
> équipe, puis reportée ici et dans `DATASHEET.md`.
> Dernière mise à jour : 02/11/2026 (code de `main` `618b2e2`).

## Statuts

- ✅ **Adoptée** : appliquée et documentée.
- 🟡 **Partielle** : adoptée, mais pas encore appliquée partout.
- ❓ **À trancher** : en attente d'une décision d'équipe.

---

## Données et nettoyage

| # | Décision | Justification | Statut | Où |
|---|---|---|---|---|
| DEC-01 | Le CSV brut (`data/raw/`) n'est jamais modifié ; toute transformation est du code | Reproductibilité | ✅ | `lecture_donnees.py`, `nettoyage.py` |
| DEC-02 | Lecture unique par `lire_donnees()` (contrôle du schéma, noms de colonnes propres) | Une seule frontière d'entrée, erreurs explicites | 🟡 Module Q2, application Q3 et module Q4 : oui (`charger_donnees()`). Notebook Q1 : oui, sur la branche `analysis/question1` (non fusionnée, aucune PR). Notebooks Q2, Q3 et Q4 : CSV brut | `analysis/lecture_donnees.py` |
| DEC-03 | On invalide le **champ**, pas la ligne (règles D1–D10) | Ne pas perdre les mesures valides d'une ligne (73 lignes perdues au lieu de 106) | 🟡 Notebook Q3 seulement ; dans le code de `main`, seule D8 est reprise (module Q4) | Notebook Q3 §I.5 bis |
| DEC-04 | Lignes à 0 train prévu retirées avant tout calcul de taux | Mois où la liaison n'a pas circulé ; pas de base de calcul | 🟡 Notebooks Q1, Q3, Q4 et module Q4 : oui. Module Q2 et application Q3 : non (Q2 calcule des volumes) | `retirer_sans_train()` |
| DEC-05 | Parts de causes : somme dans [95, 105] → renormalisée à 100 ; au-delà, ou 0 malgré des retards → manquant | Arrondis vs saisie absente | 🟡 Q3 seulement | DATASHEET §10.2 |
| DEC-06 | Taux = ratio de sommes, jamais moyenne de taux | Pondération par le trafic (paradoxe de Simpson) | ✅ | Toutes les questions |
| DEC-07 | Pas de total national par somme des liaisons | Un même train compte dans plusieurs liaisons (précisé par la source) | ✅ | DATASHEET §14 |

## Anomalies de 2025

| # | Décision | Justification | Statut |
|---|---|---|---|
| DEC-08 | Janvier–mars 2025 : colonnes `> 30 min` et `> 60 min` traitées comme manquantes | `> 30 min` vaut 0 sur 304 lignes sur 363 (et négatif sur 43) ; `> 60 min` porte le volume habituel du `> 30 min` (≈ 0,49 du `> 15 min` au lieu de 0,14–0,33) | ❓ Le notebook Q3 conclut à une définition « par tranches », que les rapports observés ne soutiennent pas. À vérifier sur le portail SNCF |
| DEC-09 | Pas de « trou » de liaisons en janvier–mars 2025 | 121 liaisons publiées chaque mois, comme les mois voisins | ❓ Contredit le notebook Q3 ; à confirmer |
| DEC-10 | Doublons de l'été 2025 (42 paires National / International, juillet–septembre) : **additionner** les deux lignes | Les trains prévus ne sont jamais identiques dans une paire : deux flux distincts | ✅ Constat ; 🟡 Q2 garde seulement National. Ne pas utiliser `retirer_doublons()` |

## Mois exceptionnels

| # | Décision | Justification | Statut |
|---|---|---|---|
| DEC-11 | Liste documentée de 19 mois (grèves, confinements), confirmés par z-score robuste > 3,5 ; 2020-02 retiré (non confirmé) | Les crises bouleversent les profils (ARI 0,62 sans exclusion) | 🟡 19 mois dans le notebook Q3 ; le module `indicateurs_liaisons.py` n'en exclut que 9 |
| DEC-12 | Une **règle unique** pour tout le projet | Aujourd'hui cinq règles : Q1 fenêtre COVID 2020-03 → 2021-06 (pente seulement), Q2 notebook aucune et module 2020 entière, Q3 notebook 19 mois et module 9 mois, Q4 aucune. **L'enjeu est réel** : en Q1, la tendance du réseau passe de −0,35 à +0,14 point par an selon la règle | ❓ Proposition : fichier `config/known_events.csv` (chemin déjà prévu dans `config.py`) lu par toutes les questions |

## Indicateurs et analyses

| # | Décision | Justification | Statut |
|---|---|---|---|
| DEC-13 | Seuils fixes `> 15 / 30 / 60 min` pour comparer des liaisons ; le seuil composite seulement en complément | Le seuil composite dépend de la durée du trajet | 🟡 Q2 utilise le seuil composite |
| DEC-14 | Ajustement à la durée proposé en option ($\tilde{f} = f - \hat{b}(\ln D - \overline{\ln D})$) | Corrélation 0,72 entre retards > 15 min et durée | ✅ Q3 ; Q1 et Q4 classent en brut (à signaler) |
| DEC-15 | Unité d'analyse : liaison orientée (Q1, Q3), non orientée (Q4), gare (Q2) | Chaque question a sa logique | ❓ Préciser dans l'application que les classements Q1 et Q4 ne sont pas comparables directement |
| DEC-16 | Score Q4 : poids 0,5, plafonds 6 % et 12 min | Conventions, robustesse vérifiée (corrélation 0,92 à 1) | ✅ |
| DEC-17 | Q4 : invalider les retards moyens aberrants (< −15 min) avant le score | Valeurs jusqu'à −472 min qui remontent artificiellement des scores | 🟡 Fait dans le module (`RETARD_MOYEN_MINIMUM = -15`), pas dans le notebook Q4 ; à aligner |

## Configuration et outillage

| # | Décision | Justification | Statut |
|---|---|---|---|
| DEC-18 | Paramètres d'analyse dans `config/defaut.yaml`, une section par question, validés au chargement | Pas de valeur en dur ; surcharge possible par `RAILINSIGHT_CONFIG` | 🟡 Section `score_fiabilite` présente et validée, mais **lue par aucun module** (le module Q4 utilise `ParametresScore()` et `min_trains=100` codés en dur). Section `liaisons_fiabilite` (Q1) seulement sur `analysis/question1`. Q2 et Q3 : à faire |
| DEC-19 | Les notebooks suivent `notebooks/notebook_example.ipynb` (config + `lire_donnees`) | Mêmes chiffres dans les notebooks et l'application | 🟡 Q1 seulement. `notebook_example.ipynb` importe encore `analysis.donnees`, renommé `lecture_donnees` (import cassé). Le README de `main` dit encore que les notebooks n'importent pas le package |

## Licence et diffusion

| # | Décision | Justification | Statut |
|---|---|---|---|
| DEC-20 | Source sous **ODbL** : citer « SNCF Voyageurs — SNCF Open Data » dans l'application ; toute base dérivée publiée reste sous ODbL | Conditions de la licence | ✅ Documenté ; mention dans l'application à vérifier |

---

## Ajouter une décision

1. Ajouter une ligne dans la bonne section, avec un numéro `DEC-xx` suivant.
2. Donner la justification (chiffre ou source) et le statut.
3. Reporter la décision dans `DATASHEET.md` et dans le changelog de la datasheet.
