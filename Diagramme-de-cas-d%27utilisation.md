# Diagramme de cas d'utilisation

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor Player
actor User
actor Anonymous
Anonymous <|-right- User
User <|-right- Player

rectangle TarotScoreur {
    Anonymous --> (Créér un compte)
    Anonymous --> (Se connecter)

    User -down-> (Lister les joueurs)
    Player --> (Ajouter un joueur)
    Player --> (Modifier un joueur)

    User --> (Gérer les parties)
        (Gérer les parties) <.. (Faire une action de partie) : extends
            (Faire une action de partie) <|-- (Ajouter une manche)
            (Faire une action de partie) <|-- (Terminer la partie)
        (Gérer les parties) <.. (Lister les parties) : extends
        (Gérer les parties) <.. (Créer une partie) : extends
    User --> (Voir les statistiques)
    User --> (Voir le classement)
}
@enduml
```

Un `Anonymous` représente une personne anonyme à l'application, celle-ci aura deux choix lorsqu'elle lancera l'application :

- Créer un compte si elle n'a pas de compte.
- Se connecter à son compte si elle en possède déjà un.

Un `User` représente une personne qui utilise l'application en mode en ligne, celle-ci a accès à plusieurs fonctionnalités dans l'application :

- Lister les joueurs de l'application
- Gérer ses parties comme :
    - Créer une nouvelle partie  
    - Lister ses parties
    - Accéder à l'une de ses parties pour réaliser une action, comme ajouter une manche pour la continuer, ou de terminer la partie
- Voir le classement des joueurs dans l'application.

Un `Player` représente une personne qui utilise l'application en mode hors-ligne c'est à dire que celle-ci ne disposera pas des fonctionnalités en ligne, elle pourra donc :

- Ajouter un nouveau joueur qu'elle pourra ajouter dans ses futures parties.
- Modifier un joueur déjà existant.

Bien sûr les fonctionnalités du `Player` ne seront que dans le mode hors-ligne de l'application et ne seront donc pas stockées dans notre base de données en ligne.