# 🚗 CovoitGo

## Présentation du projet

CovoitGo est une application web de covoiturage qui permet aux utilisateurs de partager leurs déplacements en voiture.

L'application propose deux profils :

- **Conducteur :** peut publier, modifier et supprimer ses trajets, ainsi que gérer les réservations des passagers.
- **Passager :** peut rechercher des trajets, réserver des places et consulter ses réservations.

Les visiteurs peuvent consulter les trajets disponibles et créer un compte pour accéder aux fonctionnalités de l'application.

## Technologies utilisées

- **PHP 8** : développement Back-End avec la programmation orientée objet (POO).
- **MySQL** : gestion de la base de données.
- **PDO** : connexion à la base de données et exécution des requêtes SQL.
- **HTML5** : structure des pages.
- **CSS3 / Bootstrap** : mise en forme et interface utilisateur.
- **JavaScript** : interactions côté client.
- **Git & GitHub** : gestion des versions du projet.
- **PlantUML** : réalisation des diagrammes UML.

## Diagrammes UML

La conception de l'application repose sur deux diagrammes :

1. **Diagramme de cas d'utilisation (Use Case)** : présente les interactions entre les acteurs (Visiteur, Conducteur et Passager) et le système.
2. **Diagramme de classes** : présente les classes, leurs attributs, leurs méthodes, les relations et l'héritage.

Les diagrammes sont disponibles dans le dossier `diagrams/` :

- `use-case.puml`
- `class-diagram.puml`

## Fonctionnalités principales

### Authentification
- Inscription d'un utilisateur.
- Connexion et déconnexion.
- Gestion des rôles (Conducteur et Passager).
- Affichage d'un menu adapté au profil.

### Gestion des trajets
- Publication d'un trajet.
- Modification et suppression de ses propres trajets.
- Recherche par ville de départ et d'arrivée.

### Gestion des réservations
- Réservation d'une ou plusieurs places.
- Consultation des réservations.
- Confirmation ou refus des réservations par le conducteur.
- Vérification du nombre de places disponibles.


## Sécurité

L'application utilise plusieurs mécanismes de sécurité :

- Requêtes préparées avec PDO pour prévenir les injections SQL.
- Hachage des mots de passe avec `password_hash()`.
- Vérification des mots de passe avec `password_verify()`.
- Validation des données envoyées par les formulaires.
- Protection contre les failles XSS avec `htmlspecialchars()`.
- Gestion des sessions utilisateur.
- Contrôle d'accès selon le profil.
- Vérification de la disponibilité des places avant chaque réservation.

## Auteur

Projet réalisé dans le cadre d'un brief pédagogique de développement Back-End PHP orienté objet.# CovoitGo-_V2-
