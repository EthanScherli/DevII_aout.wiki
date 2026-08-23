# Validation individuelle

---

## Nom de l’étudiant
**Mostin-Vanderplanck Kylian**

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*  
J'ai rédigé les sections concernant les spécifications techniques (interfaces, bonnes pratiques) et la mécanique d'évolution du monde (les actions passées influençant le présent).

*Les avez-vous relues, complétées et corrigées ?*  
Oui, une relecture complète a été faite avec mon binôme pour s'assurer que le projet restait réalisable dans le temps imparti, tout en respectant les demandes du client.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*  
J'ai modélisé l'architecture du Modèle de données (`Lieu`, `Objet`, `PNJ`, `MemoireMonde`) et structuré le lien d'association entre ces éléments (composition de la liste des objets et PNJ dans le Lieu).

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
Création de toute la structure du monde (Classes `Lieu`, `Objet`, `PNJ`) dans mon fichier dédié.
→ [Lien GitHub (monde.py)](https://github.com/EthanScherli/DevII_aout/commit/926f46539e29ac8d2b181d1f2cd516217c467e8a)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
Utilisation du décorateur `@property` pour encapsuler l'attribut `nom` dans les classes `Objet` et `PNJ` afin de le protéger en lecture seule.
→ [Lien GitHub (monde.py - Classe Objet)](https://github.com/EthanScherli/DevII_aout/commit/926f46539e29ac8d2b181d1f2cd516217c467e8a)

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
Utilisation de dictionnaires (`self.sorties = {}`, `self.descriptions_alternatives = {}`), de listes (`self.objets = []`, `self.pnjs = []`) et d'un Set (`self._actions_realisees = set()`).
→ [Lien GitHub (monde.py - Classe Lieu)](https://github.com/EthanScherli/DevII_aout/commit/926f46539e29ac8d2b181d1f2cd516217c467e8a)

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
Définition de `ActionInvalideError(Exception)`. Elle est levée dans le moteur du jeu quand une action est illogique et attrapée proprement dans la boucle principale.
→ [Lien GitHub (monde.py - Exception)](https://github.com/EthanScherli/DevII_aout/commit/926f46539e29ac8d2b181d1f2cd516217c467e8a)

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités avancées.*  
Pour ma part, j'ai intégré et manipulé les 3 éléments suivants dans les fichiers dont j'avais la charge :

- **Expressions régulières (Regex) :** Utilisation de `re.sub(r'\s+', ' ', commande)` dans l'interface graphique pour nettoyer et sécuriser les saisies du joueur (remplacement des espaces multiples accidentels par un espace unique avant l'envoi au moteur).
- **Fonctions lambda :** Utilisation d'une fonction anonyme combinée à la méthode `.after()` de Tkinter (`self.fenetre.after(4000, lambda: self.fenetre.quit())`) pour créer un délai asynchrone de 4 secondes avant de forcer la fermeture de la fenêtre lors de la "mauvaise fin".
- **Générateurs :** Utilisation d'un générateur par compréhension `any(pnj.nom == "Gardien" for pnj in self.lieu_actuel.pnjs)` lors de l'intégration de la logique narrative des personnages pour vérifier dynamiquement la présence d'un PNJ spécifique dans la pièce sans avoir à écrire de boucles lourdes.

→ [Lien GitHub vers interface.py (Regex & Lambda)](https://github.com/EthanScherli/DevII_aout/commit/1fb8f64b3f01c4a947e0d4b57cdd1fb621b012ea)
→ [Lien GitHub vers moteur.py (Générateur des PNJ)](https://github.com/EthanScherli/DevII_aout/commit/71e3affa87360f77c9e274246ed8229c40842a5d)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
Ajout des PRE/POST conditions (docstrings) sur les méthodes `ajouter_sortie` et `retirer_objet` de la classe `Lieu` dans `monde.py`.
→ [Lien GitHub (monde.py)](https://github.com/EthanScherli/DevII_aout/blob/main/monde.py)

*Deux tests unitaires pertinents.*  
Pour séparer mon travail de celui de mon collègue, j'ai rédigé deux tests ciblant mes propres fonctionnalités :
1. `test_pnj_dialogue_evolutif` : Vérifie la logique de bascule narrative du PNJ en fonction de l'état de `MemoireMonde`.
2. `test_retirer_objet_postcondition` : Valide la POST-condition de ma méthode dans la classe `Lieu` (retourne l'objet et vide la liste, ou retourne `None`).
→ [Lien GitHub (tests.py)](https://github.com/EthanScherli/DevII_aout/commit/e4426062cad1301e2382db5180f9fba0115b0074)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- **En pratique :** J'ai développé entièrement le système de gestion du monde (`monde.py`) ainsi que l'Interface Graphique Complète (`interface.py`) utilisant Tkinter et un Canvas pour dessiner une mini-map dynamique en temps réel. J'ai aussi implémenté la logique des PNJ et de la "mauvaise fin".
- **Dans l’organisation :** Nous avons divisé le projet en logique (Moteur) et interface/données (GUI + Monde) pour pouvoir travailler en parallèle sans créer de conflits Git constants.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- **Format de noms de commits :** Messages clairs décrivant l'action (ex: "Création de l'interface graphique", "ajout de la mini-map et des PNJ").
- **Nombre de commits :** Travail régulier avec des commits à chaque étape fonctionnelle majeure.
- **Utilisation de branches :** Nous avons travaillé en synchronisant nos push/pull réguliers sur la branche `main` pour ce MVP.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants :*  
- **Interface Graphique Ergonomique (GUI) :** Développement d'une vue fenêtrée complète avec Tkinter, comprenant une zone de texte à défilement colorisé (style rétro) et un Canvas pour l'affichage interactif du plan (point 3.6 de la grille évalué +++).
→ [Lien GitHub (interface.py)](https://github.com/EthanScherli/DevII_aout/commit/df9b58c6548fff22813d5c53241e6901bdcc5b36)

- **Scénario à embranchements :** Le jeu propose plusieurs fins (Victoire vs Mort) basées sur des choix moraux (tuer le chien du PNJ ou non) utilisant le système de mémoire du monde. → [Lien GitHub (main.py & moteur.py)](https://github.com/EthanScherli/DevII_aout/commit/71e3affa87360f77c9e274246ed8229c40842a5d)

---

*Dernière mise à jour : 23 Août 2026*
*Nomnbre de commits : 10*