# Cahier des Charges Fonctionnel : Moteur de Jeu d'Aventure Textuel

## 1. Présentation du Projet
**Contexte :**
Ce projet s'inscrit dans le cadre du cours de développement informatique 2. L'objectif est de concevoir un jeu d'aventure narratif interactif en Python, basé sur l'exploration textuelle.

**Le besoin du client :**
Le client souhaite donner vie à une aventure minimaliste où le texte est le principal moyen d'immersion. Contrairement à un *visual novel* classique basé sur des choix multiples pré-définis, le joueur devra interagir avec le monde en tapant ses propres commandes dans une interface sobre. 

## 2. Spécifications Fonctionnelles
Le système doit inclure les mécaniques de jeu suivantes pour répondre à la vision du client :

### 2.1 Navigation et Interactions
* Le joueur arrive dans un lieu et lit sa description.
* Les descriptions de l'environnement contiennent des indices dissimulés pour guider le joueur vers la résolution d'énigmes, sans jouer à sa place.
* Le joueur écrit librement ses actions via des commandes textuelles simples (ex: *« examiner la porte »*, *« parler au garde »*, *« prendre la clé »*).
* Le jeu doit analyser la commande avec une certaine souplesse pour ne pas frustrer le joueur s'il n'utilise pas le "bon mot" exact.

### 2.2 Mémoire et Évolution du Monde
* **Le cœur du jeu :** L'univers doit réagir de manière dynamique et se souvenir des actions passées du joueur.
* La description d'un lieu doit pouvoir changer lorsqu'on y revient, si un événement s'y est produit (ex: si un objet important y a été récupéré).
* Les personnages non-joueurs (PNJ) doivent adapter leurs réponses en fonction des choix antérieurs du joueur (ex: s'il leur a menti, s'il a volé un objet, etc.).
* Une action réalisée très tôt dans l'aventure doit pouvoir ouvrir ou fermer certaines possibilités (une quête, une conversation, une relation) plusieurs heures plus tard.

### 2.3 Inventaire, Événements et Sauvegarde
* Le joueur peut examiner son environnement pour récupérer, utiliser ou combiner des objets.
* Le jeu doit inclure des événements imprévus dans certaines zones pour briser la prévisibilité des parties.
* La progression de l'aventure doit obligatoirement pouvoir être sauvegardée localement afin que le joueur puisse reprendre sa partie ultérieurement.

## 3. Spécifications Techniques
Pour répondre aux exigences académiques du projet, le développement devra respecter les contraintes suivantes :

* **Langage de programmation :** Python (Programmation Orientée Objet).
* **Architecture :** Séparation claire entre les données de l'univers (modèle) et la logique du jeu (moteur).
* **Interfaces :** 
  * Une interface en ligne de commande (CLI) claire et fonctionnelle dans le terminal.
  * Une interface graphique (GUI) développée avec `tkinter`, ergonomique et adaptée au style du jeu.
* **Pratiques de code (Bonnes pratiques & PEP8) :**
  * Utilisation du décorateur `@property` pour l'encapsulation des attributs.
  * Gestion robuste des erreurs via la création d'exceptions personnalisées (ex: tentative d'action impossible).
  * Utilisation de concepts avancés tels que `filter` et `lambda` pour la gestion des données internes (ex: inventaire).
  * Implémentation d'un décorateur personnalisé (`@log_action`) pour historiser l'activité du programme.
* **Qualité et Validation :** Implémentation de tests unitaires via `unittest` pour valider le code produit (politique de tests).
* **Organisation :** Utilisation rigoureuse de Git et GitHub (commits réguliers, formatés, travail collaboratif).

## 4. Livrables et Échéances
* Dépôt GitHub contenant le code source du MVP, de l'interface console et de l'interface graphique.
* Wiki GitHub complet comprenant : le présent cahier des charges, le diagramme de classes (UML), les Epic/User Stories, et les rapports de validations individuelles.
* Présentation orale et démonstration du projet lors de la seconde session d'évaluation en août (60% de la note finale de l'UE).