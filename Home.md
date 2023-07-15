# Tarot Scoreur

Le `Tarot Scoreur` est un projet universitaire créé par 4 étudiants de licence professionnelle développement d'applications pour plateforme mobile de l'IUT de Clermont-Ferrand.

# Objectifs

## Wiki

L'objectif de ce wiki est de fournir toute la documentation nécessaire au projet pour permettre à tout le monde de comprendre notre démarche. Vous pouvez retrouver toutes les explications détaillées des éléments de documentation sur chaque page spécialisé.

## Tarot Scoreur

L'objectif de ce projet est de réaliser une application mobile multiplateforme développée dans le langage C#. Le développement va se dérouler en plusieurs parties tout au long de l'année scolaire.

1. Développement du modèle de données
   - Modèle
   - Entity Framework
   - Tests unitaires (xUnit)
2. Développement de la web API
3. Développement d'un client Web (Blazor)
4. Développement de l'application mobile (Xamarin)

# Utilisation

## Lancer l'application console

1. Se placer le dossier `Sources/TarotDb`
2. Créer la migration avec la commande
   ```
   dotnet ef migrations add myFirstMigration
   ```
3. Se placer le dossier `Sources/Tests/FT_TarotDb`
   ```
   cd ..\Tests\FT_TarotDB\
   ```
4. Créer/Mettre à jour la base de données avec la commande
   ```
   dotnet ef database update --project ..\..\TarotDB\
   ```
5. Lancer le projet `FT_TarobDb` avec la commande
   ```
   dotnet run
   ```

# API
- [API](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Api)

# Ressources annexes

- [Diagramme de cas d'utilisation](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Diagramme-de-cas-d%27utilisation)
- [Diagramme de classes](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Diagramme-de-classes)
- [Diagramme de paquetage](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Diagramme-de-paquetage)
- [Explication des interfaces](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Tarot-Scoreur)

# Contributeurs

- Jordan ARTZET
- Florent MARQUES
- Samuel SIRVEN
- Julien THEME