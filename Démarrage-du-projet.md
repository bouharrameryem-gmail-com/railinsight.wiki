# Démarrage du projet

> Installer, configurer et lancer RailInsight en local. Voir aussi le `README.md` du dépôt.

## 1. Prérequis

- Python ≥ 3.14
- [uv](https://docs.astral.sh/uv/) (gestionnaire d'environnement et de dépendances)
- Git

## 2. Récupérer le projet

```bash
git clone https://github.com/bouharrameryem-gmail-com/railinsight.git
cd railinsight
uv sync
```

`uv sync` crée l'environnement `.venv` et installe le package `railinsight` en mode éditable,
ce qui permet de l'importer dans les notebooks et les tests.

Le fichier de données `data/raw/regularite-mensuelle-tgv-aqst.csv` est fourni dans le dépôt.
Pour le mettre à jour, voir la section « Maintenance » de `DATASHEET.md`.

## 3. Configuration

Les paramètres vivent dans `config/defaut.yaml`, une section par analyse :

| Section | Rôle |
|---|---|
| `graine` | Graine aléatoire commune |
| `chemins` | Chemin du CSV, des données traitées et des modèles (relatifs à la racine) |
| `score_fiabilite` | Q4 : période, seuil de trains, poids, plafonds, taille des classements (validée au chargement, mais **aucun module ne la lit encore** : le module Q4 utilise des valeurs par défaut codées en dur) |
| `liaisons_fiabilite` | Q1 : fenêtre COVID exclue de la tendance, taille du classement. **Seulement sur la branche `analysis/question1`**, pas encore dans `main` |

Les valeurs sont vérifiées au chargement : une valeur invalide lève `ConfigInvalide` en nommant
la clé fautive.

```python
from railinsight.config import charger_config

cfg = charger_config()
cfg.score_fiabilite.poids
```

**Surcharger sans modifier le fichier par défaut** : créer un YAML qui ne contient que les clés à
changer, puis le désigner par la variable `RAILINSIGHT_CONFIG` (chemin relatif à la racine) :

```bash
# essai.yaml
score_fiabilite:
  poids: 0.7
```

Ce mécanisme charge et valide la surcharge ; une analyse n'en tient compte que si son code
lit `charger_config()` (ce n'est pas encore le cas du module Q4).

```powershell
$env:RAILINSIGHT_CONFIG = "essai.yaml"   # PowerShell
```

```bash
export RAILINSIGHT_CONFIG=essai.yaml     # bash
```

Ajouter une section pour sa question : une dataclass dans `src/railinsight/config.py` et la
section de même nom dans `config/defaut.yaml` (voir `ScoreFiabilite` ; `LiaisonsFiabilite` existe sur
la branche `analysis/question1`).

## 4. Lancer l'application

```bash
uv run streamlit run app.py
```

L'application s'ouvre sur <http://localhost:8501>. La navigation est déclarée dans `app.py`
(voir [Créer sa page d'analyse dans RailInsight](Créer-sa-page-d'analyse-dans-RailInsight)).

## 5. Notebooks

```bash
uv run jupyter lab
```

Partir de `notebooks/notebook_example.ipynb` : paramètres lus par `charger_config()`, données lues
par `lire_donnees(cfg.chemins.donnees)` puis `nettoyer_regularite()`. Ainsi, le notebook et
l'application donnent les mêmes chiffres.

## 6. Qualité : lint, format, tests

À lancer avant chaque push (la CI fait les mêmes vérifications) :

```bash
uv run ruff check --fix .
uv run ruff format .
uv run pytest
```

Couverture : `uv run pytest --cov=railinsight --cov-report=term-missing`.

## 7. Problèmes fréquents

| Symptôme | Cause | Solution |
|---|---|---|
| `uv sync` échoue sous Windows : « le processus ne peut pas accéder au fichier … streamlit.exe » | Une application Streamlit tourne encore | Arrêter Streamlit (Ctrl+C dans son terminal), puis relancer `uv sync` |
| `ModuleNotFoundError: No module named 'railinsight'` | Package non installé (souvent après un `uv sync` interrompu) | Relancer `uv sync` |
| `ConfigInvalide: clé inconnue …` | Faute de frappe dans un YAML | Corriger la clé indiquée dans le message |
| Le clone du wiki échoue sous Windows (`invalid path`) | Un nom de page contient `:` | Renommer la page sur GitHub (déjà fait pour « Bonnes pratiques ») |
