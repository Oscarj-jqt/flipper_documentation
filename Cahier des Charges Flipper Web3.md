# Cahier des Charges
## Projet Final – Flipper Virtuel Web 3
HETIC – Bachelor Web 3
Chef de projet : Fouad Lamnaouar
Version : 1.0
Date : À compléter

---

# 1. Présentation du Projet

Le projet consiste à concevoir et développer un flipper virtuel en architecture distribuée.
L’application repose sur plusieurs applications interconnectées communiquant en temps réel via un serveur central.

L’objectif est de reproduire le fonctionnement d’un flipper mécanique en intégrant :

- Une simulation 3D interactive
- Un moteur physique réaliste
- Une synchronisation temps réel
- Des contrôleurs physiques (IoT)
- Un système d’affichage secondaire (Backglass et DMD)

Le projet mobilise des compétences en développement frontend, backend, architecture événementielle, systèmes embarqués et communication réseau temps réel.

---

# 2. Équipe Projet

- Fouad Lamnaouar – Chef de projet / Lead Tech
- Gabrielle M’Foumoune – Développeuse Frontend
- Harvyn Pillah – Développeur Frontend
- Danali Mabanza – Développeur Frontend
- Oscar Jacquet – Développeur Backend

---

# 3. Objectifs du projet 

Recréer un flipper virtuel complet, pour remmettre ce jeu d'arcade rétro au goût du jour en utilisant des technologies web modernes.

## 3.1 Objectifs principale

- Reproduire une physique crédible (gravité, collisions, rebonds)
- Mettre en place une architecture événementielle distribuée
- Intégrer des contrôleurs physiques (ESP32 / Arduino)
- Synchroniser un système de score centralisé
- Développer un module d’intelligence artificielle (analyse ou bot joueur)
- Proposer une expérience immersive (visuelle, sonore et haptique)

---

# 4. Périmètre du Projet

## 4.1 Inclus

- Playfield 3D (Three.js)
- Moteur physique (Cannon.js, Ammo.js ou Rapier)
- Backglass (affichage score et animations)
- DMD (Dot Matrix Display)
- Serveur Go + WebSockets (Gorilla WebSocket)
- Intégration IoT (contrôleurs + solénoïdes)
- Documentation technique
- Présentation orale

## 4.2 Exclus

- Déploiement cloud public
- Application mobile native
- Fabrication complète d’un flipper physique

---

# 5. Architecture Générale

## 5.1 Principe

Le système repose sur une architecture événementielle centralisée.

- Le Playfield détecte les interactions physiques.
- Les événements sont envoyés au serveur Go.
- Le serveur synchronise le score, les affichages et les retours physiques.
- Le serveur est autoritaire concernant l’état global de la partie.

## 5.2 Diagramme d’Architecture

```mermaid
graph TD

    Playfield["Playfield<br/>(Three.js + Moteur Physique)"]
    Backglass["Backglass<br/>(Canvas / Three.js)"]
    DMD["DMD<br/>(HTML5 Canvas)"]

    Server["Serveur Central<br/>(Go - HTTP + Gorilla WebSocket)"]

    Database["PostgreSQL<br/>(Scores / Parties / Joueurs / Configurations)"]

    Controllers["Contrôleurs<br/>(Clavier / IoT)"]
    IAServer["Serveur IA"]

    Playfield -->|WebSockets| Server
    Backglass -->|WebSockets| Server
    DMD -->|WebSockets| Server

    Controllers -->|WebSockets| Server

    Server -->|SQL Driver pgx| Database
    Server <--> IAServer

```
## 5.2 Diagramme de Séquence 

```mermaid
sequenceDiagram

    participant Player
    participant IoT2
    participant Playfield
    participant Server
    participant Backglass
    participant DMD
    participant IoT1

    Player->>IoT2: Appui Flipper Gauche
    IoT2->>Playfield: Signal X
    Playfield->>Playfield: Applique force à la bille
    Playfield->>Server: bumper_hit (100pts)
    Server->>Backglass: Update score
    Server->>DMD: Affiche "100 POINTS"
    Server->>IoT1: Trigger solénoïde middle_center
```
---

# 6. Description des Composants

## 6.1 Playfield

Technologies :
- Three.js
- WebGL
- Moteur physique

Fonctionnalités :
- Table 3D interactive
- Gestion de la bille
- Gestion des flippers
- Détection des collisions
- Transmission des événements

## 6.2 Backglass

Technologies :
- HTML5 Canvas
- Three.js (optionnel)

Fonctionnalités :
- Affichage du score en temps réel
- Animations
- Messages système

## 6.3 DMD

Technologies :
- HTML5 Canvas
- CSS

Fonctionnalités :
- Simulation d’un écran rétro
- Affichage dynamique des messages

## 6.4 Serveur Go

Technologies :
- Go (Golang)
- Gorilla WebSocket
- pgx (driver PostgreSQL)

Fonctionnalités :
- Centralisation des événements
- Synchronisation des applications
- Gestion du score global
- Communication avec IoT
- Architecture event-driven
- Haute performance et faible latence

## 6.5 IoT 1 – Solénoïdes

Matériel :
- ESP32 / Arduino
- Relais
- 10 solénoïdes

Fonction :
Reproduire un retour mécanique synchronisé avec les collisions.

## 6.6 IoT 2 – Contrôleurs

Fonctions :
- Flipper gauche
- Flipper droit
- Start
- Crédit

Mode :
USB HID ou WebSocket

---

# 7. Use Cases

## 7.1 Liste

| ID | Nom | Acteur | But |
|----|------|--------|------|
| UC-01 | Lancer une partie | Joueur | Démarrer une nouvelle partie |
| UC-02 | Connecter un contrôleur | Joueur | Associer un ESP32 |
| UC-03 | Marquer des points | Joueur | Obtenir un score suite à collision |
| UC-04 | Ajouter ou modifier un obstacle | Joueur | Personnaliser la table |
| UC-05 | Activer le mode IA | Administrateur / Système | Lancer un bot ou analyse |

## 7.2 UC-01 – Lancer une partie (détaillé)

Acteur : Joueur

Préconditions :
- Serveur démarré
- Applications connectées

Scénario nominal :
1. Appui sur Start.
2. Score initialisé à 0.
3. Bille placée dans le lanceur.
4. État passe à "En cours".
5. Mise à jour Backglass et DMD.

Extension :
- Partie déjà active : confirmation avant réinitialisation.

---

# 8. Exigences Fonctionnelles

## Obligatoires

- Table 3D opérationnelle
- Physique cohérente
- Flippers interactifs
- Score dynamique
- Communication WebSocket
- Synchronisation des applications
- Détection fiable des collisions
- DMD fonctionnel
- Documentation complète

## Optionnelles

- Module IA
- Multijoueur
- Sauvegarde des scores
- Effets visuels avancés
- Thème personnalisé

---

# 9. Exigences Non Fonctionnelles

- Latence inférieure à 100 ms
- Synchronisation stable
- Code modulaire
- Architecture évolutive
- Aucune erreur bloquante en soutenance
- Documentation exploitable

---

# 10. Contraintes Techniques

- Utilisation obligatoire de Three.js
- Communication via WebSockets
- Intégration des IoT fournis
- Utilisation d’un moteur physique
- Démonstration sur plusieurs machines distinctes

---

# 11. Gestion des Risques

| Risque | Impact | Mesure corrective |
|--------|--------|-------------------|
| Latence réseau | Désynchronisation | Optimisation WebSocket et gestion des états |
| Instabilité moteur physique ou défaillance IoT | Gameplay altéré / feedback incohérent | Tests intensifs, logs et mécanismes de fallback |
| Désynchronisation du score | Incohérence visuelle | Serveur autoritaire |

---

# 12. Critères de Validation

- Fonctionnalités obligatoires opérationnelles
- Synchronisation stable
- Activation correcte des solénoïdes
- Démonstration fluide
- Documentation exploitable

---

# 13. Livrables

- Code source (multi-repo)
- README détaillé
- Diagrammes d’architecture
- Documentation technique
- Vidéo de démonstration (2-3 minutes)
- Présentation orale (10-15 minutes)

---

# 14. Conclusion

Ce projet vise à démontrer la capacité à concevoir une architecture distribuée intégrant simulation 3D, physique temps réel, synchronisation réseau et interaction IoT dans un environnement web moderne.
