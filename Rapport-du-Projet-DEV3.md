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
├── server/                   ───► [BACKEND API] Dossier source de la logique métier
│   ├── src/                  ───► Code source TypeScript de l'API (Routes, Middlewares, Contrôleurs)
├── vps                       ───► [INFRASTRUCTURE] Fichiers de configuration pour le serveur distant
└── README.md                 ───► Documentation d'accueil et d'installation du projet
```

## 3. Explication des designs patterns utilisé
L'architecture de notre application a été pensée pour être évolutive et facile à maintenir. Pour cela, nous avons implémenté deux Design Patterns majeurs. 

**A. Le pattern MVC (Model-View-Controller)**

**Où l'avons-nous implémenté ?**
Il s'agit de l'architecture globale qui sépare notre projet en trois couches distinctes :

**Le Modèle (Model)** : Représenté par la structure de notre base de données Supabase, les types TypeScript associés (dossier `server/src/types/`) et la logique d'accès aux données (dossier `server/src/services/`).

**La Vue (View)** : L'intégralité de notre frontend développé en React/Vite (dossier `client/`). Cette couche gère exclusivement le rendu de l'interface utilisateur.

**Le Contrôleur (Controller)** : L'API Express.js qui fait le pont entre la vue et le modèle (dossiers `server/src/controllers/` et `server/src/routes/`). Le contrôleur intercepte les requêtes de la vue (ex: requête POST pour créer une commande), sollicite le modèle pour traiter la donnée, puis renvoie le résultat à la vue.

**L'objectif principal** était la Séparation des Responsabilités. En isolant l'affichage (Vue) de la logique métier (Modèle/Contrôleur), nous avons pu segmenter le travail au sein du groupe (une partie de l'équipe sur le React, l'autre sur l'API) sans créer de dépendances bloquantes.

**B. Le pattern Singleton**

* **Où l'avons-nous implémenté ?**
  Nous l'avons utilisé spécifiquement pour la gestion de la connexion à notre base de données Supabase au sein du backend (fichier `server/src/config/supabase.ts`). Dans ce fichier, nous créons et exportons une **instance unique** du client Supabase (`export const supabase = createClient(...)`).

* **Pourquoi ce choix technique ?**
  Sans ce pattern, chaque service (gestion des produits, gestion des commandes, etc.) qui aurait besoin de lire ou d'écrire en base de données risquerait de créer sa propre connexion indépendante vers Supabase. En garantissant qu'une seule instance globale (le Singleton) soit partagée à travers toute l'application, nous évitons la surcharge mémoire, nous limitons le nombre de connexions simultanées à l'API distante, et nous centralisons la configuration (gestion des clés secrètes) en un point unique.


## 4. Capture d'écran du rapport de test Coverage

Voici le rapport de test Coverage par rapport à Order service

<img width="1500" height="460" alt="image" src="https://github.com/user-attachments/assets/8dc1b9f7-d5e2-460f-b462-94cba09633d8" />
 