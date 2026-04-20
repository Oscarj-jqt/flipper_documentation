# Transport Layer - Tests HTTP & WebSocket

## Endpoints

### HTTP
- `GET /` - Route racine
- `GET /health` - Health check (retourne `{"status":"ok"}`)

### WebSocket
- `GET /ws` - Connexion WebSocket
- URL (host) : `ws://localhost:${APP_PORT}/ws` (ex: `ws://localhost:8080/ws`)

---

## 1) Tests automatisés (Go)

Avant de tester via Docker, valide rapidement avec les tests unitaires.

Depuis `back/` :

### Tests HTTP
```bash
go test ./internal/transport/http -v
```

Attendu :
- `PASS` / `ok ...`
- Validation des routes `/health` (200 et 405)

### Tests WebSocket
```bash
go test ./internal/transport/ws -v
```

Attendu :
- `PASS` / `ok ...`
- Validation du **broadcast** à au moins **2 clients**

---

## 2) Démarrer le serveur (Docker)

Depuis `back/` :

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

---

## 3) Test WebSocket via Docker (wscat)

Lance `wscat` via un conteneur Node, sur le réseau du compose (recommandé sous Windows) :

```bash
docker run --rm -it --network back_flipper_net node:20-alpine sh -lc "npm i -g wscat && wscat -c ws://backend:8080/ws"
```

Attendu :
- `Connected (press CTRL+C to quit)`

### Test "echo" (JSON)

Dans `wscat`, envoyer :

```json
{"type":"echo","payload":{"hello":"world"}}
```

Attendu :
- Une réponse en retour (echo) sur le client (`< ...`)
- Côté serveur : un log "received …" + pas d'erreur

---

## 4) Test HTTP via curl/browser

### Health check
```bash
curl http://localhost:8080/health
```

Attendu :
```json
{"status":"ok"}
```

### Route racine
```bash
curl http://localhost:8080/
```

Attendu :
```json
{"message":"Welcome to Flipper API"}
```