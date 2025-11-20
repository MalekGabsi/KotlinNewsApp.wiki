#  News App — Documentation Courte
## Description

L’application News App permet aux utilisateurs de consulter les dernières actualités, voir les articles tendances, rechercher des informations, et sauvegarder des articles en favoris pour les lire plus tard.

Elle utilise Jetpack Compose, MVVM, et une base de données Room pour gérer les favoris.

##  Fonctionnalités principales
###  1. Page d’accueil (Home)

Affiche les articles récents.

Met en avant un article “Trending”.

Possibilité de cliquer sur un article pour voir plus de détails.

Barre de recherche (non connectée à une API pour le moment).


Filtres par catégories (All, Sports, Politics, Business…).

###  2. Page des favoris (Bookmark)

Liste les articles sauvegardés par l'utilisateur.

Les données viennent de Room Database.

Chaque article favori est affiché avec une image, un titre, et sa catégorie.

Appuyer sur un article ouvre sa page détaillée.

###  3. Navigation

L’application utilise une barre de navigation inférieure :

 Home

 Favorites

###  4. Données et Architecture

API / Repository : récupère la liste des articles.

ViewModel : gère l’état de chargement et les données observables (Flow).

Room : sauvegarde des articles en favoris.

Compose UI : 100% interface Jetpack Compose.

Technologies utilisées

Kotlin

Jetpack Compose

MVVM

Room Database

Ktor

# Captures des Interfaces 

## Home Interface 

<img width="386" height="841" alt="homeScreen" src="https://github.com/user-attachments/assets/7eba426c-a7a9-4352-9d69-aa93f3dc12cf" />

## Détail Article 

<img width="379" height="846" alt="details" src="https://github.com/user-attachments/assets/99ba5e40-8763-42ea-b7f7-4887aed21d8d" />

## Liste Favoris 

<img width="384" height="843" alt="favoris" src="https://github.com/user-attachments/assets/69fd4cdf-b5d8-4ad6-aa19-26290922c4a6" />

## Database 

<img width="1839" height="457" alt="databaseInspector" src="https://github.com/user-attachments/assets/d00a7cda-a47c-4fad-be11-8fcba1ee48df" />

