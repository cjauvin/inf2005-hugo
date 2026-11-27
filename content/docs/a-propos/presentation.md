---
title: "Présentation"
weight: 10
---

# Bienvenue dans le cours INF 2005

Votre navigateur web, le moteur de votre jeu vidéo préféré, le logiciel d'un robot ou d'une voiture moderne : il y a de bonnes chances qu'une partie de ces programmes soit écrite en C++. Dans ce cours, vous passez de l'autre côté de l'écran. Vous apprendrez à concevoir des logiciels organisés autour d'objets, puis à les programmer en C++, pas à pas, en écrivant, en compilant et en testant vos propres programmes.

## Pourquoi le C++ et l'orienté objet ?

**Le C++, c'est la performance et la proximité de la machine.** Rapide et exigeant, ce langage est utilisé partout où chaque milliseconde compte : moteurs de jeux vidéo, navigateurs web, systèmes embarqués, robotique, finance, calcul scientifique. L'apprendre, c'est aussi comprendre ce qui se passe « sous le capot » : la compilation, les types, la mémoire. Ces connaissances vous suivront dans n'importe quel autre langage, que ce soit Java, C# ou Python.

**L'orienté objet, c'est une façon de penser.** Plutôt que d'écrire une longue suite d'instructions, vous découpez un problème en objets qui ont chacun un rôle précis : un article d'inventaire, un compte bancaire, une figure à dessiner. Chaque objet protège ses données et offre des services aux autres. Résultat : des programmes plus faciles à comprendre, à corriger, à faire évoluer et à réutiliser. C'est cette approche qui permet de bâtir et d'entretenir les grands logiciels d'aujourd'hui.

## Programmer à l'ère de l'IA

Une IA peut aujourd'hui écrire une fonction ou une classe en quelques secondes. Alors, pourquoi apprendre tout cela ? Parce qu'écrire du code n'est qu'une partie du travail. Décider quelles classes votre logiciel doit contenir, ce que chacune doit cacher ou offrir, comment elles collaborent, quand utiliser l'héritage plutôt qu'une simple composition : ce sont des choix de **conception**, et ils restent les vôtres. Pour tirer parti d'une IA, vous devez aussi savoir lire le code qu'elle propose, y repérer les erreurs, juger s'il est bien conçu et pouvoir l'expliquer. C'est exactement ce que ce cours vous apprend : le Module 1 commence d'ailleurs par la conception, avant même la première ligne de C++.

{{< boite type="objectif" >}}
À la fin du cours, vous devriez être capable de :

- expliquer les principes de l'approche orientée objet (abstraction, encapsulation, héritage et polymorphisme) et en montrer l'intérêt par rapport à la programmation procédurale ;
- concevoir une solution orientée objet à un problème simple, en identifiant les classes, leurs attributs, leurs méthodes et leurs responsabilités, et en justifiant les relations entre elles (association, composition ou héritage) ;
- écrire, compiler, tester et corriger des programmes C++ à l'aide des types de base, des structures de contrôle, des fonctions, des tableaux et des chaînes de caractères, et prévoir le résultat d'un programme à la lecture de son code ;
- mettre en œuvre des classes en C++ en utilisant l'héritage, les fonctions virtuelles et la surcharge d'opérateurs pour produire du code réutilisable et facile à faire évoluer ;
- utiliser la bibliothèque standard du C++ (conteneurs, itérateurs, algorithmes et fichiers) pour résoudre des problèmes de programmation courants ;
- expliquer les notions de base de la programmation parallèle et distribuée (processus, threads, synchronisation, modèle client-serveur, sockets) et les situer dans un programme C++.
{{< /boite >}}


## Le cours en bref

- **Durée** : 135 heures, réparties sur 15 semaines. Au besoin, vous pouvez profiter d'un report de la fin du cours ; consultez le *Guide des études à distance* pour les précisions.
- **Environnement** : C++17, avec VS Code et le compilateur `g++` ; Google Colab ou Jupyter Notebook en solution de remplacement.
- **Encadrement** : une personne tutrice vous accompagne tout au long du cours, principalement par courriel. Elle répond à vos questions sur les textes et les consignes, vous conseille sur votre cheminement et évalue vos travaux en vous donnant une rétroaction détaillée.

### Contenu

Le cours comprend cinq modules :

- **Module 1 - Concepts de l'orienté objet** : objets, classes et instances ; attributs, méthodes et responsabilités ; abstraction, encapsulation et contrôle d'accès ; relations entre objets, héritage et polymorphisme ; étude de cas de conception.
- **Module 2 - Premiers programmes en C++** : environnement de travail (éditeur, compilateur, terminal) ; compilation et erreurs courantes ; variables et types ; entrées-sorties ; opérateurs ; structures conditionnelles et boucles.
- **Module 3 - Fonctions, tableaux et chaînes de caractères** : définition et appel de fonctions ; portée des variables ; passage par valeur et par référence ; tableaux à une et deux dimensions ; algorithmes de recherche et de tri ; chaînes `std::string` et chaînes C.
- **Module 4 - Classes, héritage et polymorphisme en C++** : classes, constructeurs et destructeurs ; héritage public, protégé et privé ; fonctions virtuelles et polymorphisme ; héritage multiple et interfaces ; surcharge d'opérateurs, fonctions amies et pointeur `this` ; fichiers ; bibliothèque standard (conteneurs, itérateurs, algorithmes).
- **Module 5 - Programmation parallèle et distribuée** : architectures parallèles ; programmes séquentiels, parallèles, multitâches et distribués ; modèle client-serveur et middleware ; processus, threads et synchronisation ; sockets ; bibliothèques scientifiques et patrons de classes.

### Démarche d'apprentissage

Le cours se suit à votre rythme, en mode asynchrone. Une feuille de route propose un cheminement de 15 semaines, à raison d'environ neuf heures d'études par semaine. Vous pouvez l'adapter à vos disponibilités et en générer une version PDF.

Chaque module comprend des activités d'apprentissage :

- la lecture des notes de cours, ponctuée d'exemples de code commentés que vous pouvez compiler et exécuter dans votre environnement ou dans un notebook ;
- un questionnaire d'autoévaluation en fin de module. Il n'est pas noté : vous voyez la bonne réponse et une explication dès que vous répondez, avec un lien vers la section du cours à revoir.

Avant chacun des deux examens, un examen d'entraînement vous permet de vous exercer dans des conditions proches de celles de l'examen : 30 questions sur les modules 1 à 3 pour l'examen mi-session, et 20 questions sur l'ensemble du cours pour l'examen final. Comme les questionnaires, ces examens d'entraînement ne sont pas notés.

Les apprentissages sont évalués par :

- quatre travaux pratiques : TP 1 ({{< ponderation "travail-pratique-1" >}}), TP 2 ({{< ponderation "travail-pratique-2" >}}), TP 3 ({{< ponderation "travail-pratique-3" >}}) et TP 4 ({{< ponderation "travail-pratique-4" >}}) ;
- un examen mi-session sous télésurveillance ({{< ponderation "examen-mi-session" >}}), sans IA ni documentation : un questionnaire à choix multiple sur les modules 1, 2 et 3 ;
- un projet de programmation ({{< ponderation "projet" >}}), à réaliser en 5 jours ;
- un examen final sous télésurveillance ({{< ponderation "examen-final" >}}), sans IA ni documentation.

Tout au long du cours, une personne tutrice vous accompagne et corrige vos travaux.

### Matériel didactique

Aucun manuel n'est requis. Le matériel du cours est entièrement accessible en ligne, sur le site Web du cours :

- les notes de cours des cinq modules, avec leurs exemples de code ;
- les questionnaires d'autoévaluation et les deux examens d'entraînement ;
- les énoncés des travaux pratiques et les gabarits de rapport (Word) ;
- une sélection de références gratuites en français et en anglais (cours en ligne, références du langage, outils).

Logiciels requis, gratuits :

- Visual Studio Code avec le compilateur g++ (norme C++17) ;
- ou, si vous ne pouvez pas les installer, un notebook : Google Colab, en ligne et sans installation, ou Jupyter Notebook.

Pour les deux examens, mi-session et final, vous aurez besoin d'un ordinateur conforme aux exigences de la TÉLUQ pour la télésurveillance (caméra et micro) et d'une pièce d'identité officielle avec photo.

## L'IA générative dans ce cours

### Utilisation de l'intelligence artificielle générative dans les activités d'évaluation des cours

L'Université TÉLUQ reconnaît l'intelligence artificielle (IA) générative comme faisant partie de son environnement. Dans ce cours, vous pouvez utiliser des outils d'IA générative (Copilot, ChatGPT, Gemini, etc.) pour les **travaux pratiques** et pour le **projet**. Leur utilisation est toutefois **interdite pendant l'examen mi-session et l'examen final**, qui se déroulent sous télésurveillance.

L'IA doit vous **assister** dans votre travail de programmation, pas écrire le code à votre place. Utilisez-la par exemple pour comprendre une notion, explorer une approche ou trouver la cause d'une erreur. Vous devez demeurer capable d'écrire du code C++ sans l'aide de l'IA : c'est ce que les deux examens évaluent.

Cette utilisation doit être éthique, intègre et responsable, comme le prévoit l'[énoncé institutionnel de l'Université TÉLUQ](https://bibliotheque.teluq.ca/c.php?g=742145). Vous devez respecter les conditions suivantes :

- citer l'IA générative dans votre travail et dans votre liste de références ;
- documenter les requêtes utilisées pour dialoguer avec l'IA et les réponses obtenues ;
- respecter les conditions supplémentaires que peuvent prévoir les consignes de chaque évaluation.

**Vous êtes responsable de votre code.** Vous devez pouvoir expliquer tout le code que vous remettez, et vous répondez de toute erreur, omission ou « hallucination » provenant d'un contenu généré par l'IA.

Une utilisation littérale (copier-coller) ou déguisée de contenus issus de l'IA qui empêche d'évaluer vos connaissances ou vos compétences constitue une infraction au [Règlement disciplinaire sur l'intégrité intellectuelle](https://www.teluq.ca/site/documents/universite/reglement-integrite-intellectuelle.pdf). Une telle infraction est passible de sanctions.

### Intégrité intellectuelle

L'Université TÉLUQ possède un [Règlement disciplinaire sur l'intégrité intellectuelle](https://www.teluq.ca/site/documents/universite/reglement-integrite-intellectuelle.pdf) qui sanctionne les infractions liées aux études. Toute forme de plagiat, de tricherie et de fraude intellectuelle peut entraîner une ou plusieurs sanctions pouvant aller jusqu'à l'exclusion. Nous vous invitons à consulter le site [Parlons intégrité… et plagiat](https://plagiat-integrite.teluq.ca/) pour en savoir davantage sur l'intégrité intellectuelle et ses manquements.
