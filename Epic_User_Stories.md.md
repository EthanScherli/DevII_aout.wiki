# Épics et User Stories (Analyse fonctionnelle)

Ce document détaille les fonctionnalités attendues pour le moteur de jeu d'aventure textuel, découpées en grandes thématiques (Epics) et en scénarios d'utilisation (User Stories).

---

## EPIC 1 : Navigation et Exploration du monde
*Cet Epic regroupe tout ce qui concerne le déplacement du joueur et la découverte de son environnement.*

* **US 1.1 - Affichage des lieux**
  * *En tant que joueur*, je veux lire automatiquement la description de la pièce lorsque j'y entre, *afin de* comprendre mon environnement direct.
* **US 1.2 - Déplacements**
  * *En tant que joueur*, je veux pouvoir utiliser des commandes textuelles comme `aller [direction]` ou `déplacer [direction]`, *afin d'*explorer de nouvelles zones du jeu.
* **US 1.3 - Gestion des collisions**
  * *En tant que joueur*, je veux recevoir un message clair (et non un crash) si j'essaie d'aller dans une direction sans issue, *afin de* savoir que le passage est bloqué.

## EPIC 2 : Interaction et Gestion de l'inventaire
*Cet Epic concerne les objets dispersés dans le monde et la manière dont le joueur interagit avec.*

* **US 2.1 - Ramasser des objets**
  * *En tant que joueur*, je veux pouvoir taper `prendre [objet]` ou `ramasser [objet]`, *afin de* l'ajouter à mon inventaire personnel et le retirer de la pièce.
* **US 2.2 - Examiner des éléments**
  * *En tant que joueur*, je veux pouvoir utiliser la commande `examiner [objet/lieu]`, *afin d'*obtenir des détails supplémentaires ou des indices cachés sur un élément précis.
* **US 2.3 - Sécurité des actions (Technique)**
  * *En tant que développeur*, je veux que toute tentative d'interaction avec un objet inexistant lève une exception personnalisée (`ActionInvalideError`), *afin de* garantir la stabilité du moteur de jeu.

## EPIC 3 : Monde Dynamique et Mémoire des Actions
*Cet Epic répond à la demande centrale du client : un monde qui n'est pas figé et qui réagit aux choix du joueur.*

* **US 3.1 - Mémoire du jeu**
  * *En tant que concepteur du jeu*, je veux qu'un système central (`MemoireMonde`) enregistre les actions clés réalisées par le joueur (ex: "a pris la clé"), *afin de* pouvoir les réutiliser plus tard.
* **US 3.2 - Descriptions évolutives**
  * *En tant que joueur*, je veux que la description d'un lieu change si j'ai accompli une action importante auparavant, *afin de* ressentir que mes choix ont un impact réel sur l'univers.

## EPIC 4 : Interfaces et Traçabilité
*Cet Epic couvre la manière dont le joueur communique avec le jeu et comment les parties sont enregistrées.*

* **US 4.1 - Interface Console (MVP)**
  * *En tant que joueur*, je veux pouvoir jouer au jeu entièrement depuis mon terminal avec une invite de commande `> `, *afin d'*avoir une expérience fluide et sans fioritures.
* **US 4.2 - Interface Graphique (GUI)**
  * *En tant que joueur*, je veux avoir accès à une interface fenêtrée dédiée (style rétro avec texte vert sur fond noir), incluant une barre de saisie et un historique défilant, *afin d'*améliorer l'immersion.
* **US 4.3 - Historique des actions (Logs)**
  * *En tant que professeur/développeur*, je veux que chaque commande validée par le joueur soit enregistrée automatiquement avec son horodatage dans un fichier texte (`logs_partie.txt`), *afin de* pouvoir analyser ou débugger une partie.