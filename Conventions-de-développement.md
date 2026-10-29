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

## Évolution des conventions

Toute nouvelle convention doit être discutée par le groupe et documentée ici.