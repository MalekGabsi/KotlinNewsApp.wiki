# 📰 News App — Documentation Courte
## 📌 Description

L’application News App permet aux utilisateurs de consulter les dernières actualités, voir les articles tendances, rechercher des informations, et sauvegarder des articles en favoris pour les lire plus tard.

Elle utilise Jetpack Compose, MVVM, et une base de données Room pour gérer les favoris.

## 📱 Fonctionnalités principales
🔹 1. Page d’accueil (Home)

Affiche les articles récents.

Met en avant un article “Trending”.

Possibilité de cliquer sur un article pour voir plus de détails.

Barre de recherche (non connectée à une API pour le moment).

Filtres par catégories (All, Sports, Politics, Business…).

🔹 2. Page des favoris (Bookmark)

Liste les articles sauvegardés par l'utilisateur.

Les données viennent de Room Database.

Chaque article favori est affiché avec une image, un titre, et sa catégorie.

Appuyer sur un article ouvre sa page détaillée.

🔹 3. Navigation

L’application utilise une barre de navigation inférieure :

🏠 Home

❤️ Favorites

🔹 4. Données et Architecture

API / Repository : récupère la liste des articles.

ViewModel : gère l’état de chargement et les données observables (Flow).

Room : sauvegarde des articles en favoris.

Compose UI : 100% interface Jetpack Compose.

Technologies utilisées

Kotlin

Jetpack Compose

MVVM

Room Database

Ktor / Retrofit (selon ton code)

Coil (chargement d’images)

## 🎯 Objectif de l’application

Offrir une interface moderne et simple pour consulter l’actualité et sauvegarder des articles pour les lire ultérieurement.