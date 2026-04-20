# Architecture — Backend Python FastAPI

Ce document décrit l’architecture du backend Go du projet **Flipper** en s’appuyant sur les principes de la **Clean Architecture**.

Source d’inspiration :  
https://medium.com/@omidahn/clean-architecture-in-go-golang-a-comprehensive-guide-f8e422b7bfae


## Objectifs

- **Séparer** le système en couches, chacune avec sa responsabilité.
- Respecter la règle de dépendance : les **couches externes dépendent des couches internes** (jamais l’inverse).
- **Encapsuler** l’implémentation : le code métier ne dépend pas des frameworks, de la base de données ou du transport.


## Règle de dépendance

**Transport / Infrastructure → Usecase / Repository (contrats) → Domain**

- Le **Domain** ne dépend de rien.
- Les **Usecases** dépendent du Domain et des **contrats** (interfaces).
- L’**Infrastructure** implémente les contrats (DB, config, etc.).
- Le **Transport** (HTTP/WS) appelle les usecases et traduit les entrées/sorties (DTO).


## Arborescence

```text
back/
  cmd/
    server/
      main.go
  internal/
    domain/
      user.go
    usecase/
      user_usecase.go
    repository/
      user_repository.go
    infrastructure/
      config/
      db/
        user_repo.go
    transport/
      http/
  go.mod
```


## Description des couches

### 1) `cmd/` — Point d’entrée de l’application
**Rôle :** démarrer l’application et assembler les dépendances.

- `cmd/server/main.go` :
  - charge la configuration
  - initialise les dépendances
  - lance le serveur

Pas de logique métier ici

### 2) `internal/domain/` — Cœur métier (entités)
**Rôle :** définir les **entités** et types métier.

- Contient des structures simples comme `User` et des règles métier purement internes si nécessaire.
- Ne dépend d’aucun framework, DB ou transport.


### 3) `internal/usecase/` — Cas d’usage
**Rôle :** orchestrer le métier selon les besoins de l’application.

- Implémente les opérations métier (ex: `StartGame`, `CreateUser`...).
- Appelle des contrats définis dans `internal/repository/` (ex: `UserRepository`).


### 4) `internal/repository/` — Contrats (interfaces)
**Rôle :** définir les **interfaces** nécessaires aux usecases.

- Exemple : `UserRepository` (CRUD, queries…)
- Les usecases dépendent de ces interfaces, pas des implémentations.

Les implémentations concrètes (PostgreSQL, etc.) sont dans `infrastructure/` !


### 5) `internal/infrastructure/` — Détails techniques
**Rôle :** intégrer les systèmes externes et fournir des implémentations concrètes.

- `infrastructure/db/` : implémentation des repositories (ex: PostgreSQL)
- `infrastructure/config/` : chargement de configuration (.env, variables d’environnement…)

Cette couche dépend des libs externes.


### 6) `internal/transport/http/` — Entrée/Sortie HTTP
**Rôle :** exposer l’API HTTP, recevoir les requêtes et appeler les usecases.

- handlers, routes, middlewares
- aucun accès direct à la DB 

Plus tard, une couche `transport/ws/` pourra exister pour les WebSockets.
