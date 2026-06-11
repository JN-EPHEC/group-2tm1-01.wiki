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
│       └── cd-frontend.yml   ───► [GitHub Actions] Lit ce script pour lancer le déploiement
├── client/                   ───► [FRONTEND REACT] Dossier source de l'interface utilisateur
│   ├── public/               ───► Contient les assets statiques publics (images, favicons, logos)
│   ├── src/                  ───► Composants sources React / TypeScript (.tsx, .ts)
│   ├── dist/                 ───► [GÉNÉRÉ PAR BUILD] Fichiers compilés HTML/JS/CSS finaux envoyés au VPS
│   ├── node_modules/         ───► [IGNORÉ] Dépendances locales du Frontend (exclues de Git)
│   ├── .env.development      ───► Variables d'environnement locales pour le développement Front
│   └── package.json          ───► Déclare les scripts de build (npm run build) et les dépendances Front
├── server/                   ───► [BACKEND API] Dossier source de la logique métier
│   ├── src/                  ───► Code source TypeScript de l'API (Routes, Middlewares, Contrôleurs)
│   ├── dist/                 ───► [GÉNÉRÉ PAR COMPILATION] Fichiers JavaScript compilés exécutés par l'API
│   ├── node_modules/         ───► [IGNORÉ] Dépendances locales du Backend (exclues de Git)
│   ├── .env                  ───► [IGNORÉ/SÉCURISÉ] Contient les secrets d'API et clés de la DB
│   └── package.json          ───► Scripts de démarrage de l'API et dépendances Backend
├── vps/                      ───► [INFRASTRUCTURE] Fichiers de configuration pour le serveur distant
│   ├── docker-compose.yml    ───► Orchestre et configure les conteneurs du serveur (API + MariaDB)
│   └── nginx/                ───► Configuration du Reverse Proxy Nginx pour l'aiguillage des requêtes
├── .gitignore                ───► Spécifie les fichiers à exclure du dépôt (dist, node_modules, .env)
└── README.md                 ───► Documentation d'accueil et d'installation du projet