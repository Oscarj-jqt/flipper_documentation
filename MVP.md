# MVP — Flipper Virtuel

## Probleme et utilisateur

Un joueur se tient devant une borne physique equipee d'un ecran et de boutons IoT (ESP32). Il doit pouvoir jouer une partie de flipper virtuel ou la table 3D est rendue dans le navigateur, et les controles physiques (boutons flipper gauche/droit) pilotent les flippers a l'ecran. En fallback, le clavier remplace les boutons IoT.

## MVP — Fonctionnalites minimales

1. **Table 3D avec bille** — Une scene Three.js affiche la table inclinee, une bille soumise a la gravite et deux flippers
2. **Controle des flippers** — Les boutons IoT (ou le clavier en fallback) envoient des evenements au serveur Go via WebSocket, le serveur les retransmet au playfield qui actionne les flippers
3. **Physique de base** — La bille roule, rebondit sur les flippers et les bords de la table
4. **Boucle serveur fonctionnelle** — Le serveur Go recoit les inputs IoT/clavier, les redistribue au playfield et confirme la reception (aller-retour WebSocket valide)

## Criteres de succes

| Critere | Mesure |
|---------|--------|
| Input → flipper a l'ecran | < 100 ms entre l'appui sur le bouton IoT et le mouvement du flipper a l'ecran |
| Physique coherente | La bille tombe, rebondit sur les flippers et ne traverse pas les murs |
| Chaine complete IoT → serveur → frontend | Un appui sur le bouton physique declenche bien un evenement WebSocket qui arrive au playfield |

## Contraintes

- **Borne physique** — Le flipper est virtuel (ecran) mais la machine est physique (boutons IoT, solenoides)
- **Fallback clavier** — Le jeu doit etre testable sans IoT branche
- **Serveur autoritaire** — Les inputs passent par le serveur Go, le frontend ne reagit pas directement aux touches
- **Latence** — La boucle input → serveur → action doit rester sous 100 ms
- **Zero framework** — TypeScript vanilla + Three.js

## Risques et plans B

| Risque | Plan B |
|--------|--------|
| IoT pas pret a temps | Le clavier sert de fallback complet, la chaine WebSocket reste identique |
| Physique instable (bille traverse les murs) | Reduire la vitesse de la bille et utiliser des collisions simplifiees en attendant de stabiliser le moteur |
| Latence trop elevee via le serveur pour les inputs | Prevoir un mode direct (input local) desactivable, pour assurer la jouabilite en demo |
