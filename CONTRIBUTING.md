# Règles de travail de l'équipe

## Branches
- `main` : version stable pour la démo. On n'y pousse jamais directement.
- `develop` : intégration. On n'y pousse jamais directement non plus.
- Une branche par fonctionnalité, créée depuis `develop` :
  - `feature/a-...` pour le Binôme A, `feature/b-...` pour le Binôme B
  - `fix/...` pour une correction, `chore/...` pour la configuration

## Commits
Format : `type: message court` avec feat, fix, docs, chore ou test.
Exemple : `feat: ajoute l'entité DossierMedical`
Chaque commit est fait avec son propre compte Git.

## Pull Requests
- Toute fusion dans `develop` passe par une Pull Request.
- Elle est relue et approuvée par l'autre binôme avant le merge.

## Migrations Doctrine
1. `git pull` avant de lancer `make:migration`.
2. Une seule personne génère la migration d'un lot d'entités.
3. En cas de conflit de migrations : supprimer la sienne et la régénérer.

## À ne jamais commiter
`.env.local`, `vendor/`, `var/`, `public/uploads/`, clés (`*.pem`, `*.key`)
et secrets de production.

## Fichiers de l'autre binôme
On ne modifie pas ses classes (par exemple `User`) sans l'avoir prévenue.