# Base de données — Schéma (MVP)

Ce document décrit le schéma MySQL minimal utilisé par le backend Flipper (MVP).

## Tables (résumé)

### `players`
- stocke les joueurs 

Colonnes :
- `id` (PK)
- `pseudo` (UNIQUE)
- `created_at`

### `rooms`
- représente un “salon”/contexte de jeu (utile pour le WS, et pour regrouper une partie)

Colonnes :
- `id` (PK)
- `code` (UNIQUE)
- `mode` (`solo` / `1v1`)
- `status` (`waiting` / `playing` / `finished`)
- `created_at`

### `games`
- représente une session de jeu d’un player, rattachée à une room

Colonnes :
- `id` (PK)
- `match_id` (nullable, futur 1v1 structuré)
- `player_id` (FK -> players.id)
- `room_id` (FK -> rooms.id)
- `mode`
- `score`
- `status` (`playing` / `finished`)
- `started_at`
- `finished_at` (nullable)

### `game_events`
- stocke les événements d’une partie (scoring, bonus, start, etc.)

Colonnes :
- `id` (PK)
- `game_id` (FK -> games.id)
- `type`
- `points`
- `occured_at`

## Relations
- `games.player_id -> players.id`
- `games.room_id -> rooms.id`
- `game_events.game_id -> games.id`

## Scripts SQL (ordre)
Les scripts sont versionnés et doivent être exécutés dans cet ordre :

1. `001_create_players.sql`
2. `002_create_rooms.sql`
3. `003_create_games.sql`
4. `004_create_game_events.sql`

## Création de la base (via Docker)
Depuis `back/` :

```bash
docker compose up -d
docker compose logs db
```

Si vous avez modifié les scripts SQL et que vous voulez repartir de zéro :

```bash
docker compose down -v
docker compose up -d --build
```

## Vérification rapide
Exemples de requêtes de debug :

```sql
SHOW TABLES;
SELECT COUNT(*) FROM players;
SELECT COUNT(*) FROM rooms;
SELECT COUNT(*) FROM games;
SELECT COUNT(*) FROM game_events;
```