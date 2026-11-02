# Données et méthodologie

> Synthèse des choix de chaque question, d'après les notebooks et le code de `main`
> (`618b2e2`) au 02/11/2026.
> La référence détaillée (colonnes, nettoyage, anomalies, limites) est `DATASHEET.md` dans le
> dépôt. Les décisions et les points à trancher sont dans [Décisions du projet](Décisions-du-projet).

---

## Les données en bref

- **Source** : SNCF Voyageurs — *Régularité mensuelle TGV par liaisons (AQST)*, portail SNCF
  Open Data, licence **ODbL**.
- **Fichier** : `data/raw/regularite-mensuelle-tgv-aqst.csv` (séparateur `;`, UTF-8 avec BOM).
- **Grain** : une ligne = un mois × une liaison orientée (gare de départ → gare d'arrivée).
- **Volume** : 12 907 lignes, 26 colonnes, 2018-01 → 2026-09, 130 liaisons orientées, 59 gares.
- **Lecture et nettoyage communs** : `lire_donnees()` (`analysis/lecture_donnees.py` : contrôle
  du schéma, noms de colonnes propres), appelée par `charger_donnees()`
  (`backend/dataloader.py`), puis `nettoyer_regularite()` (règles communes, aucune ligne
  supprimée). Le module Q2, l'application Q3 et le module Q4 passent par là ; le notebook Q1
  aussi (branche `analysis/question1`, non fusionnée). Les notebooks Q2, Q3 et Q4 lisent
  encore le CSV directement.

Pièges à connaître avant toute analyse :

| Piège | Conséquence |
|---|---|
| 73 lignes à 0 train prévu | Retirer avant de calculer un taux (`retirer_sans_train`) |
| Valeurs impossibles (retard moyen jusqu'à −472 min, comptages négatifs) | Invalider le champ, pas la ligne (règles D1–D10) |
| Janvier–mars 2025 : colonnes `> 30 min` / `> 60 min` inexploitables | Ne pas les utiliser sur ces 3 mois |
| Été 2025 : 42 paires de lignes National / International | Flux distincts : les additionner |
| Un même train compte dans plusieurs liaisons | Pas de total national par simple somme |
| Seuil « en retard » composite (5 / 10 / 15 min selon la durée) | Préférer les seuils fixes `> 15 / 30 / 60 min` pour comparer |
| Les longues liaisons ont plus de retards > 15 min | Ajuster à la durée ou le signaler |

**Règle de calcul commune** : un taux sur une période est un **ratio de sommes**
$\sum \text{numérateur} / \sum \text{dénominateur}$, jamais une moyenne de taux mensuels.

---

## Q1 — Liaisons les moins fiables (Michelle)

| | |
|---|---|
| Notebook | `notebooks/Q1_liaisons_moins_fiables.ipynb` (livrable de la Q1 ; calculs dans le notebook) |
| Configuration | section `liaisons_fiabilite` de `config/defaut.yaml` (`covid_debut`, `covid_fin`, `top_n`), **présente seulement sur la branche `analysis/question1`** |
| Unité | liaison orientée (A → B) |
| Périmètre | National + International, 2018-01 → 2026-09 |
| Lignes retirées | 0 train prévu |
| Invalidations | D4c : retards > 15 min > trains circulés (2 mois) |

**Indicateur** : taux d'incidents
$= \sum (\text{annulés} + \text{retards} > 15\text{ min}) / \sum \text{prévus}$, sur paires valides.

**Tendance** : pente d'une régression linéaire du taux mensuel sur le temps, hors fenêtre
COVID 2020-03 → 2021-06 ; comparaison avec l'exclusion des 19 mois documentés et sans
exclusion.

**Résultat** : ITALIE → PARIS LYON est la liaison la moins fiable (36,0 % d'incidents),
devant MADRID → MARSEILLE ST CHARLES (26,1 %) et PARIS EST → STUTTGART (25,9 %). Le classement
est robuste (top 10 inchangé après invalidation ; 7 sur 10 conservés à durée égale). La
tendance ne l'est pas : le réseau s'améliore de 0,35 point par an avec la fenêtre COVID, mais
se dégrade de 0,14 point par an hors mois documentés (26 contre 82 liaisons en dégradation).
Deux dégradations nettes dans tous les cas : PARIS EST → STUTTGART (≈ +5 points par an) et
PARIS EST → FRANCFORT (≈ +2).

**Limites** : MADRID → MARSEILLE ne compte que 929 trains ; tendance linéaire ; conclusion sur
la tendance dépendante de la règle d'exclusion (DEC-12).

---

## Q2 — Gares responsables ou victimes de retards (Éric)

| | |
|---|---|
| Notebook | `notebooks/Q2_gare_responsable_retard.ipynb` (anciennement `eric-explore2`) |
| Code | `analysis/causes_retards.py`, `backend/retards_gares.py` |
| Unité | gare de départ |
| Périmètre | **National seulement** ; 2020 incluse dans le notebook, **exclue par défaut dans le module** (`exclude_2020=True`) |
| Lignes retirées | notebook : aucune ; module : lignes sans aucune part de cause |

**Indicateurs** (à partir du nombre de trains en retard à l'arrivée $L^{\theta}$ et des parts
de causes $p$) :

- retards **non hérités** $= \sum L^{\theta} \times (p_{infra} + p_{trafic} + p_{matériel}) / 100$ ;
- retards **hérités** $= \sum L^{\theta} \times (p_{gare} + p_{voyageurs}) / 100$ ;
- retards **externes** $= \sum L^{\theta} \times p_{externe} / 100$ ;
- part héritée = hérités / (hérités + non hérités + externes).

« Concentrer » est lu en **volume** (nombre de trains), pas en taux. Classements : top 15 par
volume et par part, globalement, par année et par mois.

**Limites** : $L^{\theta}$ utilise le seuil composite ; les parts de causes sont appliquées à des
nombres de trains alors que la source ne dit pas sur quoi elles portent ; les grandes gares
(Paris) dominent mécaniquement en volume ; la partie International des liaisons doublées de
l'été 2025 est perdue.

---

## Q3 — Profils de ponctualité (Bachelard)

| | |
|---|---|
| Notebook | `notebooks/Q3_punctuality_profiles_EDA.ipynb` |
| Code | `analysis/indicateurs_liaisons.py`, `analysis/clustering.py`, `analysis/validation_clustering.py` ; pages `q3_narrative.py`, `q3_lab.py` |
| Unité | liaison orientée, éligible si ≥ 24 mois observés |
| Périmètre | notebook : National + International ; **application : National seulement** (`filtrer_service`) |
| Nettoyage | notebook : D1 à D10 (invalidation champ par champ), 73 lignes retirées ; **application : `nettoyer_regularite` seul, aucune des règles D1–D10** |
| Exclusions | 19 mois dans le notebook ; le module (`MOIS_EXCEPTIONNELS` dans `indicateurs_liaisons.py`) n'en exclut que 9 |

**Indicateurs retenus (jeu v3)** : taux d'annulation, taux de retard > 15 min, part des retards
> 30 min parmi les > 15 min, part des > 60 min parmi les > 15 min, volatilité relative (CV).
Ajustement à la durée : $\tilde{f}_r = f_r - \hat{b}\,(\ln D_r - \overline{\ln D})$ quand
$|\rho_{Spearman}| > 0{,}3$.

**Résultat** : pas de familles naturelles, mais un continuum ; le découpage le plus pertinent
oppose « plus souvent en retard, mais moins longtemps » (49 liaisons) et « moins souvent en
retard, mais plus longtemps » (74 liaisons). Stable (ARI médian 0,92) mais faible
(silhouette 0,26). La durée explique une grande part des écarts (≈ 5 % de retards > 15 min pour
1 h de trajet, ≈ 19 % pour 7 h).

**Limites** : l'exclusion des mois de crise change fortement les groupes (ARI 0,62 sans
exclusion) ; parts > 30 / > 60 min touchées par l'anomalie de début 2025.

---

## Q4 — Score de fiabilité par liaison (Meryem)

| | |
|---|---|
| Notebook | `notebooks/Q4_score_fiabilite.ipynb` (`score_fiabilite.ipynb`, son ancien nom, en est une copie identique) |
| Code | `analysis/score_fiabilite.py`, `backend/fiabilite.py`, page `q4_score_fiabilite.py` |
| Configuration | section `score_fiabilite` de `config/defaut.yaml`, validée par `charger_config()` mais **lue par aucun module** : le module utilise `ParametresScore()` (valeurs par défaut identiques) et `min_trains=100` |
| Unité | liaison **non orientée** (A – B), 65 retenues dans le notebook |
| Périmètre | National + International, période réglable |
| Lignes retirées | 0 train prévu ; liaisons de moins de 100 trains prévus ; module : annulations invalides et lignes sans mois ou gare |

**Score** (0 à 100) :

$$\text{score} = 100\left[1 - w \min\left(\tfrac{\tau^{ann}}{c_{ann}}, 1\right) - (1-w)\min\left(\tfrac{\bar{R}}{c_{ret}}, 1\right)\right]$$

avec $w = 0{,}5$, $c_{ann} = 6\ \%$, $c_{ret} = 12$ min, $\tau^{ann}$ taux d'annulation et
$\bar{R}$ retard moyen à l'arrivée de tous les trains (minutes de retard / trains circulés).
Catégories : très fiable (≥ 85), fiable (70–84), moyenne (55–69), peu fiable (40–54),
à risque (< 40).

**Résultat (notebook)** : score réseau 50 / 100 (3,0 % d'annulations, 6,0 min de retard moyen).
Classement robuste aux paramètres (corrélation 0,92 à 1 avec la référence).

**Limites** : poids et plafonds conventionnels ; schéma du réseau topologique (pas de
coordonnées de gares) ; grèves non exclues. Les retards moyens aberrants sont invalidés
(< −15 min → manquant, règle D8) **dans le module mais pas dans le notebook**, qui peut donc
donner des notes légèrement différentes.

---

## Comparer les questions

| | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| Unité | liaison orientée | gare de départ | liaison orientée | liaison non orientée |
| Service | tous | National | notebook : tous ; application : National | tous |
| Mois exceptionnels | fenêtre COVID (pente) + comparaison | notebook : aucun ; module : 2020 entière | notebook : 19 ; module : 9 | aucun (période réglable) |
| Nettoyage D1–D10 | D4c | non (module : lignes sans cause écartées) | notebook : oui ; application : non | D8 dans le module, pas dans le notebook |

Ces différences sont voulues ou non : voir [Décisions du projet](Décisions-du-projet).
