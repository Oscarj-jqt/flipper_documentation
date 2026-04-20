# UC-01 — Démarrer une partie (Start Game)

## Objectif
Permettre au front de démarrer une partie de flipper :
- créer ou réutiliser un joueur (`Player`) via son `pseudo`
- créer une room ou rejoindre une room existante (`Room`)
- créer une partie en cours (`Game` en `PLAYING`, `score=0`)
- enregistrer un événement initial (`GameEvent` de type `GAME_STARTED`)

## Endpoint
### HTTP
- `POST /games/start`

## Requête (request body)
Champs :
- `pseudo` : pseudo du joueur
- `mode` (`"solo"` ou `"1v1"`) : mode de jeu
- `room_code` : code room à rejoindre

Exemple :
```json
{
  "pseudo": "oscar",
  "mode": "solo",
  "room_code": null
}
```

## Réponse
Le backend renvoie les identifiants nécessaires au front pour la suite :

Exemple :
```json
{
  "player_id": 1,
  "room_code": "A1B2C3",
  "game_id": 10,
  "event_id": 100
}
```

## Flux (étapes)
1. Chercher le player par `pseudo`
   - si trouvé : réutilisé
   - sinon : création dans `players`
2. Room
   - si `room_code` fourni : recherche par code (`rooms.code`)
     - si introuvable : erreur
   - sinon : création d’une room (code généré)
3. Game
   - création d’une `game` liée à la room (`games.room_id`)
   - status = `playing`, score = `0`
4. Event initial
   - création d’un `game_event` (`GAME_STARTED`, `points=0`


## Tests
- `tests/test_start_game_usecase.py`
  - start solo nouveau pseudo
  - start solo pseudo existant (réutilisation player)
  - start avec `room_code` existant (réutilisation room)
  - start avec `room_code` inexistant (erreur)
  - création de l’event `GAME_STARTED`