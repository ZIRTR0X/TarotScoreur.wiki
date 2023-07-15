[FR](https://codefirst.iut.uca.fr/git/jordan.artzet/SFJJ-TarotScoreur/wiki/Tarot-Scoreur) - EN

# Tarot Scoreur

## Usage

### Menu 


| Logo | Name | Meaning |
| -------- | -------- | -------- |
| <img src="./ressource/icon/accueil.svg" height="50">| Home | Allows you to return to the home page of the application.     |
| <img src="./ressource/icon/joueur.svg" height="50">| Players | Allows you to access the players' page.     |
| <img src="./ressource/icon/lancer.svg" height="50">| Start game| Allows you to start a new game.     |
| <img src="./ressource/icon/stats.svg" height="50">| Statistics | Allows you to access the statistics page.     |
| <img src="./ressource/icon/parametre.svg" height="50">| Settings | Allows you to access the application's settings.     |

### Home
| View | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Accueil_Premiere_Connection.svg" width="600"> | The first time the user logs in, he is on this page. He/she has the option to log in, create an account or switch to offline mode. |
| <img src="./ressource/sketch/Accueil_Hors_Ligne.svg" width="400"> | If the user has chosen the offline mode, he/she must log in by entering his/her name, first name and nickname. If the user later switches to online mode and then back to offline mode, he/she will no longer need to identify himself/herself and will be redirected to the next page.  |
| <img src="./ressource/sketch/Accueil_Connecte.svg" width="400"> | Once connected or offline, the user can find on the home page, the list of his current games as well as a button `Play` to start a new game.|





### Scores
| View | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Scores.svg" width="460"> | This page displays general statistics such as total number of games etc. Clicking on the "Ranking" button takes us to the "Player Ranking" page (below).  |


#### Ranking
| View | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Classement_Parties.svg" width="950"> | This page displays the list of players. It is sorted in descending order at first (for points) but the user can also choose how he wants to sort the list by clicking on the `Sort` icon at the top right. By clicking on the `Calendar` icon at the top left, the user can choose a date range. Clicking on `Party` takes the user back to the party ranking.|
| <img src="./ressource/sketch/Classement_Joueurs.svg" width="460"> | This page displays the list of games. It is initially sorted in descending order (for points) but the user can also choose how to sort the list by clicking on the `Sort` icon at the top right. By clicking on the `Calendar` icon at the top left, the user can choose a date range. Clicking on the `Players` icon takes the user back to the player ranking.| |




### Settings
<img src="./ressource/sketch/Parametre.svg" width="250">

| Bouton | Description |
| -------- | -------- |
| Rule of tarot | Return to the page with all the tarot rules. |
| Edit profile | Returns you to the page where you can modify your profile. |
| Disconnect | Returns to the home page with the option to log in, register or go offline. |
| Offline mode | Returns to the offline login page if the user has never logged in, otherwise to the home page. |
| About us | All information related to the developers. |
| Credits | -------- |


### Connection

| View | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Connexion.svg" width="250"> | To connect you must enter your email address and password, then click on `Validate`. |

### Registration

| View | Description |
| -------- | -------- |
| <img src="./ressource/sketch/Inscription.svg" width="400"> | To register you must enter your first name, last name, nickname, email address, password and then confirm. Then you just have to validate.  |


### Game 

#### Create a game

To create a game, you have two possibilities: either click on the button <img src="./ressource/icon/lancer.svg" height="15"> in the middle of the menu, or click on the `Play` button on the `Home` page.

| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Lancer_Partie_Menu.svg" width="750">|This page displays all the games in progress. To create a new game, click on `New Game`.|
|<img src="./ressource/sketch/Lancer_Partie.svg" width="500">|Enter the name of the game. The start date of the game is entered automatically with the current date, but can be changed if needed. Then choose the players by clicking on `Add a player`. To create the game click on the `Start` button.|
|<img src="./ressource/sketch/Partie.svg" width="500">|Once the game is created, you land on the game page.|


#### Game in progress
Accessible from the creation page of a new game by clicking on the button <img src="./ressource/icon/lancer.svg" height="15">, or from the home page.
| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Parties.svg" width="470">|On this page, we find the list of games. Clicking on a game will take us to that game. We can consult the current scores as well as resume or end the game if it is still in progress.|
|<img src="./ressource/sketch/Accueil_Connecte.svg" width="400">|On the home page, we find the list of the games in progress. When we click on a game, we are redirected to the game page. We can then perform the same operations as the previous view.|

##### Add a sleeve 

| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Partie.svg" width="550">|To add a round to a game, you must click on the `Add a round` button present on each game in progress.|
|<img src="./ressource/sketch/Ajouter_Manche.svg" width="500">|Choose the different parameters of the run. Once all this part is done, you just have to validate by clicking on the button at the bottom `Validate run`. This will take us back to the game page.|


### Players

#### Display the list of all players
You can access this page by clicking on the button <img src="./ressource/icon/joueur.svg" height="15"> in the menu.
| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Joueurs.svg" width="410">|This page lists all the players. If the user is logged in as `Online` then the players displayed will be all the players with an online account in the database. If the user is logged in in `Offline` mode then the players displayed will be the players created locally.|

#### View a player's information
This page is accessed from the player list when the user clicks on a player.
| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Joueurs.svg" width="290">|To go to a player's information, just click on the player's box. |
|<img src="./ressource/sketch/Profil.svg" width="200">|On this page, there is all the information of the player: his name and surname, his statistics, as well as the list of his games. |

#### Modify a player's information
:warning: Only in offline mode
| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Profil.svg" width="300">|To change the information of a player, click on the button <img src="./ressource/icon/modifier.svg" height="15"> in the upper left corner which is only available on a player's page if it is a local player or if it is the logged in user's account.|
|<img src="./ressource/sketch/Modifier_Profil.svg" width="300">|On this page, we can modify the information of a player. Clicking on the profile picture takes us to a page to edit it (see below).|
|<img src="./ressource/sketch/Photo_Profil.svg" width="590">| This page allows you to change the profile picture of a player. There are several choices, either we choose a picture from our gallery, or we take a picture with our camera, or we can choose one from the existing avatars. |

#### Add a new player
:warning: Only in offline mode
To add a player you have to go to the `Choose a player` page or to the list of players.

| View | Description |
| -------- | -------- |
|<img src="./ressource/sketch/Choix_Du_Joueur.svg" width="300">|From the "Player's choice" page, click on the button <img src="./ressource/icon/addJoueur.svg" height="15"> at the top right.|
|<img src="./ressource/sketch/Joueurs.svg" width="300">|From the list of players you should press the button `New Player`.|
|<img src="./ressource/sketch/Nouveau_Joueur.svg" width="300">|To add a new player, you must enter his name, first name and nickname. Then validate by clicking on the button `Validate`.|