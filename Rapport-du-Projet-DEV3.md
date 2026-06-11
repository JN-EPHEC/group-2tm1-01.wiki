# REPORT - Projet de Développement III (Group 2TM1-01)

## 1. Explication du "Refactoring" Initial

* **Choix du code de départ :** Au lancement du projet au second quadrimestre, notre groupe a analysé les projets d'application web individuels réalisés au premier quadrimestre. Nous avons choisi de repartir sur la base de code la plus robuste, modulaire et structurée au niveau de l'API Node.js/Express (notamment pour l'intégration de la couche de données et l'authentification).
* **Difficultés d'adaptation pour les membres de l'équipe :** L'appropriation de cette base de code existante par le reste du groupe a présenté trois défis majeurs :
    1.  **Compréhension de la structure existante :** Il a fallu assimiler l'architecture des routes Express et s'adapter aux conventions de nommage et à la logique de séparation des responsabilités déjà en place.
    2.  **Harmonisation des environnements locaux :** La configuration initiale (variables d'environnement, dépendances spécifiques de packages) différait d'une machine à l'autre, ce qui a nécessité un nettoyage pour standardiser les fichiers `.env`.
    3.  **Gestion des conflits sous Git :** Fusionner des fonctionnalités développées en parallèle sur des branches comme `test-api` vers la branche principale `main` a provoqué d'importants conflits de fusion (notamment sur les fichiers générés automatiquement comme les builds `index.html`). Nous avons dû apprendre à nettoyer notre historique Git et à configurer correctement les fichiers `.gitignore` pour isoler les dossiers de production.

---

## 2. Schéma Explicatif de l'Infrastructure de Déploiement

### Structure Détaillée du Projet Git

Voici l'arborescence complète de notre dépôt et la manière dont chaque sous-dossier interagit avec notre système de conteneurs et de déploiement :

```text
PROJET_DEV3_KINE/
├── .github/
│   └── workflows/
│       └── cd-frontend.yml   ───► [ GitHub Actions ] Lit ce script pour lancer le déploiement
├── client/                   ───► [ FRONTEND REACT ]
│   ├── public/               ───► Contient les assets statiques (images, favicons)
│   ├── src/                  ───► Composants sources React / TypeScript (.tsx, .ts)
│   ├── dist/                 ───► [ GÉNÉRÉ PAR BUILD ] Fichiers compilés HTML/JS/CSS finaux
│   ├── node_modules/         ───► [ IGNORÉ (.gitignore) ] Dépendances locales du projet
│   ├── .env.development      ───► Variables d'environnement locales
│   └── package.json          ───► Scripts de build (npm run build) et