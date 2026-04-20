# Gestion Git du projet Flipper

## Architecture des repositories

Le projet Flipper est organisé en plusieurs repositories distincts :

- Flipper_back → Backend (Go ou Node.js, WebSocket, logique serveur)
- Flipper_front → Frontend (Three.js, interface utilisateur)
- Flipper_documentation → Documentation technique et fonctionnelle
- Flipper_Center → Repository central regroupant les autres via Git Submodules


## Structure du repository central

Flipper_Center contient les autres repositories sous forme de submodules Git.

Structure :

Flipper_Center
 ├── back/   → Flipper_back
 ├── front/  → Flipper_front
 └── docs/   → Flipper_documentation

Le repository central ne contient pas directement le code du back et du front.
Il contient des références vers des commits précis de chaque repository.

La mise à jour de ces références est automatisée via GitHub Actions.


## Cloner le projet correctement

Pour cloner l’ensemble du projet :

git clone --recurse-submodules https://github.com/fouuuadi/Flipper_Center.git

Si le projet a déjà été cloné sans les submodules :

git submodule init
git submodule update


# Workflow de travail

## Principe général

Chaque repository (back, front, documentation) est développé indépendamment.
Le repository central est mis à jour automatiquement par CI/CD à chaque push sur main.
Il n’est plus nécessaire de mettre à jour manuellement les submodules dans Flipper_Center.


## Modifier le backend

cd back
git checkout -b feature/nom-feature

Développement :

git add .
git commit -m "feat: description de la feature"
git push origin feature/nom-feature

Créer ensuite une Pull Request vers main.

Après merge :
GitHub Actions met automatiquement à jour le submodule back dans Flipper_Center.


## Modifier le frontend

cd front
git checkout -b feature/nom-feature

git add .
git commit -m "feat: description de la feature"
git push origin feature/nom-feature

Créer une Pull Request.

Après merge :
Le submodule front est mis à jour automatiquement dans Flipper_Center.


## Modifier la documentation

cd docs
git checkout -b feature/nom-feature
git add .
git commit -m "docs: mise à jour documentation"
git push origin feature/nom-feature

Après merge :
Le submodule docs est mis à jour automatiquement.


## Ce qu’il ne faut plus faire

Ne plus faire :

cd ..
git add back
git commit -m "Update back submodule"
git push

La mise à jour du repository central est automatisée.


## Gestion des branches

- Toujours créer une branche claire pour chaque fonctionnalité :
  git checkout -b feature/nom-feature

- Ne jamais travailler directement sur la branche principale main.
- Toujours passer par une Pull Request.
- Une relecture est recommandée avant merge.


## Gestion avec GitHub Projects

Nous utilisons GitHub Projects pour organiser et suivre l’avancement du projet.

### Colonnes

- Backlog
- To Do
- In Progress
- In Review
- Done
- Bugs


## Méthodologie

1. Toute fonctionnalité ou bug est créé sous forme d’Issue.
2. Une branche est créée à partir de cette issue.
3. Une Pull Request est ouverte.
4. Après validation, la PR est merge.
5. Le repository central est automatiquement mis à jour.


## Points importants concernant les submodules

- Ne jamais modifier directement un submodule depuis Flipper_Center.
- Toujours travailler dans le repository concerné (back, front, docs).
- Vérifier l’état des submodules :

git submodule status


## Résumé architecture

Chaque repository est autonome.
Flipper_Center sert de point d’intégration global synchronisé automatiquement.
