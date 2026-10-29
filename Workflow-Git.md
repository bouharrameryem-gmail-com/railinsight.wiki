# Workflow Git

## Objectif

Utiliser Git et GitHub pour suivre les modifications, répartir le travail, faciliter la revue du code et conserver un historique compréhensible du projet.

## 1. Créer une Issue

Avant de commencer une tâche importante, créer une Issue décrivant :
- Le problème ou l'objectif.
- Le contexte et les fichiers concernés.
- Le résultat attendu.
- Les critères permettant de vérifier que le travail est terminé.

Attribuer la tâche à un membre du groupe et ajouter les labels pertinents.

## 2. Créer une branche

Créer une branche dédiée à la tâche à partir de la branche principale à jour.

```bash
git switch main
git pull origin main
git switch -c type/description-courte
```

Exemples de noms :
- `analysis/retards-moyens`
- `feature/visualisation`
- `fix/gestion-valeurs-manquantes`
- `docs/workflow-git`

Adapter le préfixe au type de travail.

## 3. Enregistrer les modifications

```bash
git status
git add chemin/du/fichier
git commit -m "type(portée): description courte"
```

Les commits doivent correspondre à des modifications cohérentes et avoir un message explicite
(format détaillé dans [Conventions de développement](Conventions-de-développement)).

## 4. Publier la branche
Avant de publier il faut vous rassurer de jouer les commandes uv pour que votre commit passe la ci (la parti qui vérifie le lintint et le format). Pour ce faire confert la page suivante [Mémo Git et uv](https://github.com/bouharrameryem-gmail-com/railinsight/wiki/M%C3%A9mo-Git#ruff-linting-and-format). **Cela vous évitera d'être frustrer par un échec du pipeline**

```bash
git push -u origin type/description-courte
```

## 5. Ouvrir une Pull Request

Sur GitHub :
- Décrire les modifications apportées.
- Expliquer leur motivation.
- Indiquer les tests ou vérifications réalisés.
- Lier l'Issue correspondante, par exemple avec `Closes #12`.
- Demander une revue à un autre membre du groupe.

## 6. Revue et fusion

Avant la fusion :
- Vérifier que le code est compréhensible.
- Vérifier les résultats et les tests pertinents.
- Résoudre les commentaires de revue.
- Vérifier que la modification ne contredit pas les décisions documentées.

Fusionner la Pull Request lorsque les vérifications sont terminées.

## 7. Après la fusion

Mettre à jour sa branche locale avant de commencer une nouvelle tâche.

```bash
git switch main
git pull origin main
```

## Règle générale

Éviter de travailler directement sur `main`. Les exceptions éventuelles doivent être explicites et acceptées par le groupe.