
# Gestion Git du projet Flipper

## Architecture des repositories

Le projet Flipper est organisé en plusieurs repositories distincts :

- Flipper_back → Backend (GO ou Node.js, WebSocket, logique serveur)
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


## Cloner le projet correctement

Pour cloner l’ensemble du projet :

git clone --recurse-submodules https://github.com/fouuuadi/Flipper_Center.git

Si le projet a déjà été cloné sans les submodules :

git submodule init
git submodule update


## Workflow de travail

### Modifier le backend

cd back

Créer une branche :

git checkout -b feature/nom-feature

Développer puis :

git add .
git commit -m "Ajout nouvelle feature"
git push

Ensuite, mettre à jour le pointeur dans le repository central :

cd ..
git add back
git commit -m "Update back submodule"
git push


### Modifier le frontend

cd front
git checkout -b feature/nom-feature
git add .
git commit -m "Ajout nouvelle feature"
git push

Puis mettre à jour le repository central :

cd ..
git add front
git commit -m "Update front submodule"
git push


## Gestion des branches

- Toujours créer une branche claire pour chaque fonctionnalité :
  git checkout -b feature/nom-feature

- Ne jamais travailler directement sur la branche principale main.
- Toujours créer une Pull Request sur GitHub pour validation avant fusion.
- Une relecture par au moins un autre membre est recommandée avant merge.


## Gestion avec GitHub Projects

Nous utilisons GitHub Projects pour organiser et suivre l’avancement du projet Flipper.

### Colonnes du tableau

- Backlog  
  Idées et tâches identifiées mais non planifiées.

- To Do  
  Tâches prêtes à être développées.

- In Progress  
  Tâches en cours de développement.

- In Review  
  Tâches terminées, en attente de validation.

- Done  
  Tâches validées et intégrées.

- Bugs  
  Problèmes identifiés à corriger.


## Méthodologie de travail

1. Toute nouvelle fonctionnalité ou bug est ajouté dans le tableau GitHub Projects.
2. Une tâche passe en In Progress lorsqu’un membre commence à travailler dessus.
3. Une Pull Request est créée à la fin du développement.
4. Après validation, la tâche passe en Done.
5. Les bugs suivent le même cycle.


## Points importants concernant les submodules

- Toujours mettre à jour le repository central après modification d’un submodule.
- Ne jamais modifier directement le code d’un submodule depuis Flipper_Center sans être positionné dans le dossier du submodule.
- Vérifier l’état des submodules :

git submodule status
