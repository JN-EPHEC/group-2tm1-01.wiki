
# Cahier des charges – Application de comptabilité locale pour kinésithérapeute :
## 1. Présentation du projet
### Nom du projet
Kiné-Web
### Auteurs
Jiale Wu – Bastien Eloin – Victor Somers
### Date
19/04/2026
### Contexte
Ce projet est réalisé dans le cadre du cours de Développement Informatique III.
L’objectif est de concevoir une application web complète reprenant une base de code existante issue des TPs précédents afin de simuler un contexte réel de reprise et d’évolution d’un projet logiciel.
### Objectif de l’application
Développer une application web hébergée localement permettant à une kinésithérapeute de gérer simplement sa comptabilité professionnelle.
L’application permettra :
* 	l’enregistrement des entrées financières ;
* 	l’enregistrement des sorties financières ;
* 	le suivi annuel et mensuel du chiffre d’affaires ;
* 	la recherche et le filtrage des opérations ;
* 	la sécurisation des données utilisateurs.
Le projet mettra également en œuvre une architecture web moderne avec API backend, frontend réactif, sécurité, tests et déploiement.

## 2. Public cible
### Utilisateurs concernés
Kinésithérapeute indépendante.
### Niveau informatique
Faible à intermédiaire.
L’interface devra :
*      être intuitive ;
* 	réduire le nombre d’actions nécessaires ;
* 	limiter les erreurs utilisateur.
### Besoins principaux
* 	Centraliser les données comptables ;
* 	Visualiser rapidement les revenus ;
* 	Gérer les dépenses professionnelles ;
* 	Retrouver rapidement une opération.

## 3. Fonctionnalités
### Fonctionnalités principales
### Authentification
* 	Création de compte
* 	Connexion utilisateur
* 	Déconnexion
* 	Gestion sécurisée via JWT
* 	Refresh Token via Cookie HttpOnly
### Gestion comptable
* 	Ajout d’une entrée financière
* 	Ajout d’une sortie financière
* 	Modification d’une opération
* 	Suppression d’une opération
### Visualisation
* 	Tableau récapitulatif global
* 	Tableau par année
* 	Tableau mensuel
* 	Total des revenus
* 	Total des dépenses
* 	Total restant impayé
### Recherche
* 	Recherche par numéro d’attestation
* 	Filtrage par mois
* 	Filtrage par année
### Interface
* 	Navigation protégée
* 	Pages publiques
* 	Pages privées
### Fonctionnalités secondaires
* 	Commentaires sur les opérations
* 	Confirmation avant suppression
* 	Affichage visuel différencié recettes/dépenses

## 4. Architecture fonctionnelle
Accueil<br>   
↓<br>
Authentification<br>
↓<br>
Tableau récapitulatif<br>
↓<br>
Gestion des années<br>
↓<br>
Gestion des opérations<br>
↓<br>
Visualisation des statistiques<br>

## 5. Architecture technique
### Backend
Technologies :
* 	Node.js
* 	Express.js
* 	TypeScript
Architecture :
* 	Controllers
* 	Services
* 	Routes
* 	Middleware
Fonctionnalités :
* 	API REST
* 	Gestion centralisée des erreurs
* 	Validation des données
* 	Documentation API
### Base de données
Technologies :
* 	PostgreSQL
* 	Supabase
* 	ORM (Sequelize)
Éléments :
* 	Migrations
* 	Modèle relationnel
* 	Historique comptable
### Frontend
Technologies :
* 	React
* 	Vite
Fonctionnalités :
* 	Hooks React
* 	Gestion des états
* 	Pages publiques
* 	Pages protégées
* 	Consommation API via fetch

## 6. Sécurité
Authentification :
* 	JWT
* 	Refresh Token
* 	Cookie HttpOnly
* 	Hash des mots de passe (bcrypt)
Protection OWASP :
1.	Protection contre Injection SQL
→ ORM + validation
2.	Protection contre Broken Authentication
→ JWT + expiration + refresh token
3.	Protection contre Sensitive Data Exposure
→ Cookies sécurisés + mots de passe hashés
Sécurisation :
* 	Validation serveur
* 	Gestion des erreurs
* 	Contrôle des accès

## 7. Qualité logicielle
Tests :
* 	Jest
Objectifs :
*	Couverture ≥ 60 %
Tests réalisés :
* 	Services
* 	Routes critiques
* 	Authentification
Design Patterns :
1.	Singleton
→ connexion base de données
2.	Strategy / Service Layer
→ séparation logique métier
Outils :
* 	Git
* 	GitHub
* 	GitHub Projects

## 8. Déploiement
Infrastructure :
Frontend<br>
→ Nginx<br>

Backend<br>
→ Docker<br>

CI/CD<br>
→ GitHub Actions<br>

Hébergement :<br>
→ VPS OVH<br>

Pipeline :<br>
Push GitHub<br>
↓<br>
Tests automatiques<br>
↓<br>
Build<br>
↓<br>
Déploiement<br>

## 9. Livrables attendus
* 	Code source complet
* 	README.md
* 	REPORT.md
* 	URL de production
* 	Couverture des tests
* 	Documentation technique
* 	Démonstration finale

## 10. Critères de réussite
Fonctionnel :
* 	Gestion comptable opérationnelle
* 	Interface claire
Technique :
* 	API REST fonctionnelle
* 	Auth sécurisée
* 	Déploiement accessible
Qualité :
* 	Tests ≥ 60 %
* 	Architecture maintenable
Académique :
* 	Respect complet du cahier des charges du cours

## 11. Contraintes
* 	Réutilisation d’une base de code TP existante
* 	Travail collaboratif Git
* 	Déploiement obligatoire
* 	Documentation obligatoire
* 	Architecture expliquée lors de la défense

## 12. Perspectives d’évolution
* 	Export PDF
* 	Export Excel
* 	Multi-utilisateurs
* 	Sauvegarde automatique
* 	Dashboard analytique
* 	Statistiques comptables avancées
