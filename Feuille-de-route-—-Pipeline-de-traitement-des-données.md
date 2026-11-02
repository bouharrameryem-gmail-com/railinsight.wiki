# Feuille de route — Pipeline de traitement des données

> **Pour qui ?** La personne qui écrit le pipeline de traitement dans `src/` (le « backend
> données »), et toute l'équipe pour s'aligner.
> **Statut** : v1.3 du 02/11/2026 (noms de modules et état du code mis à jour d'après
> `main` `618b2e2`). v1.2 du 29/10/2026 : anomalies 2025 revérifiées, questions ouvertes
> mises à jour. v1.1 du 22/10/2026 basée sur l'EDA de la Q3
> (`notebooks/Q3_punctuality_profiles_EDA.ipynb`).
> **Documents liés** : `DATASHEET.md` (le *quoi* et le *pourquoi* des données), ce wiki (le
> *comment* du traitement), [Décisions du projet](Décisions-du-projet),
> [Données et méthodologie](Données-et-méthodologie), le guide frontend.

## État au 02/11/2026

| Étape | Existe déjà dans le code | Reste à faire |
|---|---|---|
| [1] Lecture, renommage, typage | `analysis/lecture_donnees.py` : `lire_donnees()`, `comparer_colonnes()` ; `analysis/shema.py` : contrat `SCHEMA` ; `backend/dataloader.py` : `charger_donnees()` ; exception `DonneesInvalides` | — |
| [2] Validation R01…R20 | — | Registre de règles + rapport |
| [3] Nettoyage D1…D10 | `analysis/nettoyage.py` : règles communes (dates, noms de gares, signalement des doublons, `circules`, `minutes_retard`) et outils (`retirer_sans_train`, `retirer_mois`, `filtrer_service`, `invalider_hors_bornes`, `taux`, `filtrer_periode`). Seule D8 est reprise dans un module (`score_fiabilite.py`) | Porter D1–D10 depuis le notebook Q3 |
| [4] Enrichissement | Liste de 9 mois codée dans `analysis/indicateurs_liaisons.py` (`MOIS_EXCEPTIONNELS`) | `config/known_events.csv` + `is_exceptional` |
| [5] Agrégats | Q3 : `analysis/indicateurs_liaisons.py`, `clustering.py`, `validation_clustering.py` ; Q2 : `analysis/causes_retards.py` ; Q4 : `analysis/score_fiabilite.py` ; Q1 : notebook seulement (branche `analysis/question1`, aucune PR) | Fonctions communes |
| [6] Export parquet + rapport | Chemins déclarés dans `config.py` | Production des fichiers |

---

## 0. En une minute

1. Le CSV SNCF contient des **valeurs impossibles dans des colonnes bien typées** (−472 min de
   retard moyen, comptages négatifs, plus d'annulés que de prévus, seuils non emboîtés). pandas
   ne lève aucune erreur : c'est au pipeline de les détecter.
2. Règle d'or : **on invalide le champ, pas la ligne**, et **chaque correction est comptée** dans
   un rapport qualité.
3. Tous les taux sont des **ratios de sommes sur paires valides**, jamais des moyennes de taux.
4. Les **mois exceptionnels** viennent d'une **liste documentée** (fichier de configuration),
   confirmée par les données ; ils sont **signalés**, pas supprimés.
5. La **durée du trajet** influence fortement les indicateurs : le pipeline fournit les
   indicateurs bruts **et** ajustés à la durée.
6. Le pipeline produit des **tables parquet + un rapport qualité**, consommés par toutes les pages.

---

## 1. Principes non négociables

| Principe | Concrètement |
|---|---|
| Le brut est intouchable | `data/raw/` en lecture seule ; toute transformation est du code versionné |
| Reproductible | Même export ⇒ mêmes sorties, octet pour octet (tri explicite, pas d'aléatoire) |
| Idempotent | Relancer le pipeline ne change rien si l'entrée n'a pas changé |
| Pas de correction silencieuse | Chaque règle déclenchée est comptée (rapport qualité) et loggée |
| Invalider le champ, pas la ligne | Une valeur impossible → `NaN` sur ce champ (et ceux qui en dépendent) |
| Configuration hors du code | Seuils, liste d'événements, mapping de colonnes : fichiers de config ou constantes nommées |
| Testé | Une règle = au moins un test pytest sur une fixture qui reproduit l'anomalie réelle |

---

## 2. Vue d'ensemble

```
data/raw/regularite-mensuelle-tgv-aqst.csv
        │
        ▼
[1] Lecture + renommage + typage        → aucun changement de valeur
        │
        ▼
[2] Validation (règles R01…R20)         → rapport des violations (avant nettoyage)
        │
        ▼
[3] Nettoyage (décisions D1…D10)        → table propre + rapport des corrections
        │
        ▼
[4] Enrichissement                      → is_exceptional, event_type, duration_class…
        │
        ├──► [5a] Agrégats réseau mensuels       network_monthly.parquet
        ├──► [5b] Indicateurs par liaison        route_features.parquet  (+ versions ajustées)
        │
        ▼
[6] Export                              clean_monthly.parquet, quality_report.json
```

---

## 3. Contrat de données

### 3.1 Entrée (export SNCF)

CSV, séparateur `;`, encodage UTF-8 avec BOM (`encoding="utf-8-sig"`), **26 colonnes**. Le
mapping complet libellé SNCF → nom interne → type est le `SCHEMA` de `analysis/shema.py`
(liste des colonnes : `DATASHEET.md` §2). Le pipeline échoue explicitement (exception
`DonneesInvalides`) si une colonne attendue manque, en listant les colonnes absentes.

### 3.2 Sorties

| Fichier | Grain | Colonnes principales | Consommé par |
|---|---|---|---|
| `clean_monthly.parquet` | mois × liaison × service | colonnes internes + `route`, `trains_run`, `is_exceptional`, `event_type`, `duration_class` | Q1, Q2, Q4, Q3 |
| `route_features.parquet` | liaison (une ligne) | indicateurs §5.2, `n_months`, `trains_run_total`, `trip_duration_min`, versions `_adj` | Q3, Q4, Q1 |
| `network_monthly.parquet` | mois | taux réseau (ratios de sommes), z-scores §4.4 | Q1, page d'accueil |
| `quality_report.json` | run | compteurs de chaque règle et décision, version du pipeline, date de l'export | DATASHEET, page méthodologie |
| `known_events.csv` (config) | mois | `month, event, type, confidence, source` | étape 4 |

⚠️ `route_features.parquet` dépend de la **règle d'exclusion** des mois et du **seuil
d'éligibilité**. Le pipeline fournit la version par défaut (exclusion = événements documentés,
≥ 24 mois). Les pages qui veulent faire varier ces paramètres appellent la **fonction** de calcul
(§7), pas le fichier.

---

## 4. Étapes détaillées

### 4.1 Lecture, renommage, typage (étape 1)

- `pd.read_csv(path, sep=";", encoding="utf-8-sig")`.
- Renommage via un dictionnaire unique (constante `COL_MAP`).
- `date` → `Period[M]` ; gares et service : `strip()` + majuscules ; colonnes numériques :
  `pd.to_numeric(errors="coerce")`, en **comptant** les échecs de conversion (0 sur l'export du
  20/10, mais le contrôle doit rester).
- `route = departure + " → " + arrival` ; `trains_run = trains_planned − trains_cancelled`,
  **jamais `clip`**.
- Identité d'une liaison = `départ → arrivée`, **indépendamment du service** (16 liaisons changent
  de libellé de service au fil du temps).

### 4.2 Validation (étape 2) — règles à implémenter

Chaque règle est un objet (nom, description, masque booléen, sévérité, décision associée).
Chiffres de l'exécution du 20/10/2026.

| Code | Règle | Lignes | Sévérité | Décision |
|---|---|---:|---|---|
| R01 | `trains_planned == 0` | 73 | Liaison non circulée (dont 63 en avril–juin 2020 avec des annulations) | D2 |
| R02 | Comptage < 0 (chaque colonne de comptage) | 43 (`late_30min`) | Impossible | D1 |
| R03 | `trains_cancelled > trains_planned` | 63 (= R01) | Impossible | D2/D3 |
| R04 | `trip_duration_min <= 0` | 73 (les mêmes lignes que R01) | Liaison non circulée | D2 (D5 en filet de sécurité) |
| R05 | `late_15min > trains_run` | 65 | Incohérence | D4 |
| R06 | `late_30min > late_15min` | 3 | Incohérence | D4 |
| R07 | `late_60min > late_30min` | 354, **toutes en janvier–mars 2025** | Anomalie de publication : `late_30min` vaut 0 (304 lignes) ou est négatif (43), `late_60min` porte le volume habituel du `late_30min` (voir §8, Q-a) | **D4bis** : `late_30min` et `late_60min` → `NaN` sur ces 3 mois (proposition) |
| R08 | `late_15min > late_arrival` | 31 | Incohérence (seuil composite) | D4 |
| R09 | `late_arrival > trains_run`, `late_departure > trains_run` | 63 / 64 | Incohérence | D4 |
| R10 | `mean_delay_late_* == 0` alors qu'aucun train n'est en retard | 192 | Manquant déguisé | D6 |
| R11 | `mean_delay_late_* <= 0` alors que des trains sont en retard | 38 + 2 | Impossible | D6 |
| R12 | Somme des causes = 0 alors que des trains sont en retard | 80 | Non renseigné | D7 |
| R13 | 0 < \|somme des causes − 100\| ≤ 5 | 7 | Arrondi | D7 (renormalisation) |
| R14 | \|somme des causes − 100\| > 5 | 3 | Incohérence | D7 |
| R15 | `mean_delay_all_* < −15` | 11 + 5 | Impossible (min −472) | D8 |
| R16 | `−15 ≤ mean_delay_all_* < 0` | 111 + 165 | **Légitime** (trains en avance) | aucune |
| R17 | `trains_run == 0` | 10 | **Légitime** | D10 |
| R18 | Doublon de clé `(date, service, departure, arrival)` | 0 | Bloquant | sommer ou erreur |
| R19 | Doublon `(date, route)` | **84 lignes** (42 couples), uniquement juillet–septembre 2025, 14 liaisons | Flux distincts (trains prévus jamais identiques) | **sommer** (voir §8, Q-b2) |
| R20 | Libellés de gares quasi identiques (normalisation sans accents ni ponctuation) | 0 | Qualité | table d'alias |

### 4.3 Nettoyage (étape 3) — décisions D1 à D10

Le détail et la justification sont dans `DATASHEET.md` §10.2. Ordre d'application **imposé**
(certaines règles dépendent du résultat des précédentes) :

1. **D2** retirer les lignes `trains_planned == 0` ;
2. **D1** comptages < 0 → `NaN` ;
3. **D3** annulés > prévus → `trains_cancelled = NaN`, puis recalcul de `trains_run` ;
4. **D4bis** (avant D4) : sur janvier–mars 2025, mettre `late_30min` et `late_60min` à `NaN`
   pour toutes les liaisons (proposition, voir §8 Q-a ; l'ancienne version reconstruisait
   `late_30min = late_30min + late_60min`, ce que les données ne soutiennent pas) ;
   puis **D4** seuils emboîtés, du plus large au plus étroit : `late_15 > run` (invalide 15, 30, 60),
   puis `late_30 > late_15` (invalide 30, 60), puis `late_60 > late_30` (invalide 60) ;
   `late_arrival > run`, `late_departure > run` ;
5. **D5** durée ≤ 0 → médiane de la liaison sur les mois valides ;
6. **D6** retard moyen des trains en retard indéfini ou ≤ 0 → `NaN` ;
7. **D7** causes : indéfinies / somme 0 / écart > 5 → `NaN` ; écart ≤ 5 → renormalisation à 100 ;
8. **D8** retard moyen de tous les trains < −15 min → `NaN` ;
9. **D9** suppression des commentaires et de la colonne « > 15 (si concurrencée par vol) » ;
10. **D10** `trains_run == 0` conservé.

Le rapport de nettoyage compte **chaque** décision (implémentation de référence :
`apply_decisions()` dans le notebook Q3, section I.6).

### 4.4 Enrichissement (étape 4)

- **Mois exceptionnels** : lire `known_events.csv` (liste documentée, voir `DATASHEET.md` §12),
  ajouter `is_exceptional` et `event_type` (`strike` / `covid`). **Ne pas supprimer** ces lignes.
- **Confirmation** : pour chaque mois, taux réseau d'annulation et de retard > 15 min (ratios de
  sommes), puis z-score robuste par rapport au **même mois calendaire** des autres années :
  $z = (x - \text{médiane}) / (1{,}4826 \cdot \text{MAD})$ sur les résidus. Un événement documenté
  avec $z \le 3{,}5$ est signalé « non confirmé » dans le rapport. Un mois avec $z > 3{,}5$ absent
  de la liste est signalé « candidat à documenter ». **Aucun n'est exclu automatiquement.**
- **Classe de durée** : `< 90 min`, `90–180 min`, `> 180 min` (les classes du seuil composite).

### 4.5 Agrégats (étape 5)

**Règle de calcul unique pour tous les taux** :
$$\tau = \frac{\sum_m \text{num}_m}{\sum_m \text{den}_m}\quad\text{sur les mois où num et den sont tous deux valides.}$$
C'est une moyenne des taux mensuels pondérée par le trafic. **Une moyenne de taux non pondérée
est interdite** (paradoxe de Simpson).

*(a) Réseau mensuel* : taux d'annulation, de retard > 15 / 30 / 60 min, taux composite, z-scores.
Libellé obligatoire en sortie : « moyenne pondérée des liaisons du périmètre AQST » (les liaisons
ne s'additionnent pas pour faire un total national, cf. datasheet §14).

*(b) Par liaison* : voir §5.2. Paramètres : règle d'exclusion (`none` / `known` / `data`), seuil
d'éligibilité (défaut 24 mois).

---

## 5. Définitions partagées (Q1, Q3, Q4)

Notations : liaison $r$, mois $m$, $P$ prévus, $A$ annulés, $C = P - A$ circulés, $L^{15}, L^{30},
L^{60}$ trains en retard de plus de 15, 30, 60 min, $L^{\theta}$ en retard au seuil composite,
$D_r$ durée.

### 5.1 Pourquoi des seuils fixes et des parts conditionnelles

- Les seuils sont emboîtés ($L^{60} \subseteq L^{30} \subseteq L^{15}$) : $\sum L^{30} / \sum C$
  répète l'information de $\sum L^{15} / \sum C$. Pour la **sévérité**, on utilise les parts
  **conditionnelles** $\sum L^{30} / \sum L^{15}$ et $\sum L^{60} / \sum L^{15}$, indépendantes de
  la fréquence (corrélation ≈ 0 avec $\tau^{15}$).
- Le taux composite est conçu pour neutraliser la durée sur la **fréquence**, mais pas sur la
  sévérité.

### 5.2 Indicateurs par liaison

| Nom | Formule | Remarque |
|---|---|---|
| `cancellation_rate` | $\sum A / \sum P$ | |
| `late15_rate` | $\sum L^{15} / \sum C$ | corrélé à la durée (ρ = 0,72) |
| `late30_rate`, `late60_rate` | $\sum L^{30} / \sum C$, $\sum L^{60} / \sum C$ | affichage ; redondants pour le clustering |
| `severe_share` | $\sum L^{30} / \sum L^{15}$ | sévérité |
| `extreme_share` | $\sum L^{60} / \sum L^{15}$ | queue de distribution |
| `tail_ratio` | $\sum L^{60} / \sum L^{30}$ | variante, sensible à R07 |
| `volatility` | écart-type des $L^{15}_m / C_m$ | lié au niveau (ρ = 0,92) |
| `volatility_cv` | `volatility` / moyenne des $L^{15}_m / C_m$ | instabilité relative |
| `chronicity` | part des mois où $L^{15}_m / C_m$ > taux réseau du mois | redondant (ρ = 0,98) : affichage |
| `late_arrival_rate` | $\sum L^{\theta} / \sum C$ | définition SNCF |
| `mean_delay_when_late` | $\sum \bar{d}_m L^{\theta}_m / \sum L^{\theta}_m$ | pondéré |
| `severe_ratio` | $\sum L^{30} / \sum L^{\theta}$ | |
| `n_months`, `trains_run_total`, `trip_duration_min` | comptage, somme, médiane | éligibilité, contexte |

### 5.3 Ajustement à la durée

Pour un indicateur $f$, pente $\hat{b}$ estimée par moindres carrés de $f$ sur $\ln D$ à travers
les liaisons éligibles, puis :
$$\tilde{f}_r = f_r - \hat{b}\,(\ln D_r - \overline{\ln D})$$
Lecture : « valeur attendue si la liaison avait la durée moyenne du réseau ». Fournir les pentes
dans le rapport. À exposer comme option : les deux lectures (« expérience voyageur » / « à durée
égale ») sont légitimes.

---

## 6. Organisation du code (proposition, à discuter)

```
src/railinsight/
├── config.py            # paths, COL_MAP, thresholds, MIN_MONTHS…
├── exceptions.py        # RailInsightError, SchemaValidationError, DataQualityError…
├── data/
│   ├── io.py            # read_raw(), write_outputs()
│   ├── schema.py        # expected columns, dtypes, statistical types
│   ├── rules.py         # Rule dataclass + RULES registry (R01…R20)
│   ├── cleaning.py      # apply_decisions() -> (clean_df, report)
│   ├── events.py        # load_known_events(), network_month_scores(), confirm_events()
│   └── pipeline.py      # DataPipeline.run() orchestrating steps 1-6
└── analysis/
    ├── metrics.py       # ratio_of_sums(), build_route_features(), network_monthly()
    └── adjust.py        # adjust_for_duration()
scripts/build_dataset.py # CLI: --source, --out-dir
config/known_events.csv  # documented events (with sources)
```

Suggestions de conception :
- `Rule` en `@dataclass(frozen=True)` (nom, description, fonction `mask(df) -> pd.Series`,
  sévérité, code de décision) : le rapport qualité se construit en itérant sur le registre.
- `DataPipeline` avec des méthodes par étape (testables séparément) et une méthode `run()`.
- Logging : `logger.info` par étape (lignes en entrée / sortie), `logger.warning` pour chaque règle
  déclenchée (avec le compte), `logger.error` si le schéma est invalide.

---

## 7. Interfaces attendues par le frontend

Les pages Streamlit **n'implémentent aucun nettoyage**. Elles appellent (noms indicatifs, à figer
avec le responsable frontend) :

```python
load_clean_monthly() -> pd.DataFrame
load_network_monthly() -> pd.DataFrame
load_quality_report() -> dict
load_known_events() -> pd.DataFrame
compute_route_features(data: pd.DataFrame, exclusion: Literal["none", "known", "data"] = "known",
                       min_months: int = 24, adjust_duration: bool = False) -> pd.DataFrame
```

Les fonctions doivent être **pures** (pas d'état global) et rapides (quelques centaines de ms sur
≈ 13 000 lignes) pour être mises en cache par Streamlit (`st.cache_data`).

---

## 8. Questions ouvertes (à trancher et reporter dans la datasheet)

| # | Question | État au 02/11/2026 | Impact |
|---|---|---|---|
| Q-a | Mois et nature de l'anomalie `late_30min` / `late_60min` en 2025 | **Mois connus** : 2025-01, 2025-02, 2025-03 (354 lignes sur 363). **Nature** : rapport `> 30` / `> 15` ≈ −0,02 et `> 60` / `> 15` ≈ 0,49, contre 0,44–0,60 et 0,14–0,33 les autres mois. L'hypothèse « tranches » n'est pas soutenue (une tranche 30–60 min ferait ≈ 0,3). Proposition : colonnes manquantes sur ces 3 mois. **Reste** : confirmation sur le portail, validation d'équipe | Retards graves de début 2025 (Q3) |
| Q-b | Trou janvier–mars 2025 | **Pas de trou de lignes** : 121 liaisons chaque mois, comme les mois voisins. Le « trou » observé est celui de la colonne `> 30 min` (Q-a) | — |
| Q-b2 | Doublons *(mois, liaison)* de juillet–septembre 2025 | **Tranché** : une ligne National + une International, trains prévus jamais identiques (0 / 42) → flux distincts à sommer | Sommes par liaison ; Q2 (filtre National) perd une partie du flux |
| Q-c | Sources des événements documentés | Ouvert : une source par ligne de `known_events.csv` | Crédibilité des exclusions |
| Q-d | Date et URL exactes de l'export | **Connu** : données modifiées le 02/10/2026 sur le portail ; à inscrire dans `quality_report.json` | Reproductibilité |
| Q-e | Licence | **Tranché** : Open Database License (ODbL) ; citer « SNCF Voyageurs — SNCF Open Data », base dérivée publiée sous ODbL | Mentions légales de l'app |
| Q-f | Règle unique pour les mois exceptionnels | Ouvert : cinq règles différentes selon les questions et les couches (voir [Décisions du projet](Décisions-du-projet), DEC-12) | Comparabilité Q1–Q4 |

---

## 9. Tests à écrire (minimum)

Une fixture synthétique **par anomalie réelle** (quelques lignes), plus un test de bout en bout :

- lecture : colonne manquante → `SchemaValidationError` qui liste les colonnes ;
- D2 : une ligne `planned = 0` disparaît, les autres restent ;
- D1 : `late_30 = −1` → `NaN` sur ce champ **et le reste de la ligne intact** ;
- D4 : `late_60 > late_30` → seul `late_60` invalidé ; `late_15 > run` → 15, 30 et 60 invalidés ;
- D5 : durée 0 → médiane de la liaison ;
- D6 / D7 / D8 : un cas par règle, plus la renormalisation (somme 98 → 100) ;
- ratio de sommes : deux liaisons (10 trains / 50 % et 1 000 trains / 10 %) → 105 / 1 010 et non 30 % ;
- ratio sur paires valides : un mois avec `late_15 = NaN` est exclu du numérateur **et** du dénominateur ;
- D4bis : une ligne de janvier–mars 2025 → `late_30` et `late_60` passent à `NaN`, le reste intact ;
- événements : mois documenté confirmé / non confirmé ; candidat non documenté signalé mais non exclu ;
- ajustement durée : pente connue sur données synthétiques ; corrélation résiduelle ≈ 0 ;
- idempotence : deux exécutions → mêmes fichiers.

---

## 10. Définition de « terminé »

- [ ] `uv run python scripts/build_dataset.py --source …` produit les 4 sorties et le rapport.
- [ ] Le rapport qualité reproduit les compteurs de l'exécution du 20/10 sur le même export.
- [ ] Toutes les règles R01–R20 et décisions D1–D10 sont testées ; couverture ≥ 90 %.
- [ ] Docstrings Google, type hints, `ruff check` propre, logs debug / erreurs.
- [ ] `DATASHEET.md` mis à jour (chiffres, questions ouvertes tranchées).
- [ ] Les interfaces du §7 sont validées avec le responsable frontend.

## Glossaire

- **Ratio de sommes** : $\sum \text{num} / \sum \text{den}$, équivalent à une moyenne pondérée des taux.
- **Seuil composite** : seuil de retard SNCF dépendant de la durée (5 / 10 / 15 min).
- **Manquant déguisé** : valeur stockée (souvent 0) pour une grandeur qui n'existe pas.
- **Invalidation par champ** : mise à `NaN` d'une seule mesure fautive, le reste de la ligne étant conservé.
- **z-score robuste** : écart à la médiane divisé par 1,4826 × MAD, insensible aux extrêmes.
