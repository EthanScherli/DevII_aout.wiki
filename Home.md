# Page principale du projet

Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.

## Infos

### Membres du groupe
* **Étudiant 1** — Mostin-Vanderplanck Kylian
* **Étudiant 2** — Scherlippens Ethan

### Sujet du groupe
Création d'un jeu d'aventure textuel narratif et interactif. Le joueur explore un monde mystérieux en tapant des commandes, interagit avec des objets, et ses actions influencent dynamiquement l'évolution de l'univers grâce à un système de mémoire intégré.

---

## Validations individuelles
* [Validation Étudiant 1 – Mostin-Vanderplanck Kylian](Validation_Mostin-Vanderplanck_Kylian.md)
* [Validation Étudiant 2 – Scherlippens Ethan](Validation_Scherlippens_Ethan.md)

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges
Exprime un besoin client de manière claire et précise pour le développement d'un moteur de jeu textuel.
* [Lien vers le cahier des charges](Cahier_des_charges.md)

#### Fournir le texte de la conversation réalisée avec le chatbot !
Intégrer la conversation utilisée pour élaborer le cahier des charges du jeu (demandes du client concernant le système de commandes, la mémoire des actions et l'interface).
* [Échange avec le bot](Echange_Bot.md)

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes
Modélisation de l'architecture du moteur de jeu (`Joueur`, `Lieu`, `Objet`, `MemoireMonde`).
* [Lien vers le diagramme UML](Diagramme_UML.md)

#### 2.2 EPIC / User stories
**(+) EPIC et User Stories**
Rédaction des histoires utilisateurs pour définir les fonctionnalités clés (ex: navigation, gestion de l'inventaire, résolution d'énigmes).
* [Lien vers le document d'analyse](Epic_User_Stories.md)

#### 2.3 Application obtenue
**(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).**
Le jeu intègre un parsing intelligent des commandes, un monde qui évolue selon les actions passées, et une double interface (Console et Graphique).

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques
**(+) Respect des bonnes pratiques :** choix des variables pertinents, style PEP8 respecté, séparation claire entre le modèle de données (`monde.py`) et la logique (`moteur.py`).

#### 3.2 IDE et Linter
**(+) Utilisation d’un IDE avec un linter adéquatement configuré.** (Ex: VS Code avec l'extension Pylint/Flake8).

#### 3.3 MVP
**(+) Un MVP a été réalisé.**
La version de base du jeu d'aventure est jouable de bout en bout dans le terminal.

#### 3.4 Interface console
**(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.**
Boucle de jeu robuste gérant les commandes écrites par le joueur.
* [Voir `main.py`](https://github.com/EthanScherli/DevII_aout/blob/main/main.py)

#### 3.5 Cohérence
**(+) Le code correspond aux diagrammes de classes.**

#### 3.6 Interface GUI
**(+++) Programme Python interactif avec interface graphique claire et ergonomique.**
Création d'une interface rétro (texte vert sur fond noir) via Tkinter avec un historique défilant et une barre de saisie.
* [Voir `interface.py`](https://github.com/EthanScherli/DevII_aout/blob/main/interface.py)

#### 3.7 Fichiers / Avancé
**(++) Manipulation de fichiers et fonctionnalités avancées.**
* Utilisation de `@property` pour l'encapsulation (ex: nom des objets).
* Création d'exceptions personnalisées (`ActionInvalideError`).
* Utilisation de `filter()` et `lambda` pour la gestion de l'inventaire.
* Création d'un décorateur `@log_action` pour enregistrer l'historique des parties dans un fichier texte.

#### 3.8 Qualité
**(+++) Application de qualité : technique, stable, sans bug.**

### 4. Valider le code produit

#### 4.1 Testing
**(++) Tests réalisés, politique de tests et code coverage.**
Mise en place de tests automatisés via `unittest` pour garantir la robustesse des déplacements, de la mémoire du monde et de la gestion de l'inventaire.
* [Voir `test_jeu.py`](https://github.com/EthanScherli/DevII_aout/blob/main/test_jeu.py)

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet
**(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :**
* **Analyse :** Extraction des mécaniques de jeu (parsing, mémoire, objets) depuis la demande du client virtuel.
* **Planning :** Séparation du projet en deux grands pôles (Modélisation/Interface et Moteur/Tests) pour un travail équitable en binôme.
* **Design :** Réalisation de l'UML et maquettage de l'interface Tkinter pour correspondre à l'ambiance visée.
* **Développement :** Programmation orientée objet stricte et implémentation du système de commandes.
* **Testing :** Création d'un environnement de test isolé pour s'assurer qu'aucune régression n'apparaît lors de l'ajout de nouvelles pièces ou énigmes.
* **Déploiement :** (Non réalisé à grande échelle, projet local).
* **Maintenance :** Corrections de bugs liées aux saisies incorrectes de l'utilisateur grâce au système d'exceptions.