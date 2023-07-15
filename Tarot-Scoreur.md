FR - [EN](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Tarot-Scoreur-en)

# Tarot Scoreur

## Utilisation

### Menu 


| Logo | Nom | Signification |
| -------- | -------- | -------- |
| <img src="./ressource/icon/accueil.svg" height="50">| Accueil | Permet de revenir à la page d'accueil de l'application     |
| <img src="./ressource/icon/joueur.svg" height="50">| Joueurs | Permet d'accéder à la page des joueurs.     |
| <img src="./ressource/icon/lancer.svg" height="50">| Lancer partie| Permet de lancer une nouvelle partie.     |
| <img src="./ressource/icon/stats.svg" height="50">| Statistiques | Permet d'accéder à la page des statistiques.     |
| <img src="./ressource/icon/parametre.svg" height="50">| Paramètres | Permet d'accéder aux paramètres de l'application.     |

### Accueil
| Vue | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Accueil_Premiere_Connection.svg" width="600"> | Lors de la première connexion l'utilisateur se trouve sur cette page. Il a la possibilité de se connecter, de créer un compte ou de passer en mode hors ligne. |
| <img src="./ressource/sketch/Accueil_Hors_Ligne.svg" width="400"> | Si l'utilisateur a choisi le mode hors ligne, il doit se connecter en rentrant son nom, prénom et son surnom. Si plus tard il passe en mode connecté puis revient en hors ligne il n'aura plus besoin de s'identifier, il sera redirigé à la page suivante.  |
| <img src="./ressource/sketch/Accueil_Connecte.svg" width="400"> | Une fois connecté ou hors ligne, l'utilisateur peut retrouver sur la page d'accueil, la liste de ses parties en cours ainsi qu'un bouton `Jouer` pour lancer une nouvelle partie.|





### Scores
| Vue | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Scores.svg" width="460"> | Cette page affiche des statistiques générales comme le nombre de parties total etc. En cliquant sur le bouton "Classement" cela nous renvoie sur la page "Classement des joueurs" (ci-dessous).  |


#### Classement
| Vue | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Classement_Parties.svg" width="950"> | Cette page affiche la liste des joueurs. Elle est classée au début par ordre décroissant (pour les points) mais l'utilisateur peut également choisir la façon dont il veut trier la liste, pour cela il doit cliquer sur l'icône `Trier` en haut à droite. En cliquant sur l'icône `Calendrier` en haut à gauche, l'utilisateur peut choisir une plage de date. En cliquant sur `Partie` cela le renvoie au classement des parties.|
| <img src="./ressource/sketch/Classement_Joueurs.svg" width="460"> | Cette page affiche la liste des parties. Elle est classée au début par ordre décroissant (pour les points) mais l'utilisateur peut également choisir la façon dont il veut trier la liste, pour cela il doit cliquer sur l'icône `Trier` en haut à droite. En cliquant sur l'icône `Calendrier` en haut à gauche, l'utilisateur peut choisir une plage de date. En cliquant sur `Joueurs` cela le renvoie au classement des joueurs.| |




### Paramètres
<img src="./ressource/sketch/Parametre.svg" width="250">

| Bouton | Description |
| -------- | -------- |
| Règle du tarot | Renvoie sur la page avec toutes les règles du tarot. |
| Modifier profil | Renvoie sur la page permettant de modifier son profil. |
| Déconnexion | Renvoie sur la page d'accueil avec la possibilité de se connecter, s'inscrire ou de passer en mode hors ligne. |
| Mode hors ligne | Renvoie sur la page de connexion au mode hors ligne si l'utilisateur ne s'est jamais connecté, sinon sur la page d'accueil. |
| A propos | Toutes les informations liées aux développeurs. |
| Crédits | -------- |


### Connexion

| Vue | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Connexion.svg" width="250"> | Pour se connecter il faut entrer son adresse mail ainsi que son mot de passe, puis cliquer sur `Valider`. |

### Inscription

| Vue | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Inscription.svg" width="400"> | Pour s'inscrire il faut entrer son prénom, son nom, son surnom (pseudo), son adresse mail, son mot de passe puis le confirmer. Ensuite il ne reste plus qu'à valider.  |


### Partie 

#### Créer une partie

Pour créer une partie, on a deux possibilités : soit cliquer sur le bouton <img src="./ressource/icon/lancer.svg" height="15"> au milieu du menu, soit cliquer sur le bouton `Jouer` sur la page `Accueil`.

| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Lancer_Partie_Menu.svg" width="750">|Cette page affiche toutes les parties en cours. Pour créer une nouvelle partie, il faut cliquer sur `Nouvelle Partie`.|
|<img src="./ressource/sketch/Lancer_Partie.svg" width="500">|Entrer le nom de la partie. La date de début de la partie est entrée automatiquement avec la date actuelle, mais peut-être changée si besoin. Choisissez ensuite les joueurs en cliquant sur `Ajouter un joueur`. Pour créer la partie cliquez sur le bouton `Démarrer`.|
|<img src="./ressource/sketch/Partie.svg" width="500">|Une fois la partie créée, on atterrit sur la page de la partie.|


#### Partie en cours
Accessible depuis la page de création d'une nouvelle partie en cliquant sur le bouton <img src="./ressource/icon/lancer.svg" height="15">, ou bien depuis la page d'accueil.
| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Parties.svg" width="470">|Sur cette page, on retrouve la liste des parties. En cliquant sur une partie, cela nous emmène sur cette dernière. On peut donc consulter les scores actuels ainsi que reprendre ou terminer la partie si elle est encore en cours.|
|<img src="./ressource/sketch/Accueil_Connecte.svg" width="400">|Sur la page d'accueil, on retrouve la liste des parties en cours. Lors du clic sur une partie, nous sommes redirigés vers la page de la partie. Nous pouvons ensuite effectuer les mêmes opérations que la vue précédente.|

##### Ajouter une manche 

| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Partie.svg" width="550">|Pour ajouter une manche à une partie, il faut cliquer sur le bouton `Ajouter une manche` présent sur chaque partie en cours.|
|<img src="./ressource/sketch/Ajouter_Manche.svg" width="500">|Choisissez les différents paramètres de la manche. Une fois toute cette partie terminée, il ne reste plus qu'à valider en cliquant sur le bouton en bas `Valider la manche`. Cela nous ramène ensuite sur la page de la partie.|


### Joueurs

#### Afficher la liste de tous les joueurs
On accède à cette page en cliquant sur le bouton <img src="./ressource/icon/joueur.svg" height="15"> dans le menu.
| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Joueurs.svg" width="410">|On retrouve sur cette page la liste de tous les joueurs. Si l'utilisateur est connecté en mode `En ligne` alors les joueurs affichés seront tous les joueurs possédant un compte en ligne dans la base de données. Si l'utilisateur est connecté en mode `Hors ligne` alors les joueurs affichés seront les joueurs créés en local.|

#### Afficher les informations d'un joueur
On accède à cette page depuis la liste des joueurs lorsque l'utilisateur clique sur un joueur.
| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Joueurs.svg" width="290">|Pour aller sur les informations d'un joueur, il suffit de cliquer sur la case d'un joueur. |
|<img src="./ressource/sketch/Profil.svg" width="200">|Sur cette page, il y a toutes les informations du joueur : son nom et prénom, ses statistiques, ainsi que la liste de ses parties. |

#### Modifier les informations d'un joueur
:warning: Uniquement en mode hors ligne
| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Profil.svg" width="300">|Pour aller modifier les informations d'un joueur, il faut cliquer sur le bouton <img src="./ressource/icon/modifier.svg" height="15"> en haut à gauche qui est disponible sur la page d'un joueur seulement si c'est un joueur local ou si c'est le compte de l'utilisateur connecté.|
|<img src="./ressource/sketch/Modifier_Profil.svg" width="300">|Sur cette page, on peut modifier les informations d'un joueur. En cliquant sur la photo de profil, cela nous emmène à une page pour la modifier (voir ci-dessous).|
|<img src="./ressource/sketch/Photo_Profil.svg" width="590">| Cette page permet de modifier la photo de profil d'un joueur. Plusieurs choix s'offrent à nous, soit on choisit une photo de notre galerie, soit on prend une photo avec sa caméra, soit on peut en choisir une parmi les avatars déjà existants. |

#### Ajouter un nouveau joueur
:warning: Uniquement en mode hors ligne
Pour ajouter un joueur cela se fait depuis la page de `Choix du joueur` ou depuis la liste des joueurs.

| Vue | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Choix_Du_Joueur.svg" width="300">|Depuis la page `Choix du joueur`, il faut cliquer sur le bouton <img src="./ressource/icon/addJoueur.svg" height="15"> en haut à droite.|
|<img src="./ressource/sketch/Joueurs.svg" width="300">|Depuis la liste des joueurs, il faut appuyer sur le bouton `Nouveau Joueur`.|
|<img src="./ressource/sketch/Nouveau_Joueur.svg" width="300">|Pour ajouter un nouveau joueur, il faut entrer son nom, prénom et son surnom. Valider ensuite en cliquant sur le bouton `Valider`.|