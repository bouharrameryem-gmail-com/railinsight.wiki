# Mémo Git
## Ruff linting and format
```bash
# 1. Automatically fix linting issues Ruff can safely resolve
uv run ruff check --fix .

# 2. Automatically format your Python code
uv run ruff format .

# 3. Check whether any linting issues remain
uv run ruff check .

# 4. Verify formatting without changing files
uv run ruff format --check .
```

## Vérifier l'état du dépôt

```bash
git status
git branch
git log --oneline --graph --decorate -15
```

## Mettre à jour la branche principale

```bash
git switch main
git pull origin main
```

## Créer une branche

```bash
git switch -c analysis/ma-tache
```

## Préparer un commit

```bash
git status
git diff
git add chemin/du/fichier
git diff --staged
git commit -m "analysis: décrire le changement"
```

## Envoyer ses modifications

```bash
git push -u origin analysis/ma-tache
```

## Récupérer les changements de la branche principale

Depuis sa branche de travail :

```bash
git fetch origin
git merge origin/main
```

Résoudre les conflits éventuels, vérifier les modifications puis tester le code.

## Annuler des modifications locales non validées

Pour abandonner les modifications d'un fichier :

```bash
git restore chemin/du/fichier
```

Attention : les modifications non enregistrées de ce fichier seront perdues.

## Retrouver un commit

```bash
git log --oneline
git show HASH_DU_COMMIT
```

## Bonnes pratiques

- Vérifier `git status` avant toute opération importante.
- Examiner les différences avant un commit.
- Ne pas utiliser `git push --force` sans comprendre les conséquences et sans coordination avec le groupe.
- Ne pas utiliser `git reset --hard` sans avoir vérifié que les changements à supprimer ne sont plus nécessaires.
- Ne jamais confondre `git fetch`, qui récupère les informations distantes, et `git pull`, qui les récupère puis les intègre à la branche courante.