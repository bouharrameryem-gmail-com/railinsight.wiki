# Wiki — Créer sa page d'analyse dans RailInsight

> Pour les membres de l'équipe : Michelle (Q1), Éric (Q2), Meryem (Q4).  
> Bachelard (Q3) a déjà livré sa page — elle sert de référence concrète.

---

## Table des matières

1. [Architecture en deux minutes](#1-architecture-en-deux-minutes)
2. [Créer sa page — guide pas à pas](#2-créer-sa-page--guide-pas-à-pas)
3. [Enregistrer la page dans la navigation](#3-enregistrer-la-page-dans-la-navigation)
4. [Données disponibles](#4-données-disponibles)
5. [Composants réutilisables](#5-composants-réutilisables)
6. [Thème et couleurs](#6-thème-et-couleurs)
7. [Gérer l'état Streamlit (widgets, cache)](#7-gérer-létat-streamlit-widgets-cache)
8. [Tester sa page](#8-tester-sa-page)
9. [Checklist avant PR](#9-checklist-avant-pr)

---

## 1. Architecture en deux minutes

```
app.py                          ← point d'entrée unique (ne pas modifier sans raison)
src/railinsight/
  ui/
    pages/
      q3.py                     ← votre page va ici, ex: q1_unreliable_routes.py
    base_page.py                ← classe abstraite dont votre page hérite
    providers.py                ← get_provider() → DataProvider (singleton)
    state/base_state.py         ← PageState : isole les clés de widgets par page
    components/                 ← composants réutilisables (voir §5)
    theme/tokens.py             ← couleurs et espacements (voir §6)
  interfaces/data_protocols.py  ← contrat de données (ce que DataProvider garantit)
  adapters/
    fake_data_provider.py       ← données synthétiques pour dev et tests
    backend_adapter.py          ← vraies données SNCF en production
```

**Règle d'or** : votre page ne parle qu'à `DataProvider`. Jamais aux fichiers CSV
directement, jamais au backend. Le provider est injecté — vous n'en créez pas vous-même.

---

## 2. Créer sa page — guide pas à pas

### 2.1 Créer le fichier

```
src/railinsight/ui/pages/q1_unreliable_routes.py   # Q1 Michelle
src/railinsight/ui/pages/q2_departure_stations.py  # Q2 Éric
src/railinsight/ui/pages/q4_reliability_map.py     # Q4 Meryem
```

### 2.2 Structure minimale

```python
"""Page Q1 — Liaisons les moins fiables.

Répond à : quelles liaisons TGV sont structurellement les moins ponctuelles ?
"""
from __future__ import annotations

import streamlit as st

from railinsight.ui.base_page import BasePage
from railinsight.ui.components.kpi_card import kpi_row
from railinsight.ui.providers import get_provider
from railinsight.ui.state.base_state import PageState
from railinsight.ui.theme.tokens import QUESTION_COLORS


class Q1Page(BasePage):
    question_number = 1
    question_title = "Quelles liaisons sont les moins fiables ?"
    author = "Michelle"

    def __init__(self) -> None:
        super().__init__(provider=get_provider())
        self._state = PageState(page_key="q1")

    def _render_key_figures(self) -> None:
        kpi_row([
            {"label": "Liaisons analysées", "value": "—"},
            {"label": "Taux retard > 15 min (médiane)", "value": "—"},
        ])

    def _render_body(self) -> None:
        st.info("Analyse à venir.")

    def _render_method_box(self) -> None:
        with st.expander("Méthode et limites", expanded=False):
            st.markdown("Description de la méthode ici.")


# Point d'entrée appelé par Streamlit
Q1Page().render()
```

### 2.3 Ordre d'appel garanti par `BasePage.render()`

```
_render_header()       ← automatique, ne pas redéfinir
_render_key_figures()  ← 2–4 métriques accroche (obligatoire)
_render_controls()     ← filtres / formulaires (optionnel, défaut : rien)
_render_body()         ← graphiques, tables, texte (obligatoire)
_render_method_box()   ← expander méthode (optionnel, défaut : placeholder)
_render_sources()      ← pied de page source SNCF — automatique
```

### 2.4 Ajouter des filtres

Redéfinissez `_render_controls()`. Utilisez `st.form` pour grouper les widgets
et éviter les rechargements intempestifs :

```python
def _render_controls(self) -> None:
    with st.form(key="q1_params"):
        exclusion = exclusion_filter(key_prefix=self._state.page_key)
        submitted = st.form_submit_button("Appliquer", type="primary")

    if submitted:
        with st.spinner("Calcul…"):
            results = _run_analysis(...)  # fonction cachée, voir §7
        self._state.set("results", results)
        st.rerun()  # IMPORTANT : force le rechargement pour que les KPIs se mettent à jour
```

> **Pourquoi `st.rerun()` ?**  
> `BasePage` appelle `_render_key_figures` *avant* `_render_controls`.  
> Sans rerun, les KPIs affichent encore les anciennes valeurs jusqu'au prochain clic.  
> `st.rerun()` lève `RerunException` (sous-classe de `BaseException`, pas `Exception`)
> — ne pas la capturer dans un `except Exception`.

---

## 3. Enregistrer la page dans la navigation

Ouvrez `app.py` et décommentez le bloc de votre question :

```python
# Q1 — Michelle
st.Page(
    "src/railinsight/ui/pages/q1_unreliable_routes.py",
    title="Q1 — Liaisons peu fiables",
    icon=":material/trending_down:",
),
```

Les icônes disponibles : [Material Symbols](https://fonts.google.com/icons).  
Exemples : `:material/map:`, `:material/bar_chart:`, `:material/analytics:`.

Mettez aussi à jour le lien dans `src/railinsight/ui/pages/home.py`
(cherchez le dictionnaire `_PAGES` et ajustez `page_path`).

---

## 4. Données disponibles

Toutes les méthodes renvoient des DataFrames pandas. Pas de lecture de fichiers
dans vos pages — tout passe par `self._provider`.

### 4.1 `load_clean_monthly()` — une ligne = un mois × une liaison

| Colonne | Type | Description |
|---|---|---|
| `date` | Period (M) | Mois (ex : `2023-06`) |
| `route` | str | `"PARIS GARE DE LYON → MARSEILLE ST CHARLES"` |
| `departure` | str | Gare de départ |
| `arrival` | str | Gare d'arrivée |
| `trains_planned` | int | Trains programmés |
| `trains_cancelled` | int | Trains annulés |
| `trains_run` | int | Trains effectivement circulés |
| `late15_trains` | int | Trains arrivés avec > 15 min de retard |
| `late30_trains` | int | Trains arrivés avec > 30 min de retard |
| `late60_trains` | int | Trains arrivés avec > 60 min de retard |
| `late_arrival_trains` | int | Trains arrivés en retard (toute durée) |
| `trip_duration_min` | int | Durée nominale du trajet (minutes) |
| `is_exceptional` | bool | Mois exceptionnel (grève, Covid…) |
| `event_type` | str \| None | `"strike"`, `"covid"`, ou `None` |
| `mean_delay_when_late` | float | Retard moyen (minutes) quand retardé |

### 4.2 `compute_route_features(data, exclusion, min_months, adjust_duration)` — une ligne = une liaison

| Colonne | Description |
|---|---|
| `route` | Identifiant de liaison |
| `departure` / `arrival` | Gares |
| `n_months` | Nombre de mois valides |
| `trains_run_total` | Total de trains effectués |
| `trip_duration_min` | Durée médiane |
| `cancellation_rate` | Taux d'annulation |
| `late15_rate` | Taux retard > 15 min |
| `late30_rate` | Taux retard > 30 min |
| `late60_rate` | Taux retard > 60 min |
| `severe_share` | Part des > 30 min parmi les > 15 min |
| `extreme_share` | Part des > 60 min parmi les > 15 min |
| `volatility` | Écart-type mensuel du taux de retard |
| `volatility_cv` | Coefficient de variation de la volatilité |
| `late_arrival_rate` | Taux d'arrivée en retard (toute durée) |
| `mean_delay_when_late` | Retard moyen pondéré (minutes) |

Paramètre `exclusion` :
- `"known"` (défaut) — exclut les mois exceptionnels documentés (grèves, Covid)
- `"none"` — garde tout
- `"data"` — exclut les outliers statistiques

### 4.3 `load_network_monthly()` — agrégats réseau par mois

Colonnes : `date`, `cancellation_rate`, `late15_rate`, `late30_rate`,
`mean_delay_when_late`.

### 4.4 `load_known_events()` — mois exceptionnels

Colonnes : `month` (str `"YYYY-MM"`), `event` (description), `type`
(`"strike"` ou `"covid"`).

---

## 5. Composants réutilisables

Importez toujours depuis le module directement, pas depuis `__init__` :

```python
from railinsight.ui.components.kpi_card import kpi_card, kpi_row
from railinsight.ui.components.chart_container import chart_container
from railinsight.ui.components.data_table import data_table
from railinsight.ui.components.filters import exclusion_filter, min_months_filter, duration_adjust_toggle
from railinsight.ui.components.insight_box import insight_box
from railinsight.ui.components.method_box import method_box
from railinsight.ui.components.warnings import small_sample_warning, missing_data_warning
from railinsight.ui.components.ranking_chart import ranking_chart
from railinsight.ui.components.route_map import route_map
```

---

### `kpi_row` — rangée de métriques accroche

```python
kpi_row([
    {"label": "Liaisons analysées", "value": "312"},
    {"label": "Taux retard moyen", "value": "23,4 %", "delta": "+1,2 pt"},
    {"label": "Liaison la pire", "value": "Paris → Marseille",
     "help": "Basé sur late15_rate sur 5 ans."},
])
```

---

### `chart_container` — encapsule tout graphique Plotly

```python
import plotly.express as px
fig = px.bar(df, x="route", y="late15_rate")
chart_container(
    fig,
    title="Les 15 liaisons les plus souvent en retard",
    how_to_read="Chaque barre représente le taux de trains arrivés avec plus de 15 min de retard.",
    caption="Hors mois exceptionnels (grèves, Covid).",
)
```

---

### `ranking_chart` — classement horizontal (idéal Q1 et Q2)

```python
from railinsight.ui.components.ranking_chart import ranking_chart

ranking_chart(
    df=features,           # DataFrame avec au moins label_col et metric_col
    label_col="route",     # colonne des étiquettes (noms des liaisons ou gares)
    metric_col="late15_rate",
    title="Liaisons les moins fiables",
    top_n=15,
    ascending=False,       # False = les plus hautes valeurs en premier
    format_as_pct=True,    # affiche "23,4 %" au lieu de "0.234"
    how_to_read="Taux de trains arrivés avec plus de 15 min de retard.",
    show_top_n_slider=True,
    key="q1_top_n",        # clé unique pour le slider
)
```

---

### `route_map` — carte géographique des liaisons (idéal Q4)

```python
from railinsight.ui.components.route_map import route_map

route_map(
    routes=["PARIS GARE DE LYON → MARSEILLE ST CHARLES", ...],
    labels=[0, 1, 0, ...],   # entier par liaison (cluster ou catégorie)
    k=2,
    label_names={0: "Fiable", 1: "Peu fiable"},
    title="Carte de fiabilité des liaisons",
    how_to_read="La couleur indique le profil de ponctualité de la liaison.",
)
```

Pour une valeur continue (score de 0 à 1 par exemple), convertissez en
categories avant d'appeler `route_map` (ex : tertiles → labels 0/1/2).

---

### `data_table` — tableau filtrable

```python
from railinsight.ui.components.data_table import data_table

data_table(
    df=features[["route", "late15_rate", "cancellation_rate"]],
    title="Détail par liaison",
    column_config={
        "late15_rate": st.column_config.NumberColumn("Retard > 15 min", format="%.1f %%"),
    },
)
```

---

### `insight_box` — encadré mise en évidence

```python
from railinsight.ui.components.insight_box import insight_box

insight_box(
    "La liaison Paris–Marseille affiche un taux de retard de 34 %, "
    "soit 11 points au-dessus de la médiane réseau.",
    icon="💡",
)
```

---

### `exclusion_filter`, `min_months_filter`, `duration_adjust_toggle`

```python
from railinsight.ui.components.filters import (
    exclusion_filter, min_months_filter, duration_adjust_toggle
)

# À utiliser à l'intérieur d'un st.form
exclusion = exclusion_filter(key_prefix=self._state.page_key)
min_months = min_months_filter(key_prefix=self._state.page_key)
adjust = duration_adjust_toggle(key_prefix=self._state.page_key)

# Passer ensuite à compute_route_features :
features = self._provider.compute_route_features(
    data=monthly,
    exclusion=exclusion,
    min_months=min_months,
    adjust_duration=adjust,
)
```

---

## 6. Thème et couleurs

```python
from railinsight.ui.theme.tokens import (
    SNCF_RED,           # #E8003D — rouge SNCF (défaut générique)
    QUESTION_COLORS,    # {1: "#003F88", 2: "#FF6B35", 3: "#6A0572", 4: "#2E7D32"}
    COLOR_RELIABLE,     # vert  — bonne ponctualité
    COLOR_MODERATE,     # amber — intermédiaire
    COLOR_DEGRADED,     # rouge — mauvaise ponctualité
)

color = QUESTION_COLORS[self.question_number]  # couleur de votre question
```

Utilisez votre couleur de question pour les accents, titres de graphiques,
bordures de cartes. Cela permet d'identifier visuellement la page d'un coup d'œil.

---

## 7. Gérer l'état Streamlit (widgets, cache)

### Nommage des clés de widgets

Passez toujours `key=self._state.widget_key("mon_widget")`.  
Sans ça, deux pages avec un widget nommé `"top_n"` entrent en conflit.

```python
n = st.slider("Top N", 5, 50, 15, key=self._state.widget_key("top_n"))
```

### Lire / écrire dans la session

```python
self._state.set("results", results_dict)   # écriture
results = self._state.get("results")       # lecture (None si absent)
```

### Mettre en cache les calculs lourds

```python
import streamlit as st

@st.cache_data
def _run_analysis(monthly: pd.DataFrame, exclusion: str, min_months: int) -> dict:
    """Calcul lourd mis en cache — rejoué uniquement si les arguments changent."""
    features = ...
    return {"features": features, "top15": top15}
```

`st.cache_data` sérialise les arguments pour construire la clé de cache.
Un DataFrame passé en argument est comparé par contenu : si les données changent,
le cache est invalidé automatiquement.

---

## 8. Tester sa page

Créez `tests/railinsight/ui/pages/test_q1_page.py` :

```python
from pathlib import Path
from streamlit.testing.v1 import AppTest

_PAGES_DIR = Path(__file__).parents[4] / "src" / "railinsight" / "ui" / "pages"


class TestQ1Page:
    def test_renders_without_exception(self):
        at = AppTest.from_file(str(_PAGES_DIR / "q1_unreliable_routes.py"), default_timeout=60)
        at.run()
        assert not at.exception

    def test_initial_state_shows_kpis(self):
        at = AppTest.from_file(str(_PAGES_DIR / "q1_unreliable_routes.py"), default_timeout=60)
        at.run()
        assert not at.exception
        # Vérifie qu'au moins un élément de contenu est présent
        assert len(at.markdown) > 0 or len(at.info) > 0
```

Lancer les tests :

```bash
uv run pytest tests/railinsight/ui/pages/test_q1_page.py -v
```

Lancer tous les tests du projet :

```bash
uv run pytest
```

---

## 9. Checklist avant PR

```
[ ] Le fichier est dans src/railinsight/ui/pages/
[ ] La page hérite de BasePage et implémente _render_key_figures + _render_body
[ ] question_number, question_title, author sont définis
[ ] La page est décommentée dans app.py
[ ] PageState utilisé pour tous les keys de widgets
[ ] st.cache_data sur les fonctions de calcul lourdes
[ ] Tests dans tests/railinsight/ui/pages/test_qX_page.py
[ ] uv run ruff format . && uv run ruff check . passent sans erreur
[ ] uv run pytest passe sans erreur
```

---

## Référence rapide

| Besoin | Ce qu'il faut utiliser |
|---|---|
| Données mensuelles brutes | `self._provider.load_clean_monthly()` |
| Indicateurs agrégés par liaison | `self._provider.compute_route_features(...)` |
| Agrégats réseau | `self._provider.load_network_monthly()` |
| Métriques accroche | `kpi_row([...])` |
| Graphique Plotly quelconque | `chart_container(fig, title, how_to_read)` |
| Classement horizontal de gares/liaisons | `ranking_chart(df, label_col, metric_col, ...)` |
| Carte géographique des liaisons | `route_map(routes, labels, k, ...)` |
| Tableau filtrable | `data_table(df, title)` |
| Encadré mise en évidence | `insight_box(texte)` |
| Filtres standard | `exclusion_filter`, `min_months_filter`, `duration_adjust_toggle` |
| Couleur de ma question | `QUESTION_COLORS[self.question_number]` |
| Clé de widget unique | `self._state.widget_key("nom")` |
| Stocker résultat d'analyse | `self._state.set("results", ...)` + `st.rerun()` |
