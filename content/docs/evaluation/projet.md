---
title: "Projet"
weight: 50
---

# Projet

Le projet compte pour **{{< ponderation >}}** de la note finale. La [feuille de route]({{< relref "/docs/a-propos/feuille-de-route" >}}) le prévoit à la semaine 14, avant l'examen final.

Le projet final est un travail intégrateur qui mobilise les modules 1 à 5. Il ne s'agit pas seulement d'écrire du code : vous devez concevoir une solution, organiser vos classes, justifier vos choix techniques, tester votre application et la documenter de façon qu'une autre personne puisse la comprendre, la compiler et l'utiliser.

## Accéder au projet

L'énoncé du projet et le dépôt de votre remise se trouvent sur le site du cours, à la [page du projet final](https://ena.teluq.ca/mod/assign/view.php?id=22413).

{{< boite type="important" titre="Accès au projet" >}}
- La page du projet final n'est accessible **qu'après la remise des quatre travaux pratiques**.
- Dès votre accès à l'énoncé, vous disposez d'exactement **5 jours (120 heures)** pour remettre votre projet. Planifiez ce moment en conséquence.
- L'énoncé précise le pointage de chaque partie.
{{< /boite >}}

## Consignes de remise

{{< boite type="consigne" titre="Ce que vous devez remettre" >}}
Déposez sur la [page du projet final](https://ena.teluq.ca/mod/page/view.php?id=21347) une archive compressée `Projet_Final_INF2005_Nom_Prenom.zip` qui contient l'ensemble du projet :

- **le code source** : tous les fichiers C++ (`.h` et `.cpp`), dans un dossier `src/`. Une solution en un seul fichier `main.cpp` n'est pas acceptée ;
- **les fichiers de données** utilisés ou générés par le programme, dans un dossier `data/` ;
- **le rapport détaillé** au format PDF et les captures d'écran de compilation et d'exécution, dans un dossier `rapport/` ;
- **un fichier `README.md`** qui résume le projet, donne les commandes de compilation et d'exécution et indique les fichiers importants.
{{< /boite >}}

Le projet doit compiler sans erreur avec la commande `g++ -std=c++17 -Wall -Wextra`.

Le rapport détaillé doit permettre à la personne qui l'évalue de vérifier ce que vous avez réellement réalisé. Il contient :

- une page titre, une table des matières et une liste des figures ou des captures d'écran ;
- une introduction et l'analyse du problème ;
- la conception orientée objet, la description des classes et vos choix techniques ;
- les instructions de compilation ;
- les tests réalisés et les captures d'écran qui en témoignent ;
- les difficultés rencontrées, les limites du projet et une conclusion.

{{< boite type="attention" titre="Vos décisions" >}}
Si une information vous semble manquer ou n'est pas claire, prenez une décision, signalez-la par un commentaire dans le programme et expliquez-la dans le rapport. Tout ajout ou toute hypothèse personnelle doit aussi être expliqué dans le rapport.
{{< /boite >}}
