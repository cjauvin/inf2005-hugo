---
title: "Examen mi-session"
weight: 35
# Examen d'entraînement affiché par le shortcode « qcm » (layouts/shortcodes/qcm.html).
# reponse : numéro du bon choix (1 = premier) ; revoir et page : section du cours à revoir.
qcm:
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Une équipe commence la conception d'un logiciel pour une clinique vétérinaire. Une personne propose de partir de la liste des traitements que le logiciel doit effectuer : « prendre un rendez-vous », « facturer une visite », « envoyer un rappel de vaccin ».
    question: "Selon la démarche de conception par objets présentée dans le cours, par quoi vaut-il mieux commencer ?"
    choix:
      - "Par la fonction `main()`, qui appellera une fonction distincte pour chacun des traitements énumérés, dans l'ordre où ils seront offerts à la clientèle."
      - "Par le choix du langage et des bibliothèques, puisque la conception dépend surtout des outils qui serviront à programmer le logiciel."
      - "Par la liste des traitements, découpés en sous-traitements de plus en plus fins, jusqu'à obtenir des fonctions simples à programmer."
      - "Par les objets que le logiciel manipule (animal, propriétaire, rendez-vous, facture), avec leurs données et leurs responsabilités."
    reponse: 4
    explication: "La conception par objets fonde l'architecture d'un logiciel sur les objets qu'il manipule : « ne commencez pas par demander ce que fait le système, demandez À QUOI il le fait ». On précise ensuite les données, les responsabilités et les interactions de ces objets, sans perdre de vue les traitements attendus, qui deviennent des services offerts par les objets. (A) et (C) partent des traitements : cette démarche aide à découper une fonction, mais elle ne dit pas comment organiser les données. (B) inverse l'ordre : la conception décrit d'abord le problème, indépendamment des outils."
    revoir: "conception-orientee-objet"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Le cahier des charges d'une application de covoiturage contient la phrase suivante : « Le conducteur publie un trajet ; un passager réserve une place dans ce trajet. »
    question: "D'après la technique qui consiste à souligner les noms et les verbes d'une spécification, que suggère cette phrase ?"
    choix:
      - "Les classes candidates `Publier` et `Reserver`, puisque ce sont les actions du système, et les attributs `conducteur`, `trajet` et `passager`."
      - "Les classes candidates `Conducteur`, `Trajet`, `Passager` et `Place`, et les méthodes candidates `publier` et `reserver`, à confirmer ensuite."
      - "Une seule classe, `Covoiturage`, qui regroupe toutes les données de la phrase et offre une méthode pour chacun de ses verbes."
      - "Les classes candidates `Conducteur` et `Passager` seulement, puisqu'une classe représente toujours une personne ou un objet physique."
    reponse: 2
    explication: "Les noms d'une spécification suggèrent des classes, et les verbes, des méthodes. La technique reste approximative et propose souvent trop de candidats : une notion ne devient une classe que si elle désigne des objets dotés de propriétés significatives et d'opérations intéressantes. `Place`, par exemple, pourrait n'être qu'un attribut du trajet. (A) inverse les rôles : un verbe décrit une action, donc une méthode. (C) concentre tout dans une classe et perd la répartition des responsabilités. (D) est faux : un objet logiciel peut aussi représenter une notion abstraite, comme un trajet."
    revoir: "determination-des-classes"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Chaque année, une agence de voyages ajoute de nouveaux types de forfaits et modifie ses règles de remboursement. Dans son logiciel, chacun de ces changements oblige l'équipe à retoucher des dizaines de fonctions, ce qui prend des semaines.
    question: "Quel critère de qualité logicielle ce logiciel satisfait-il mal ?"
    choix:
      - "L'extensibilité : la facilité d'adaptation du logiciel aux changements de spécifications."
      - "La portabilité : la facilité de transférer le logiciel d'un environnement logiciel ou matériel à un autre."
      - "La robustesse : la capacité du logiciel à réagir de manière appropriée à des conditions anormales."
      - "La validité : le fait que le logiciel effectue exactement les tâches pour lesquelles il a été conçu."
    reponse: 1
    explication: "Le problème survient lorsque les **spécifications changent** : nouveaux forfaits, nouvelles règles. C'est ce que mesure l'extensibilité. Une bonne conception par objets vise à limiter chaque changement à quelques classes. (B) concerne le passage à un autre système ou à un autre matériel, ce qui n'est pas en cause. (C) concerne la réaction aux situations anormales, comme une saisie invalide. (D) n'est pas en cause : rien n'indique que le logiciel traite mal les forfaits actuels."
    revoir: "pourquoi-representer-un-probleme-par-des-objets"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Une classe `Chronometre` offre trois méthodes publiques : `demarrer()`, `arreter()` et `dureeEnSecondes()`. Ses données sont privées. Pour gagner en précision, l'équipe change la façon dont la classe conserve le temps : dans ses données privées, elle remplace un nombre de secondes par un nombre de millisecondes. Les en-têtes des trois méthodes publiques ne changent pas.
    question: "Que faut-il modifier dans les nombreux programmes qui utilisent déjà `Chronometre` ?"
    choix:
      - "Rien dans leur code source, puisqu'ils n'utilisent que l'interface publique ; il suffit de les recompiler avec la nouvelle version de la classe."
      - "Tous les appels à `dureeEnSecondes()`, dont le résultat doit désormais être divisé par 1000 pour obtenir des secondes."
      - "Les lignes qui lisent directement le nombre de secondes conservé dans l'objet, puisque cette donnée n'existe plus."
      - "Le code de tous ces programmes, puisque toute modification d'une classe se répercute sur le code qui l'utilise."
    reponse: 1
    explication: "L'encapsulation sépare l'interface publique, ce que les autres parties du programme peuvent utiliser, de l'implémentation, la façon dont la classe fait son travail. Comme les données sont privées, aucun programme ne peut dépendre de leur représentation : on peut la changer sans toucher au code qui utilise la classe, tant que l'interface reste la même. (B) suppose que la méthode renvoie maintenant des millisecondes, alors que son rôle n'a pas changé : c'est à la classe de faire la conversion. (C) est impossible : une donnée privée ne peut pas être lue directement de l'extérieur de la classe. (D) décrit justement ce que l'encapsulation permet d'éviter."
    revoir: "encapsulation-des-donnees"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Une classe d'imprimante convertit chaque document dans un format interne avant de l'envoyer. Cette conversion est un détail de fonctionnement, que les autres parties du programme n'ont pas à connaître.
    code: |
      #include <iostream>
      #include <string>

      class Imprimante {
      public:
          void imprimer(const std::string& document) {
              std::cout << convertir(document) << '\n';
          }

      private:
          std::string convertir(const std::string& document) {
              return "<<" + document + ">>";
          }
      };

      int main() {
          Imprimante bureau;
          bureau.imprimer("rapport.txt");    // ligne 1
          bureau.convertir("rapport.txt");   // ligne 2
          return 0;
      }
    question: "Que se passe-t-il à la compilation ?"
    choix:
      - "Les deux lignes sont acceptées, puisque `bureau` est un objet de la classe `Imprimante`, qui possède ces deux méthodes."
      - "Les deux lignes sont refusées, puisque `imprimer()` appelle une méthode privée de la classe."
      - "La ligne 1 est acceptée, et la ligne 2 est refusée : seules les méthodes de la classe peuvent appeler `convertir()`."
      - "Les deux lignes sont acceptées, mais la ligne 2 provoque une erreur pendant l'exécution du programme."
    reponse: 3
    explication: "Les membres privés ne font pas partie de l'interface publique : seules les méthodes de la classe (et ses éventuelles fonctions amies) peuvent y accéder. `imprimer()`, une méthode de `Imprimante`, peut donc appeler `convertir()`, mais `main()` ne le peut pas : le compilateur refuse la ligne 2. (A) ignore le rôle de `private`. (B) confond l'accès depuis la classe, toujours permis, et l'accès depuis l'extérieur. (D) est faux : les règles d'accès sont vérifiées à la compilation, et non pendant l'exécution."
    revoir: "controle-d-acces-en-c"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Dans le logiciel d'une boutique en ligne, la règle de calcul des frais de livraison, selon le poids et la région, est recopiée dans six fonctions : affichage du panier, facture, courriel de confirmation, etc. Cette règle change à chaque hausse des tarifs postaux, et il arrive qu'on oublie de modifier l'une des copies.
    question: "Quelle organisation règle le mieux ce problème ?"
    choix:
      - "Ajouter, au-dessus de chacune des six copies, un commentaire qui rappelle de modifier aussi les cinq autres."
      - "Regrouper les six fonctions dans un même fichier source, afin de retrouver plus facilement toutes les copies de la règle."
      - "Ajouter une septième copie de la règle dans une fonction de test, qui compare ses résultats à ceux des six autres."
      - "Placer la règle à un seul endroit, dans un module (une fonction ou une classe `CalculLivraison`) utilisé par les six traitements."
    reponse: 4
    explication: "La modularité consiste à concentrer les connaissances liées à une entité logique dans un seul module, seul habilité à les exploiter. Lorsque la règle change, une seule modification suffit, et aucune copie ne peut être oubliée. (A) et (B) aident à retrouver les copies, mais il faut toujours les modifier une à une. (C) ajoute une copie de plus, qu'il faudra elle aussi tenir à jour."
    revoir: "la-modularite"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Deux équipes développent un logiciel de bibliothèque. L'équipe 1 part du problème global, « gérer les prêts », qu'elle découpe en sous-problèmes (« enregistrer un emprunt », « calculer une date de retour », « relancer les retards »), eux-mêmes découpés jusqu'à obtenir des tâches simples. L'équipe 2 part de composants existants (une classe `Date`, une classe `Courriel`, une liste) et les combine pour construire peu à peu les fonctions du logiciel.
    question: "Comment qualifier ces deux démarches ?"
    choix:
      - "L'équipe 1 suit une approche ascendante, et l'équipe 2, une approche descendante."
      - "L'équipe 1 suit une approche descendante, et l'équipe 2, une approche ascendante ; les deux peuvent se compléter."
      - "L'équipe 1 suit une approche descendante, et l'équipe 2 fait fausse route : un nouveau logiciel doit être conçu à partir de zéro."
      - "Les deux équipes suivent la même approche, puisqu'elles décomposent toutes deux le logiciel en modules."
    reponse: 2
    explication: "Une approche **descendante** décompose un problème en sous-problèmes de plus en plus simples ; une approche **ascendante** combine des composants plus simples, souvent déjà existants, pour construire un ensemble plus riche. Les deux peuvent être utilisées de manière complémentaire. (A) inverse les deux termes. (C) est faux : réutiliser des composants existants est l'un des buts de la conception par objets, et les nouveaux logiciels sont presque toujours issus de développements antérieurs. (D) ignore la différence de point de départ : le problème global pour l'une, les composants existants pour l'autre."
    revoir: "la-modularite"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Dans le logiciel de paie d'une entreprise, la classe `Employe` possède les attributs `nom` et `numero`, ainsi que la méthode `calculerPaie()`. La classe `Gestionnaire` hérite de `Employe` et ajoute l'attribut `equipe`. La classe `Directeur` hérite de `Gestionnaire` et ajoute l'attribut `budget`.
    question: "Quelle affirmation est juste ?"
    choix:
      - "Un objet `Directeur` possède `budget` et `equipe`, mais pas `nom` ni `numero`, définis dans une classe dont il n'hérite pas directement."
      - "Pour qu'un directeur en dispose, il faut déclarer de nouveau `nom`, `numero` et `calculerPaie()` dans la classe `Directeur`."
      - "`Directeur` est un cas d'héritage multiple, puisque la classe a deux classes ancêtres : `Gestionnaire` et `Employe`."
      - "Un objet `Directeur` possède `nom`, `numero`, `equipe` et `budget`, et il peut répondre à l'appel de `calculerPaie()`."
    reponse: 4
    explication: "Dire qu'une classe B hérite d'une classe A, c'est dire que les propriétés de A sont aussi celles de B, et ce processus est transitif : un directeur est un gestionnaire, qui est lui-même un employé. `Directeur` reçoit donc tout ce que définissent `Gestionnaire` et `Employe`, sans rien répéter. (A) oublie cette transitivité. (B) va à l'encontre de l'héritage, qui évite justement de répéter ce qui est déjà défini. (C) confond une chaîne d'héritage simple, où chaque classe a une seule classe de base directe, et l'héritage multiple, où une même classe a **directement** plusieurs classes de base."
    revoir: "heritage-et-relations-entre-classes"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Le cours distingue les formes de polymorphisme déterminées à la compilation, où le compilateur choisit la version à exécuter, et le polymorphisme dynamique, où ce choix ne se fait qu'à l'exécution.
    question: "Laquelle de ces affirmations est juste ?"
    choix:
      - "Avec les fonctions surchargées `afficher(int)` et `afficher(double)`, la version appelée par `afficher(3.5)` est choisie pendant l'exécution, d'après la valeur reçue."
      - "Avec une fonction générique (*template*) `maximum()`, utilisée avec des `int` puis avec des `double`, le type traité est choisi pendant l'exécution."
      - "Avec la méthode virtuelle `dessiner()`, appelée à travers une référence vers `Forme`, la version exécutée est choisie pendant l'exécution, selon le type réel de l'objet."
      - "Avec un objet déclaré `Cercle c;`, l'appel `c.dessiner();` ne peut être résolu que pendant l'exécution, une fois l'objet créé."
    reponse: 3
    explication: "Le polymorphisme dynamique permet d'appeler une méthode virtuelle à travers une référence ou un pointeur vers une classe de base : la version exécutée est celle de la classe réelle de l'objet (`Cercle` ou `Rectangle`), qui n'est connue qu'à l'exécution. (A) est faux : `afficher(3.5)` exécute bien la version `double`, mais c'est le compilateur qui la choisit, d'après le type de l'argument ; c'est une surcharge. (B) est faux : la généricité est, elle aussi, résolue à la compilation. (D) est faux : le type de `c` est connu dès l'écriture du code, et aucun choix ne reste à faire pendant l'exécution."
    revoir: "le-polymorphisme"
    page: "/docs/modules/module-1"
  - partie: "Partie A - Module 1 : Concepts de l'orienté objet"
    contexte: |
      Un logiciel de transport définit une classe `Hydravion` qui hérite directement de deux classes de base : `Avion` et `Bateau`. Chacune de ces deux classes possède une méthode `seDeplacer()`, sans paramètre : l'avion vole, le bateau navigue. La classe `Hydravion` ne définit pas sa propre méthode `seDeplacer()`.
    question: "Que faut-il retenir de cette situation ?"
    choix:
      - "C'est une surcharge : les deux méthodes portent le même nom, et le compilateur choisit celle qui convient d'après les arguments de l'appel."
      - "Rien de particulier : `Hydravion` reçoit la méthode de la première classe de base nommée, `Avion`, qui remplace celle de `Bateau`."
      - "L'héritage multiple crée une ambiguïté : pour un hydravion, le nom `seDeplacer()` peut désigner deux méthodes, et il faut préciser laquelle."
      - "Cette situation est impossible en C++, où une classe ne peut hériter directement que d'une seule classe de base."
    reponse: 3
    explication: "L'héritage multiple permet à une classe d'hériter directement de plusieurs classes de base, mais il peut faire naître une ambiguïté lorsque plusieurs d'entre elles proposent un membre du même nom : pour un hydravion, `seDeplacer()` peut désigner la méthode d'`Avion` ou celle de `Bateau`, et le compilateur refuse l'appel tant qu'on ne précise pas laquelle (le module 4 montre comment). C'est l'une des raisons pour lesquelles l'héritage multiple demande une conception soignée. (A) confond cette ambiguïté avec la surcharge, qui concerne des fonctions de même nom dont les listes de paramètres diffèrent : ici, les deux méthodes ont la même liste de paramètres, vide, et rien ne permet de les distinguer. (B) est faux : C++ ne choisit pas une classe de base selon l'ordre de déclaration ; l'appel reste ambigu. (D) est faux : C++ permet l'héritage multiple."
    revoir: "heritage-et-relations-entre-classes"
    page: "/docs/modules/module-1"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    contexte: |
      Un programme doit afficher la moyenne de deux notes. Il compile sans erreur ni avertissement, mais la moyenne affichée est fausse.
    code: |
      #include <iostream>

      int main() {
          double note1 = 80.0;
          double note2 = 60.0;
          double moyenne = note1 + note2 / 2;
          std::cout << "Moyenne : " << moyenne << '\n';
          return 0;
      }
    question: "Que peut-on en conclure ?"
    choix:
      - "Le compilateur a mal traduit le programme : il faut le recompiler en précisant l'option `-std=c++17`."
      - "Il s'agit d'une erreur de comportement : le programme respecte les règles du langage, mais son calcul ne fait pas ce qu'on attend."
      - "Il s'agit d'une erreur de syntaxe, que le compilateur aurait dû signaler par un message d'erreur."
      - "Le résultat est faux parce que les notes sont de type `double` ; avec des variables de type `int`, la moyenne serait exacte."
    reponse: 2
    explication: "Le compilateur vérifie que le programme respecte les règles du langage, mais il ne peut pas savoir ce que le programme est censé calculer. Ici, la division est prioritaire sur l'addition : le programme calcule `80 + 60 / 2`, soit 110. C'est une erreur de comportement : il faut relire la logique du calcul et écrire `(note1 + note2) / 2`. (A) et (C) attribuent l'erreur au compilateur, alors que le programme est valide. (D) est faux : le type `double` n'est pas en cause, et le même calcul avec des `int` serait tout aussi faux."
    revoir: "etape-5-provoquer-et-corriger-une-erreur"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    contexte: |
      À la compilation de ce programme, `g++` signale une erreur semblable à « 'cout' is not a member of 'std' ».
    code: |
      int main() {
          std::cout << "Inventaire pret" << '\n';
          return 0;
      }
    question: "Quelle correction est nécessaire ?"
    choix:
      - "Ajouter `#include <iostream>` au début du fichier, pour rendre disponibles les déclarations de `std::cout`."
      - "Remplacer `std::cout` par `cout`, car le préfixe `std::` n'est pas reconnu par le compilateur `g++`."
      - "Remplacer `int main()` par `main()`, car une fonction qui se contente d'afficher du texte ne renvoie pas de valeur."
      - "Remplacer `'\\n'` par `std::endl`, car un caractère de fin de ligne ne peut pas être envoyé dans `std::cout`."
    reponse: 1
    explication: "`std::cout` est déclaré par l'en-tête `<iostream>`. Sans la directive `#include <iostream>`, le compilateur ne le connaît pas. (B) est faux : `std::` désigne l'espace de noms de la bibliothèque standard, et `cout` seul ne serait pas mieux connu. (C) reprend une forme ancienne qui ne convient pas au C++ moderne : on écrit `int main()`. (D) est faux : `'\\n'` et `std::endl` produisent tous deux un saut de ligne."
    revoir: "comprendre-chaque-ligne"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    question: "Que se passe-t-il à la compilation de ce fragment, placé dans `main()` ?"
    code: |
      int nombreArticles = 3;
      NombreArticles = NombreArticles + 2;
      std::cout << nombreArticles << '\n';
    choix:
      - "Il compile, puis affiche `5`."
      - "Il compile, puis affiche `3`, car la deuxième ligne crée et modifie une autre variable."
      - "Il compile, mais affiche une valeur indéterminée."
      - "Il ne compile pas : `NombreArticles` n'est déclarée nulle part."
    reponse: 4
    explication: "Les identificateurs distinguent les majuscules des minuscules : `nombreArticles` et `NombreArticles` sont deux noms différents. Le second n'a jamais été déclaré, et le compilateur refuse de l'utiliser. (A) suppose que les deux noms désignent la même variable. (B) suppose qu'une variable est créée automatiquement lors de sa première utilisation : en C++, toute variable doit d'abord être déclarée avec son type. (C) confond avec la lecture d'une variable déclarée sans valeur initiale."
    revoir: "identifier-les-mots-cles-du-langage"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    contexte: |
      La fiche d'adhésion d'un club de natation conserve le nombre de cours suivis, le montant de la cotisation (par exemple 182,50 $), la catégorie de nage, codée par une seule lettre (`'A'`, `'B'` ou `'C'`), le fait que la personne soit membre ou non, et son nom.
    question: "Quelles déclarations conviennent le mieux ?"
    choix_code: true
    choix:
      - |
        int cours = 0;
        double cotisation = 0.0;
        char categorie = 'A';
        bool membre = false;
        std::string nom;
      - |
        double cours = 0.0;
        int cotisation = 0;
        std::string categorie = "A";
        std::string membre = "non";
        std::string nom;
      - |
        int cours = 0;
        int cotisation = 0;
        char categorie = 'A';
        int membre = 0;
        char nom = 'N';
      - |
        std::string cours = "0";
        std::string cotisation = "182.50";
        char categorie = 'A';
        bool membre = false;
        std::string nom;
    reponse: 1
    explication: "Chaque donnée a un type adapté : `int` pour un nombre entier (les cours suivis), `double` pour une valeur avec une partie décimale (la cotisation), `char` pour un caractère unique, `bool` pour une réponse par oui ou par non, et `std::string` pour un texte. (B) range une valeur décimale dans un `int`, qui perdrait les cents, et utilise du texte pour des informations plus simples. (C) perd aussi les cents de la cotisation, et un `char` ne contient qu'un caractère, et non un nom complet. (D) conserve des nombres sous forme de texte : on ne peut pas calculer avec `\"182.50\"`."
    revoir: "declarer-et-initialiser-une-variable"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    question: "Qu'affiche ce fragment, placé dans `main()` ?"
    code: |
      int points = 4;
      points *= 2 + 3;
      std::cout << points << '\n';
    choix:
      - "`11`"
      - "`20`"
      - "`9`"
      - "`5`"
    reponse: 2
    explication: "Une affectation composée applique son opérateur à **toute** l'expression de droite : `points *= 2 + 3;` équivaut à `points = points * (2 + 3);`, soit 4 × 5. Les opérateurs d'affectation ont la priorité la plus faible : l'expression de droite est entièrement calculée avant l'affectation. (A) calcule `points * 2 + 3`, comme si `*=` ne s'appliquait qu'au premier terme. (C) ajoute la somme au lieu de multiplier, comme le ferait `+=`. (D) remplace l'ancienne valeur, comme une affectation simple."
    revoir: "affectation-simple-et-composee"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    question: "Qu'affiche ce fragment, placé dans `main()` ?"
    code: |
      int age = 15;
      int prix = (age < 18) ? 9 : 14;
      std::cout << "Prix du billet : " << prix << '\n';
    choix:
      - "`Prix du billet : 9`"
      - "`Prix du billet : 14`"
      - "`Prix du billet : 1`"
      - "Rien : le fragment ne compile pas, car `?:` ne s'utilise que dans la condition d'un `if`."
    reponse: 1
    explication: "L'opérateur conditionnel est une expression qui choisit entre deux valeurs : si la condition est vraie, il vaut la valeur placée après `?`, sinon celle placée après `:`. Comme `age < 18` est vrai, `prix` reçoit 9. (B) inverse les deux valeurs. (C) range dans `prix` le résultat de la comparaison (`true`, soit 1) au lieu de la valeur choisie. (D) est faux : `?:` produit une valeur, que l'on peut affecter ou afficher comme toute expression."
    revoir: "l-operateur-conditionnel"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    question: "Qu'affiche ce fragment, placé dans `main()` ?"
    code: |
      int stock = 25;
      if (stock < 10)
          std::cout << "Stock bas\n";
          std::cout << "Commander des articles\n";
      std::cout << "Fin\n";
    choix:
      - "`Fin` seulement."
      - "`Stock bas`, `Commander des articles`, puis `Fin`."
      - "`Commander des articles`, puis `Fin`."
      - "Rien : le fragment ne compile pas, car un `if` exige des accolades."
    reponse: 3
    explication: "Sans accolades, un `if` ne contrôle que l'instruction qui le suit immédiatement : ici, l'affichage de `Stock bas`. La ligne suivante, malgré son retrait, ne fait pas partie du `if` : elle s'exécute dans tous les cas. Comme `stock < 10` est faux, le programme affiche `Commander des articles`, puis `Fin`. Le retrait des lignes ne change pas la structure du programme (avec l'option `-Wall`, `g++` peut tout au plus afficher un avertissement de retrait trompeur) ; d'où le conseil de toujours mettre des accolades. (A) suppose que le retrait suffit à placer la deuxième ligne dans le `if`. (B) exécute le premier affichage, alors que la condition est fausse. (D) est faux : les accolades sont facultatives lorsqu'un bloc ne compte qu'une instruction."
    revoir: "les-structures-if-else-et-else-if"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    contexte: |
      Une application doit envoyer trois rappels avant un rendez-vous :
    code: |
      int compteur = 1;
      while (compteur <= 3) {
          std::cout << "Rappel " << compteur << '\n';
      }
      compteur++;
    question: "Qu'affiche ce fragment ?"
    choix:
      - "`Rappel 1`, `Rappel 2` et `Rappel 3`, chacun sur sa ligne."
      - "`Rappel 1` une seule fois, puis le programme continue après la boucle."
      - "Rien : la condition n'est évaluée qu'une fois, après l'instruction `compteur++`."
      - "`Rappel 1`, sans fin : la boucle ne s'arrête jamais."
    reponse: 4
    explication: "L'instruction `compteur++` se trouve après l'accolade fermante : elle ne fait pas partie du corps de la boucle. Dans la boucle, `compteur` vaut toujours 1, la condition reste vraie et le même message s'affiche indéfiniment. Pour qu'une boucle se termine, son corps doit faire évoluer sa condition. (A) décrit le résultat obtenu si `compteur++` était placé dans la boucle. (B) confond `while` avec `if`, qui n'exécute son bloc qu'une fois. (C) est faux : la condition est évaluée avant chaque itération, et l'exécution n'atteint jamais `compteur++`."
    revoir: "la-boucle-while"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    question: "Qu'affiche ce programme ?"
    code: |
      #include <iostream>

      int main() {
          for (int i = 1; i <= 5; i++) {
              if (i == 3) {
                  return 0;
              }
              std::cout << i << ' ';
          }
          std::cout << "Fin\n";
          return 0;
      }
    choix:
      - "`1 2 Fin`"
      - "`1 2 4 5 Fin`"
      - "`1 2`"
      - "`1 2 3 4 5 Fin`"
    reponse: 3
    explication: "`return` quitte la fonction en cours ; dans `main()`, il termine donc le programme. Lorsque `i` vaut 3, le programme s'arrête avant d'afficher 3, et la ligne `Fin` n'est jamais atteinte. (A) décrit l'effet de `break`, qui quitte seulement la boucle : l'exécution reprendrait après celle-ci. (B) décrit l'effet de `continue`, qui passe à l'itération suivante. (D) suppose que `return 0;` transmet une valeur sans interrompre l'exécution."
    revoir: "modifier-le-controle-break-continue-return"
    page: "/docs/modules/module-2"
  - partie: "Partie B - Module 2 : Premiers programmes en C++"
    contexte: |
      Ce programme doit afficher le total des ventes de trois jours :
    code: |
      #include <iostream>

      int main() {
          int ventes = 0;
          int total = 0;
          for (int jour = 1; jour <= 3; jour++) {
              total = 0;
              std::cout << "Ventes du jour " << jour << " : ";
              std::cin >> ventes;
              total += ventes;
          }
          std::cout << "Total : " << total << '\n';
          return 0;
      }
    question: "La personne saisit 120, 80 et 50. Qu'affiche la dernière ligne ?"
    choix:
      - "`Total : 250`"
      - "`Total : 50`"
      - "`Total : 0`"
      - "Rien : le programme ne compile pas, car `total` est déclarée deux fois."
    reponse: 2
    explication: "L'instruction `total = 0;` se trouve dans le corps de la boucle : elle remet le total à zéro au début de chaque itération. Après le dernier tour, `total` ne contient donc que la dernière vente. Une variable qui accumule des valeurs s'initialise **une seule fois, avant la boucle**. Pour repérer ce genre d'erreur, notez l'état des variables après chaque itération. (A) est le résultat obtenu si l'on retire `total = 0;` de la boucle. (C) suppose que la remise à zéro annule aussi le dernier ajout, alors qu'elle le précède à chaque itération. (D) confond affectation et déclaration : sans type, `total = 0;` donne une nouvelle valeur à la variable existante."
    revoir: "suivre-l-execution-pas-a-pas"
    page: "/docs/modules/module-2"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Dans le `main()` d'un programme de 300 lignes, le même bloc de huit instructions apparaît trois fois : il affiche un encadré de titre (une ligne d'étoiles, le titre, une autre ligne d'étoiles). Seul le texte du titre change d'une copie à l'autre.
    question: "Quelle amélioration est la plus appropriée ?"
    choix:
      - "Écrire une fonction `void afficherTitre(const std::string& titre)` et remplacer les trois copies par trois appels."
      - "Écrire une fonction `void afficherTitre()` sans paramètre, qui lit une variable globale `titreCourant` modifiée avant chaque appel."
      - "Écrire trois fonctions, `afficherTitre1()`, `afficherTitre2()` et `afficherTitre3()`, qui contiennent chacune l'un des trois blocs."
      - "Conserver les trois copies dans `main()`, car chaque appel de fonction ralentit le programme et le rend plus difficile à suivre."
    reponse: 1
    explication: "Une fonction regroupe un traitement qui a une responsabilité identifiable, et ses paramètres permettent de l'appliquer à des données différentes. Les trois copies deviennent trois appels, chacun avec son titre, et une modification de l'encadré ne se fait plus qu'à un seul endroit. Le programme devient aussi plus facile à lire et à tester. (B) fonctionne, mais cache la donnée dont la fonction dépend : son en-tête ne montre pas qu'elle utilise `titreCourant`. (C) répète trois fois le même code, alors qu'un paramètre suffit à distinguer les titres. (D) est faux : le coût d'un appel est négligeable ici, et une fonction bien nommée rend le programme plus lisible."
    revoir: "introduction-organiser-un-programme-avec-des-fonctions"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Une borne de file d'attente numérote ses tickets à l'aide de la fonction `prochainNumero()` :
    code: |
      #include <iostream>

      int prochainNumero() {
          int numero = 0;
          numero++;
          return numero;
      }

      int main() {
          std::cout << prochainNumero() << ' ';
          std::cout << prochainNumero() << ' ';
          std::cout << prochainNumero() << '\n';
          return 0;
      }
    question: "Qu'affiche ce programme ?"
    choix:
      - "`1 2 3`"
      - "`0 0 0`, car `numero` disparaît à la sortie de la fonction, avant que sa valeur soit transmise."
      - "Rien : le programme ne compile pas, car la variable `numero` est déclarée à chacun des trois appels."
      - "`1 1 1`"
    reponse: 4
    explication: "`numero` est une variable locale : elle est créée à chaque appel de la fonction, initialisée à 0, puis cesse d'exister à la sortie de la fonction. Chaque appel repart donc de zéro et renvoie 1. Pour qu'une valeur persiste d'un appel à l'autre, il faut la conserver ailleurs, par exemple dans une variable de l'appelant, transmise par référence. (A) suppose que `numero` conserve sa valeur entre les appels. (B) est faux : `return` transmet une copie de la valeur à l'appelant avant que la variable locale disparaisse. (C) confond les appels et les déclarations : la déclaration n'apparaît qu'une fois dans le code, et chaque appel crée une nouvelle variable."
    revoir: "variables-locales-et-portee"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    question: "Qu'affiche ce programme ?"
    code: |
      #include <iostream>

      void afficherCadre(int largeur, int hauteur) {
          std::cout << "Largeur " << largeur << ", hauteur " << hauteur << '\n';
      }

      int main() {
          int largeur = 30;
          int hauteur = 20;
          afficherCadre(hauteur, largeur);
          return 0;
      }
    choix:
      - "`Largeur 30, hauteur 20`"
      - "`Largeur 20, hauteur 30`"
      - "Rien : le programme ne compile pas, car les noms des arguments ne correspondent pas à ceux des paramètres."
      - "`Largeur 0, hauteur 0`, car les paramètres d'une fonction ne reçoivent pas les valeurs des variables de `main()`."
    reponse: 2
    explication: "Les arguments sont associés aux paramètres **selon leur position**, et non selon leur nom : le premier argument, `hauteur` (20), initialise le premier paramètre, `largeur`, et le second argument initialise `hauteur`. Les variables de `main()` et les paramètres de la fonction sont des variables distinctes, même lorsqu'elles portent le même nom. (A) suppose que le compilateur associe les arguments aux paramètres d'après leur nom. (C) est faux : seuls le nombre, l'ordre et le type des arguments comptent. (D) est faux : chaque paramètre est initialisé avec la valeur de l'argument correspondant au moment de l'appel."
    revoir: "appel-arguments-et-parametres"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Un programme vérifie si un code de produit figure dans l'inventaire. La fonction `rechercheLineaire()` est celle du cours : elle renvoie l'indice de la première occurrence de la clé, ou `-1` si la clé est absente.
    code: |
      int codes[4] = {501, 734, 288, 960};
      int position = rechercheLineaire(codes, 4, 501);
      if (position > 0) {
          std::cout << "Produit trouve\n";
      } else {
          std::cout << "Produit absent\n";
      }
    question: "Qu'affiche ce fragment, et pourquoi ?"
    choix:
      - "`Produit trouve` : la fonction renvoie `true` lorsqu'elle trouve la clé dans le tableau."
      - "`Produit absent` : 501 est à l'indice 0, que le test `position > 0` traite comme une absence."
      - "`Produit absent` : la recherche linéaire ne fonctionne que sur un tableau trié."
      - "`Produit trouve` : la fonction renvoie 1, puisque 501 est le premier élément du tableau."
    reponse: 2
    explication: "Les indices commencent à 0 : la fonction renvoie 0 pour le premier élément, et le test `position > 0` traite ce cas comme une absence. La valeur `-1` signale l'absence de résultat ; elle est distincte de l'indice 0, qui désigne le premier élément. Le bon test est `position != -1`. (A) est faux : la fonction renvoie un indice, et non `true` ou `false`. (C) est faux : la recherche linéaire ne demande pas un tableau trié, contrairement à la recherche binaire. (D) oublie que le premier élément a l'indice 0."
    revoir: "recherche-lineaire"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Une station météo conserve les températures de cinq jours et en calcule la moyenne. Le fragment suivant, placé dans `main()`, est compilé avec la commande utilisée dans le cours, sans autre option : `g++ -std=c++17 -Wall -Wextra main.cpp -o main`.
    code: |
      double temperatures[5] = {12.5, 14.0, 9.5, 11.0, 13.5};
      double somme = 0.0;
      for (int i = 0; i <= 5; i++) {
          somme += temperatures[i];
      }
      std::cout << "Moyenne : " << somme / 5 << '\n';
    question: "Que peut-on dire de ce fragment ?"
    choix:
      - "La compilation échoue : `g++` refuse l'indice 5, qui dépasse la taille du tableau, et ne produit pas l'exécutable."
      - "L'exécutable est produit et affiche la bonne moyenne, puisque `temperatures[5]` vaut automatiquement 0."
      - "L'exécutable est produit, mais il lit `temperatures[5]`, en dehors du tableau : son comportement est indéfini."
      - "L'exécutable est produit, puis s'arrête au dernier tour avec un message qui indique l'indice fautif."
    reponse: 3
    explication: "Un tableau de cinq éléments utilise les indices 0 à 4. Avec `i <= 5`, la boucle fait un sixième tour et lit `temperatures[5]`, une case qui n'existe pas. C'est un **comportement indéfini** : le programme peut afficher une valeur erronée, sembler fonctionner ou s'interrompre. La condition correcte est `i < 5`. (A) est faux : avec cette commande, `g++` produit l'exécutable. Selon le compilateur et ses options (une optimisation comme `-O2`, par exemple), un **avertissement** peut signaler le problème, mais un avertissement n'empêche pas la compilation ; seule une option comme `-Werror`, qui traite les avertissements comme des erreurs, la ferait échouer. On ne peut donc pas compter sur le compilateur pour détecter ce type d'erreur. (B) suppose qu'une case inexistante vaut 0. (D) suppose que chaque accès à un tableau C est vérifié pendant l'exécution, ce qui n'est pas le cas."
    revoir: "declaration-initialisation-et-parcours"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Un sondage propose quatre choix, numérotés de 0 à 3. Le programme lit dix réponses et compte les votes reçus par chaque choix, mais les totaux affichés ensuite sont parfois absurdes.
    code: |
      int votes[4];
      for (int i = 0; i < 10; i++) {
          int choix = 0;
          std::cin >> choix;   // valeur de 0 a 3
          votes[choix]++;
      }
    question: "Quelle correction est nécessaire ?"
    choix:
      - "Déclarer `int votes[4]{};`, pour que les quatre compteurs valent zéro avant d'être augmentés."
      - "Déclarer `int votes[5];`, car un tableau de quatre éléments ne peut pas utiliser l'indice 3."
      - "Remplacer `votes[choix]++;` par `votes[choix] = 1;`, car `++` ne s'applique pas à un élément de tableau."
      - "Déclarer `choix` avant la boucle, car une variable déclarée dans le corps d'une boucle ne peut pas servir d'indice."
    reponse: 1
    explication: "Les cases d'un tableau local de type fondamental ne sont pas initialisées : après `int votes[4];`, elles contiennent des valeurs indéterminées, et `votes[choix]++` augmente ces valeurs au lieu de partir de zéro. L'écriture `int votes[4]{};` initialise toutes les cases à zéro. (B) est faux : un tableau de quatre éléments utilise les indices 0 à 3. (C) supprimerait le comptage : chaque vote remplacerait le total au lieu de l'augmenter. (D) est faux : `choix` est accessible dans tout le corps de la boucle, où elle sert d'indice ; c'est le tableau qui n'est pas initialisé."
    revoir: "declaration-initialisation-et-parcours"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Un cinéma enregistre le nombre de places vendues à chaque séance de la semaine dans le tableau `int ventes[7][3];`. Ses 7 lignes correspondent aux jours, du lundi au dimanche, et ses 3 colonnes aux séances : après-midi, soir et nuit.
    question: "Quelle expression désigne les ventes de la séance du soir, le jeudi ?"
    choix:
      - "`ventes[1][3]`"
      - "`ventes[4][2]`"
      - "`ventes[3][1]`"
      - "`ventes[3, 1]`"
    reponse: 3
    explication: "Chaque élément se désigne par `ventes[ligne][colonne]`, et les indices commencent à 0 dans chaque dimension. Le jeudi est la quatrième ligne (indice 3), et la séance du soir, la deuxième colonne (indice 1). (A) inverse la ligne et la colonne. (B) numérote les lignes et les colonnes à partir de 1. (D) emprunte la notation d'autres langages : en C++, chaque indice est placé entre ses propres crochets."
    revoir: "tableaux-a-plusieurs-dimensions"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Un département décide de porter à 60 les notes de 58 et de 59. La fonction suivante doit faire ce changement dans le tableau de l'appelant :
    code: |
      void arrondirNotes(const int notes[], int taille) {
          for (int i = 0; i < taille; i++) {
              if (notes[i] == 58 || notes[i] == 59) {
                  notes[i] = 60;
              }
          }
      }
    question: "Que se passe-t-il à la compilation ?"
    choix:
      - "Le compilateur refuse `notes[i] = 60;` : avec `const`, la fonction ne peut pas modifier les éléments du tableau."
      - "La fonction compile ; elle modifie une copie du tableau, et celui de l'appelant reste intact."
      - "La fonction compile ; `const` indique seulement que la taille du tableau ne peut pas changer."
      - "La fonction compile ; `const` empêche seulement la fonction appelante de modifier le tableau pendant l'appel."
    reponse: 1
    explication: "Le paramètre `const int notes[]` précise que la fonction ne modifie pas les éléments du tableau par cet accès : le compilateur refuse donc toute affectation à `notes[i]`. On réserve `const` aux fonctions qui ne font que lire le tableau, comme une recherche ou un affichage ; ici, il faut le retirer. (B) est faux deux fois : un tableau C transmis à une fonction n'est pas copié, et `const` interdit toute modification. (C) confond le contenu du tableau et sa taille. (D) se trompe de fonction : `const` protège les éléments dans la fonction qui reçoit le paramètre."
    revoir: "recherche-lineaire"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    question: "Qu'affiche ce programme ?"
    code: |
      #include <iostream>
      #include <string>

      int main() {
          std::string modele = "Facture";
          std::string copie = modele;
          copie = copie + " no 1024";
          std::cout << modele << " / " << copie << '\n';
          return 0;
      }
    choix:
      - "`Facture no 1024 / Facture no 1024`"
      - "`Facture / Facture`"
      - "Rien : le programme ne compile pas, car un `std::string` ne se copie pas avec `=`."
      - "`Facture / Facture no 1024`"
    reponse: 4
    explication: "`std::string copie = modele;` crée une nouvelle chaîne, qui contient une copie du texte de `modele`. Les deux objets sont ensuite indépendants : la concaténation ne modifie que `copie`. (A) suppose que `copie` et `modele` désignent le même texte, comme une référence. (B) suppose que `copie = copie + \" no 1024\";` ne change pas `copie`, alors que l'affectation y range la chaîne concaténée. (C) est faux : un objet `std::string` se copie directement, sans passer par une fonction comme `std::strcpy`."
    revoir: "declarer-et-utiliser-std-string"
    page: "/docs/modules/module-3"
  - partie: "Partie C - Module 3 : Fonctions, tableaux et chaînes de caractères"
    contexte: |
      Le catalogue d'un distributeur compte 20 000 codes de produits, rangés dans un tableau sans ordre particulier. Le catalogue change rarement, mais le service à la clientèle y fait des milliers de recherches par jour.
    question: "Quelle stratégie convient le mieux ?"
    choix:
      - "Appliquer directement la recherche binaire au tableau, puisqu'elle est plus rapide que la recherche linéaire."
      - "Trier le tableau avant chaque recherche, puis lui appliquer la recherche binaire."
      - "Trier le tableau une fois, à chaque mise à jour du catalogue, puis appliquer la recherche binaire à chaque recherche."
      - "Appliquer la recherche linéaire à chaque recherche, puisque le tableau n'est pas trié."
    reponse: 3
    explication: "La recherche binaire exige un tableau trié, mais elle réduit l'intervalle de recherche de moitié à chaque étape, alors que la recherche linéaire peut comparer la clé aux 20 000 codes. Comme le catalogue change rarement, on le trie une seule fois à chaque mise à jour, puis on profite de la recherche binaire pour les milliers de recherches quotidiennes. (A) applique la recherche binaire à un tableau non trié : elle peut manquer un code pourtant présent. (B) refait le tri, une opération coûteuse, à chaque recherche, ce qui annule le gain de la recherche binaire. (D) fonctionne, mais chaque recherche peut parcourir tout le tableau : c'est raisonnable pour quelques recherches, pas pour des milliers."
    revoir: "recherche-binaire"
    page: "/docs/modules/module-3"
---

# Examen mi-session

L'examen mi-session compte pour **{{< ponderation >}}** de la note du cours. Il porte sur les modules 1, 2 et 3. La [feuille de route]({{< relref "/docs/a-propos/feuille-de-route" >}}) le prévoit à la semaine 9. Il vous permet de faire le point sur les bases de l'approche orientée objet et du C++ avant d'aborder les classes C++, l'héritage et le polymorphisme au module 4. Ici, vous trouverez quelques conseils ainsi qu'un examen d'entraînement pour vous préparer.

{{< boite type="important" titre="Ce qui vous attend" >}}
L'examen est un **questionnaire à choix multiple (QCM)** sur les modules 1, 2 et 3. Chaque question n'a qu'une seule bonne réponse. Les questions évaluent votre compréhension des notions du cours : reconnaître un concept, déterminer ce que fait ou affiche un court extrait de code C++, ou choisir, dans une situation donnée, la solution la plus juste.
{{< /boite >}}

## Matière couverte

| Module | Notions évaluées |
|---|---|
| [Module 1]({{< relref "/docs/modules/module-1" >}}) – Concepts de l'orienté objet | Objets, classes et instances ; attributs, méthodes et responsabilités ; abstraction, encapsulation et contrôle d'accès ; relations entre objets, héritage et polymorphisme, vus sous l'angle de la conception. |
| [Module 2]({{< relref "/docs/modules/module-2" >}}) – Premiers programmes en C++ | Compilation et erreurs courantes ; variables et types ; entrées-sorties ; opérateurs ; structures conditionnelles et boucles. |
| [Module 3]({{< relref "/docs/modules/module-3" >}}) – Fonctions, tableaux et chaînes de caractères | Définition et appel de fonctions ; portée des variables ; passage par valeur et par référence ; tableaux à une et deux dimensions ; recherche et tri ; chaînes `std::string` et chaînes C. |

## Un examen surveillé

L'examen mi-session se déroule **à distance, sous télésurveillance**. 

En pratique :

- Vous recevez un avis de convocation **quatre semaines avant l'examen**. Il précise les dates et contient l'information utile pour vous préparer.
- L'examen est offert pendant une **période de disponibilité de quelques jours**. Sauf exception, vous choisissez le moment qui vous convient à l'intérieur de cette période.
- Au besoin, vous pouvez reporter la date de l'examen dans votre portail MaTÉLUQ ; des exceptions s'appliquent.
- Vérifiez votre ordinateur à l'avance, caméra et micro compris, à l'aide de la page [Matériel informatique recommandé](https://www.teluq.ca/communaute/zone-etudiante/materiel-informatique-recommande) de la TÉLUQ.

{{< boite type="attention" titre="Matériel autorisé : ni IA ni documentation" >}}
L'utilisation d'outils d'intelligence artificielle et la consultation de documentation **ne sont pas autorisées** pendant l'examen.
{{< /boite >}}

Pour tous les détails, consultez la page [Évaluations](https://www.teluq.ca/services/evaluations) de l'Université TÉLUQ.

## Vous préparer à l'examen

- **Relisez les modules 1, 2 et 3.** Commencez par l'encadré « Objectifs d'apprentissage » de chaque module et terminez par sa synthèse finale. Pour chaque objectif, demandez-vous si vous pourriez l'expliquer à une autre personne, exemple à l'appui.
- **Refaites les questionnaires d'autoévaluation** des modules [1]({{< relref "/docs/modules/module-1/autoevaluation" >}}), [2]({{< relref "/docs/modules/module-2/autoevaluation" >}}) et [3]({{< relref "/docs/modules/module-3/autoevaluation" >}}), puis relisez les sections indiquées sous les questions manquées. Comme l'examen, ce sont des questionnaires à choix multiple.
- **Revoyez vos travaux pratiques 1 à 3** et la rétroaction reçue.
- **Lisez du code et prédisez son résultat.** Suivez l'exécution pas à pas en notant la valeur des variables, comme le montre le module 2. Portez une attention particulière à la portée des variables et au passage des arguments par valeur ou par référence. Compilez ensuite les exemples du cours pour vérifier vos prédictions.
- **Justifiez vos choix de conception.** Devant une situation, demandez-vous quels objets interviennent, quelles responsabilités confier à chaque classe, s'il s'agit d'une relation « est un » ou « a un » et si les données sont bien protégées. Plusieurs propositions peuvent fonctionner : la bonne réponse est la plus juste du point de vue orienté objet.
- **Faites l'examen d'entraînement ci-dessous** dans des conditions proches de celles de l'examen : d'une traite, sans compiler le code. Lisez ensuite chaque explication, même pour les questions réussies.

## Examen d'entraînement

Cet examen d'entraînement compte 30 questions à choix multiple. Il n'est pas noté. Choisissez une réponse pour chaque question : la bonne réponse et une explication s'affichent aussitôt, avec un lien vers la section du cours à revoir. Vos réponses ne sont ni enregistrées ni transmises. 

| Partie | Questions | Matière |
|---|---|---|
| A - Module 1 | 1 à 10 | Concepts de l'orienté objet : démarche de conception, classes et objets, encapsulation, modularité, héritage et polymorphisme. |
| B - Module 2 | 11 à 20 | Premiers programmes en C++ : compilation, variables et types, opérateurs, conditions et boucles. |
| C - Module 3 | 21 à 30 | Fonctions, tableaux et chaînes de caractères : paramètres et portée, tableaux, recherche et `std::string`. |

{{< qcm bouton="Recommencer l'examen d'entraînement" >}}
