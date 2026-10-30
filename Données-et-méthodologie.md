# Données et méthodologie

> Synthèse des choix de chaque question, tirée des notebooks au 29/10/2026.
> La référence détaillée (colonnes, nettoyage, anomalies, limites) est `DATASHEET.md` dans le
> dépôt. Les décisions et les points à trancher sont dans [Décisions du projet](Décisions-du-projet).

---

## Les données en bref

- **Source** : SNCF Voyageurs — *Régularité mensuelle TGV par liaisons (AQST)*, portail SNCF
  Open Data, licence **ODbL**.
- **Fichier** : `data/raw/regularite-mensuelle-tgv-aqst.csv` (séparateur `;`, UTF-8 avec BOM).
- **Grain** : une ligne = un mois × une liaison orientée (gare de départ → gare d'arrivée).
- **Volume** : 12 907 lignes, 26 colonnes, 2018-01 → 2026-09, 130 liaisons orientées, 59 gares.
- **Q1** : le notebook utilise `lire_donnees()` (contrôle du schéma, noms de colonnes propres),
  puis `nettoyer_regularite()` (règles communes, aucune ligne supprimée). Les autres notebooks
  lisent encore le CSV directement ; l'harmonisation du chargement est en cours.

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
| Notebook | `notebooks/01_liaisons_moins_fiables.ipynb` (livrable de la Q1 ; calculs dans le notebook) |
| Configuration | section `liaisons_fiabilite` de `config/defaut.yaml` (`covid_debut`, `covid_fin`, `top_n`) |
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
| Notebook | `notebooks/eric-explore2.ipynb` (module `analysis/q2_gares.py` en cours sur la branche `feature/q2-backend`) |
| Unité | gare de départ |
| Périmètre | **National seulement** |
| Lignes retirées | aucune |

**Indicateurs** (à partir du nombre de trains en retard à l'arrivée $L^{\theta}$ et des parts
de causes $p$) :

- retards **non hérités** $= \sum L^{\theta} \times (p_{infra} + p_{trafic} + p_{matériel}) / 100$ ;
- retards **hérités** $= \sum L^{\theta} \times (p_{gare} + p_{voyageurs}) / 100$ ;
- retards **externes** $= \sum L^{\theta} \times p_{externe} / 100$ ;
- part héritée = hérités / (hérités + non hérités + externes).

« Concentrer » est lu en **volume** (nombre de trains), pas en taux. Classements : top 15 par
volume et par part, globalement, par année, et (prévu) hors 2020.

**Limites** : $L^{\theta}$ utilise le seuil composite ; les parts de causes sont appliquées à des
nombres de trains alors que la source ne dit pas sur quoi elles portent ; les grandes gares
(Paris) dominent mécaniquement en volume ; la partie International des liaisons doublées de
l'été 2025 est perdue.

---

## Q3 — Profils de ponctualité (Bachelard)

| | |
|---|---|
| Notebook | `notebooks/Q3_punctuality_profiles_EDA.ipynb` |
| Code | `analysis/q3_clustering.py`, pages `q3_narrative.py`, `q3_lab.py` |
| Unité | liaison orientée, éligible si ≥ 24 mois observés |
| Périmètre | National + International |
| Nettoyage | D1 à D10 (invalidation champ par champ), 73 lignes retirées dans le notebook |
| Exclusions | 19 mois dans le notebook ; le module `q3_clustering.py` utilise actuellement une liste interne de 9 mois |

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
| Notebook | `notebooks/score_fiabilite.ipynb` |
| Configuration | section `score_fiabilite` de `config/defaut.yaml` |
| Unité | liaison **non orientée** (A – B), 65 retenues |
| Périmètre | National + International, période réglable |
| Lignes retirées | 0 train prévu ; liaisons de moins de 100 trains prévus |

**Score** (0 à 100) :

$$\text{score} = 100\left[1 - w \min\left(\tfrac{\tau^{ann}}{c_{ann}}, 1\right) - (1-w)\min\left(\tfrac{\bar{R}}{c_{ret}}, 1\right)\right]$$

avec $w = 0{,}5$, $c_{ann} = 6\ \%$, $c_{ret} = 12$ min, $\tau^{ann}$ taux d'annulation et
$\bar{R}$ retard moyen à l'arrivée de tous les trains (minutes de retard / trains circulés).
Catégories : très fiable (≥ 85), fiable (70–84), moyenne (55–69), peu fiable (40–54),
à risque (< 40).

**Résultat** : score réseau 50 / 100 (3,0 % d'annulations, 6,0 min de retard moyen).
Classement robuste aux paramètres (corrélation 0,92 à 1 avec la référence).

**Limites** : poids et plafonds conventionnels ; schéma du réseau topologique (pas de
coordonnées de gares) ; retards moyens aberrants non invalidés ; grèves non exclues.

---

## Comparer les questions

| | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| Unité | liaison orientée | gare de départ | liaison orientée | liaison non orientée |
| Service | tous | National | tous | tous |
| Mois exceptionnels | fenêtre COVID (pente) + comparaison | aucun | notebook : 19 ; module : 9 | aucun (période réglable) |
| Nettoyage D1–D10 | D4c | non | oui | non |

Ces différences sont voulues ou non : voir [Décisions du projet](Décisions-du-projet).
