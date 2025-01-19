# R-Type
![Screencastfrom2025-01-1903-24-50online-video-cutter com-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/9f051d95-89f2-4371-a7a1-f0caf11e930c)
## Présentation du Projet

**R-Type** est un projet de jeu vidéo basé sur le célèbre jeu d'arcade du même nom. Il s'agit d'un shoot'em up spatial dans lequel les joueurs contrôlent un vaisseau et affrontent des ennemis tout en progressant à travers différents niveaux.

### Objectifs
- Recréer l'expérience de jeu emblématique de R-Type.
- Proposer un mode multijoueur en réseau, permettant à plusieurs joueurs de collaborer ou de s'affronter.
- Appliquer une architecture client-serveur robuste pour gérer les parties.

### Fonctionnalités principales
- **Graphismes en 2D** : Utilisation de la bibliothèque **SFML** pour le rendu.
- **Mode multijoueur** : Connexion des clients au serveur pour synchroniser les parties.
- **Protocoles de communication personnalisés** : Gestion efficace des échanges client-serveur.
- **Gameplay immersif** : Ennemis variés, power-ups, et combats de boss.

### Technologies utilisées
- **Langage** : C++ (norme C++20).
- **Bibliothèques** :
  - **SFML** : Rendu graphique.
  - **Boost.Asio** : Gestion réseau.
- **Outils** :
  - **CMake** : Configuration du projet.
  - **cmake.cpm** : Gestion des dépendances.

---

## Lancement du Projet

### Prérequis
Avant de lancer le projet, assurez-vous d'avoir installé les outils et bibliothèques nécessaires :
- **CMake** : Version 3.17.0 ou supérieure.
- **CPM** : Pour gérer les dépendances.
- **Compilateur** : Compatible avec C++20.
- **SFML** et **Boost.Asio** : Bibliothèques utilisées dans le projet.

### Étapes de Compilation

1. **Cloner le Dépôt** :
   ```bash
   git clone https://github.com/MathisChampin/R-Type.git
   cd R-Type
   Make 