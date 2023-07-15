# Diagramme de paquetage

```plantuml
@startuml

package Model

package Tarot2B2Model
package TarotDb

package Tests

package StubLib
package StubContext


Model <-[dashed]- StubLib
TarotDb <-[dashed]- StubContext
TarotDb <-[dashed]- Tarot2B2Model
Tarot2B2Model <-[dashed]- Tests
StubLib <-[dashed]- Tests
StubContext <-[dashed]- Tests
Model <-[dashed]- Tarot2B2Model
@enduml
```

### Model
_____
Définit comment nous allons utiliser nos données dans l'application grâce à des classes, énumérations, interfaces...

Par ce procédé nous pourrons donc faire fonctionner nos données comme nous le souhaitons. `Model` est le cœur  de l'application, sans lui rien ne fonctionne.

### TarotDb
_______
Regroupe toutes les entités de l'application ainsi que la base de données. Fournit la correspondance des classes du modèle pour le stockage dans la base de données. Cet assemblage permet aussi de définir les interactions  avec la base de données et représente la base de données.
    
Cet assemblage utilise `Entity Framework Core`, qui est l'ORM (object-relational mapping) utilisé par les applications .NET. Un ORM permet de faire le lien entre une application et une base de données relationnelle en simulant une base de données orientée objet. Il définit une correspondance entre les schémas de la base de données et les classes de l'application.

### Tarot2B2Model
_______
Permet de faire l'intermédiaire entre `Model` et `TarotDb`, il va adapter les données de chacun pour qu'ils puissent se comprendre. Il va permettre notamment de convertir des entités de la base de données vers des entités du modèle et inversement.

`Tarot2B2Model` doit donc connaître `Model` et `TarotDb` pour faire l'intermédiaire donc il dépend de ceux-ci.

### StubLib
_______
La bibliothèque de classe `StubLib` permet de fournir un jeu de données des classes du `Model`. `StubLib` est utilisé par l'assemblage de `Tests` pour s'assurer que chaque test possède les mêmes données lors leur exécution.

`StubLib` doit donc connaître `Model` pour pouvoir fournir le jeu de données des classes du `Model`.

### StubContext
_______
Permet de fournir un jeu de données prédéfini pour la base de données. Il définit aussi un contexte permettant d'intéragir avec les données de tests. Il est utilisé notamment dans les tests sur la partie Entity Framework pour s'assurer que chaque test possède les mêmes données dans la base lors leur exécution.

`StubContext` doit connaître `TarotDb` pour fournir les données pour la base de données et donc les entités présentes dans `TarotDb`.

### Tests
______
Dossier contenant les tests de notre application, ces tests sont indispensables, ils nous permettent de vérifier le bon fonctionnement de l'application ainsi que d'éviter toute régression lors de l'ajout de nouvelles fonctionnalités.

`Tests` doit connaître `StubLib`, `StubContext` et `Tarot2B2Model` pour effectuer tous les tests nécessaires au bon fonctionnement de l'application. `Tests` hérite de toutes les dépendances des assemblages cités précedemment donc `Model` et `TarotDb`.