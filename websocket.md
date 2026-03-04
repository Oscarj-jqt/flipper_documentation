# Test WebSocket (Docker)

## Endpoint
- `GET /ws`
- URL (host) : `ws://localhost:${APP_PORT}/ws` (ex: `ws://localhost:8080/ws`)

## 0) Test automatisé (Go)
Avant de tester via Docker, tu peux valider rapidement le handler WebSocket avec un test fonctionnel Go.

Depuis `back/` :

```bash
go test ./internal/transport/ws -v
```

Attendu :
- `PASS` / `ok ...`
- le test valide qu’au moins **2 clients** reçoivent un message en **broadcast**.

## 1) Démarrer
Depuis `back/` 

```bash
docker compose up --build -d
docker compose ps
```

Voir les logs du backend :

```bash
docker logs -f flipper_backend
```

Attendu côté logs (au moment des connexions) :
- connexion / déconnexion
- erreurs éventuelles

## 2) Se connecter avec wscat (dans Docker)
On lance `wscat` via un conteneur Node, sur le réseau du compose (recommandé sous Windows) :

```bash
docker run --rm -it --network back_flipper_net node:20-alpine sh -lc "npm i -g wscat && wscat -c ws://backend:8080/ws"
```

Attendu :
- `Connected (press CTRL+C to quit)`

## 3) Test “echo” (JSON)
Dans `wscat`, envoyer :

```json
{"type":"echo","payload":{"hello":"world"}}
```

Attendu :
- une réponse en retour (echo) sur le client (`< ...`)
- côté serveur : un log “received …” + pas d’erreur

