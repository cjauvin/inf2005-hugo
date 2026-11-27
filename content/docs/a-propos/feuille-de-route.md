---
title: "Feuille de route"
weight: 20
# Feuille de route proposée, affichée par le shortcode « feuille-route ».
# Une ligne « groupe » est un intertitre ; une ligne « nom » est une activité.
# Une activité avec « evaluation » est une évaluation (case rose), sinon une période d'étude (case bleue).
# « evaluation » est la clé de l'évaluation dans data/evaluations.yaml, d'où sa pondération est calculée.
feuille_route:
  semaines: 15
  lignes:
    - nom: "Démarrage"
      lien: "/docs/modules/demarrage"
      semaines: [1]
    - groupe: "Module 1"
      lien: "/docs/modules/module-1"
    - nom: "Lecture"
      semaines: [1, 2]
    - nom: "Travail pratique 1"
      lien: "/docs/evaluation/travail-pratique-1"
      evaluation: "travail-pratique-1"
      semaines: [2]
    - groupe: "Module 2"
      lien: "/docs/modules/module-2"
    - nom: "Lecture"
      semaines: [3, 4]
    - nom: "Travail pratique 2"
      lien: "/docs/evaluation/travail-pratique-2"
      evaluation: "travail-pratique-2"
      semaines: [5]
    - groupe: "Module 3"
      lien: "/docs/modules/module-3"
    - nom: "Lecture"
      semaines: [6, 7]
    - nom: "Travail pratique 3"
      lien: "/docs/evaluation/travail-pratique-3"
      evaluation: "travail-pratique-3"
      semaines: [8]
    - nom: "Examen mi-session"
      lien: "/docs/evaluation/examen-mi-session"
      evaluation: "examen-mi-session"
      semaines: [9]
    - groupe: "Module 4"
      lien: "/docs/modules/module-4"
    - nom: "Lecture"
      semaines: [9, 10]
    - nom: "Travail pratique 4"
      lien: "/docs/evaluation/travail-pratique-4"
      evaluation: "travail-pratique-4"
      semaines: [11]
    - groupe: "Module 5"
      lien: "/docs/modules/module-5"
    - nom: "Lecture"
      semaines: [12, 13]
    - nom: "Clôture"
      lien: "/docs/modules/cloture"
      semaines: [13]
    - nom: "Projet"
      lien: "/docs/evaluation/projet"
      evaluation: "projet"
      semaines: [14]
    - nom: "Examen final"
      lien: "/docs/evaluation/examen-final"
      evaluation: "examen-final"
      semaines: [15]
---

# Feuille de route

La feuille de route vous propose un cheminement régulier pendant la session, c’est-à-dire neuf heures d’études toutes les semaines.

Selon votre expertise préalable en programmation informatique et selon vos disponibilités et préférences d’études, vous voudrez peut-être adapter cette feuille de route.

{{< feuille-route >}}
