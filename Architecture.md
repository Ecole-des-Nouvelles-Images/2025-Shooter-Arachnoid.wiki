# Architecture

## Principaux paradigmes:

https://fr.wikipedia.org/wiki/Paradigme_(programmation)

Nous appliquerons principalement les paradigmes suivants:

- Programmation impérative
- Programmation orientée objet
- Programmation événementielle

## Principes de programmation

Nous allons essayer de suivre au maximum le principe SOLID.
https://fr.wikipedia.org/wiki/SOLID_(informatique)

Le but étant de faciliter l’intervention de plusieurs programmeurs sur le projet dans des modules différents sans influencer le bon fonctionnement d’un modules déjà bien établi.
La communication entre chaque modules se faisant par l'instare d’une **interface** ou d’un **événement**.

## Les modules (non fixés)
- GameManager
- Robot
  - Armes
  - Déplacements
- Collectibles
  - Monnaie
- Ennemis
  - Arachnobot
  - Dronebot
  - Cannonbot
  - Spybot
- Labyrinthe
  - Porte Finale
  - Station de réparation
  - Armurerie
    - onglet changement de skin / personnalisation
    - onglet déblocage et amélioration
  - Noyaux de contrôle/Centres de commande
    - Ruche/Spawner
- UI - HUD
- UI - Menu principale
- UI - World Space

Ces modules sont basés sur le behavior suivant:
https://excalidraw.com/#room=6efdd241d7419fb50ccb,ZETDdntHPe5g4nacmhwHOQ

Lien pour organiser les dialogue entre modules:
https://excalidraw.com/#room=3fe6d89273733ecfe71d,SiRzB7XJqJ6tGN5lkgszww