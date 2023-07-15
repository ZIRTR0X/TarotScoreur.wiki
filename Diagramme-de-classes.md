# Description du diagramme de classes

## Sommaire
  - [Modèle](#modèle)
    - [Player, User et Group](#player-user-et-group)
    - [IRules, FrenchTarotRules, Validity](#irules-frenchtarotrules-validity)
    - [Game et Hand](#game-et-hand)
      - [Enumérations](#enumerations)
    - [Ranking](#ranking)
    - [Manager, DataManager](#manager-datamanager)
  - [Entity Framework](#entity-framework)
    - [TarotDb](#tarotdb)
      - [Entités](#entites)
      - [TarotDbContext](#tarotdbcontext)
    - [Tarot2B2Model](#tarot2b2model)
      - [Mapper, EnumsMapper](#mapper-enumsmapper)
      - [Méthodes d'extension](#methodes-dextension)
      - [DbLoader, DbSaver](#dbloader-dbsaver)
  - [Patrons de conception](#patrons-de-conception)
  	- [Façade](#façade)
    - [Fabrique simple](#fabrique-simple)
    - [Stratégie](#stratégie)

## Modèle
```plantuml
@startuml
interface ILoader
interface ISaver

interface Irules
enum Validity

enum Bidding
enum Chelem
enum PetitResult
enum Poignee
object Biddings

Manager -right-> DataManager

Manager .left.> RulesFactory

Manager ..> Game
Manager ..> Hand 

Manager .up.> Group
Manager .up.> User
Manager .left.> Player : "   "

Manager .right.> Ranking

DataManager --> ILoader
DataManager --> ISaver

RulesFactory ..> Irules
Irules .left.> Validity
FrenchTarotRules .up.|> Irules
FrenchTarotRules .up.> Bidding
FrenchTarotRules .up.> Chelem
FrenchTarotRules .up.> PetitResult
FrenchTarotRules .up.> Poignee

Game -right-> "*" Hand : "     "
Game --> "            *" Player
Game --> Irules

Hand ..> Player
Hand --> Irules
Hand ---> Chelem
Hand ---> PetitResult
Hand --> "Dictionary<Player, (Bidding,Poignee)>               " Biddings
Biddings -down-> Bidding
Biddings -down-> Poignee

Player <|-up- User
Player "*" <-up-  Group
Player <-up- PlayerData
@enduml
```
:information_source: À noter : Les classes [`Player`](#player), [`PlayerData`](#ranking), [`User`](#user), [`Group`](#group), [`Game`](#game) et [`Hand`](#hand) ont toutes leurs propriétés en initOnly.
Cela signifie que les propriétés ne peuvent être modifiées qu'une seule fois, lors de la création de l'objet. Cela permet de garantir l'intégrité des données.
Les seules actions pouvant être effectuées sont `Add`, `Remove` et `Clear` sur les collections.
À l'heure actuelle, seulement les méthodes Add sont implémentées.

### Player, User et Group
```plantuml
@startuml

class Player {
    + /Id: ulong
    + /FirstName: string
    + /LastName: string
    + /Nickname: string
    + /Avatar: string
}

class User {
    + /Email: string
    + /Password: string
}

class Group {
	+ /Id: ulong
    + /Name: string
    + AddPlayer(Player player): boolean
    + RemovePlayer(Player player): boolean
}

Player <|-down- User
Group -left-> "+/Players *" Player : "                  "

@enduml
```

##### Player
Représente un joueur de Tarot en local dans l'application. Il contient un identifiant unique, un nom, un prénom, un surnom et un avatar. 

##### User
Représente un joueur qui est connecté avec un compte en ligne sur l'application. Il possède donc un mail et mot de passe en plus des informations d'un [`Player`](#player).  

##### Group
Représente un ensemble de joueurs qui jouent souvent ensemble et qui permet de retrouver tous les joueurs présents pour lancer une partie. Ce groupe contient un nom pour différencier chaque groupe.

##### Relation d'héritage
La relation d'héritage entre [`User`](#user) et [`Player`](#player) est dûe au fait qu'un [`Player`](#player) est seulement un joueur en local tandis qu'un [`User`](#user) est un joueur en ligne. Il possède donc plus d'attributs car la notion de compte rentre en jeu.

:information_source: À noter : les 3 classes [`Player`](#player), [`User`](#user) et [`Group`](#group) possèdent un comparateur qui permet de vérifier l'égalité de deux objets sur toutes les propriétés de l'objet.

### IRules, FrenchTarotRules, Validity

```plantuml
@startuml Class Diagram


enum Validity {
    
    Unknown
    Valid
    NotEnoughPlayers
    EnoughPlayers
    TooManyPlayers
    NoTaker
    TooManyKing
    InvalidChelem
    PlayerShallHaveBidding
    TakerShallHaveAScore
    TakerNegativeScore
    TakerTooManyPoints
}



enum Poignee {

}

enum PetitResult {

}

enum Chelem {

}

enum  Bidding {

}


interface IRules {

    +/MinNbPlayers: int
    +/MaxNbPlayers: int
    +/MinNbPlayersForKing: int
    +/MaxNbKing: int
    +/Name: string

    {abstract} +IsGameValid(game: Game): Validity
    {abstract} +IsHandValid(hand: Hand): Validity
    {abstract} +GetHandScore(hand: Hand): IReadOnlyDictionary<Player, int>
}

class RulesFactory {
    -PRules: ReadOnlyDictionary<string, IRules>
}

class FrenchTarotRules {

    -_oudlersPoints: Dictionary<int,int> {readonly}
    -_biddingPrice: Dictionary<Bidding,int> {readonly}
    -_multiplicators: Dictionary<Bidding, int> {readonly}
    -_primesPoignee: Dictionary<Poignee, int> {readonly}
    -_primesChelem: Dictionary<Chelem, int> {readonly}
    -_primesAuBout: int {readonly}

    +IsGameValid(game: Game): Validity
    +IsHandValid(hand: Hand): Validity
    +GetHandScore(hand: Hand): IReadOnlyDictionary<Player, int>

    -GetAllPlayersScore(hand: Hand, takerScore: int): IReadOnlyDictionary<Player, int>
    {static} -GetPrimeAuBout(petitResult: PetitResult): int
    {static} -GetNumberofOudlers(hand: Hand): int
    -GetOudlersPoints(nbOudlers: int): int
    {static} -GetTruePointOfTaker(takerScore: int, neededScore: int): int
    -GetMultiplicator(bidding: Bidding): int
    -GetPrimePoignee(poignee: Poignee): int
    -GetPrimeChelem(chelem: Chelem): int
    -IsTakerScoreValid(takerScore: int): Validity
    -IsPlayersBiddingValid(iBiddings: IEnumerable<Bidding>): Validity
    {static} -IsChelemValid(hand: Hand): Validity
    
    

}

IRules .> Validity
RulesFactory --> "+/Rules: Dictionary<string, IRules>" IRules

FrenchTarotRules ..> Poignee
FrenchTarotRules ..> PetitResult
FrenchTarotRules ..> Chelem
FrenchTarotRules ..> Bidding
FrenchTarotRules ---|> IRules


@enduml

```

##### Validity
Énumération représentant les différents états de validité pour une partie de tarot. Ces différents états de validité vont nous permettre de savoir ce qui n'est pas valide en cas d'invalidité lors de la vérification de la validité des parties et des manches. Cette énumération sera donc utilisée dans l'ensemble des règles créées à partir de [`IRules`](#irules).

##### IRules
Interface qui représente la base sur laquelle toutes les règles de tarot seront dans l'application. Chaque règle de tarot sera différenciée par son nom de classe, et devra implémenter des méthodes permettant de valider une partie, de valider les manches d'une partie et de calculer le score des joueurs pour chaque manche.

##### FrenchTarotRules
Représente les règles du tarot français. Elle permet donc de voir si une partie est valide, si les différentes manches le sont aussi ainsi que de calculer le score des joueurs pour chaque manche selon les règles françaises traditionnelles.

### Game et Hand

```plantuml
@startuml Class Diagram
interface IRules
class Game {
    +/Id: ulong
    +/Name: string
    +/StartDate: DateTime
    +/EndDate: DateTime?

    +AddPlayer(player: Player): boolean
    +AddPlayers(players: Player[]): boolean
    +AddHand(hand: Hand): boolean
    +AddHands(hands: Hand[]): boolean
    +IsGameValid(out validity: Validity): boolean
    +GetScore(): Ienumerable<IReadOnlyDictionary<Player, int>>
    
}
class Hand {
    +/Id: ulong
    +/Number: int
    +/Date: DateTime
    +/TakerScore: int
    +/TwentyOne: bool?
    +/Excuse: bool?

    +AddBidding(player: Player, bidding: Bidding, poignee: Poignee): boolean
    +AddBiddings(biddings: KeyValuePair<Player, (Bidding, Poignee)>[]): boolean
    +IsHandValid(out validity: Validity): boolean
}

enum Chelem{
    Unknown = 0
    Announced = 1
    Success = 2
    Fail = 4
    NotAnnouncedSuccess = Success
    AnnouncedSuccess = Announced | Success
    AnnouncedFail = Announced | Fail
}
enum PetitResult{
    Unknown = 0
    Owned = 1
    NotOwned = 2
    Lost = 4
    AuBout = 8
    AuBoutOwned = Owned | AuBout
    LostAuBout = Lost | AuBout
}
enum Bidding{
    Unknown = 0
    Prise = 1
    Petite = Prise | 2
    Garde = Prise | 4
    GardeSansLeChien = Prise | 6
    GardeContreLeChien  = Prise | 8
    Opponent = 16
    King = 32
}
enum Poignee{
    None = 0
    Simple = 1
    Double = 2
    Triple = 3
}
object Biddings
enum Validity{}

Game --> "+/Hands {ordered, unique} *" Hand
Game -left-> " * +/Players {ordered, unique}" Player : "                                                   "
Game --> "+/Rules" IRules

Hand --> "+/Rules" IRules
Hand --> "+/Petits" PetitResult
Hand --> "+/Chelem" Chelem
Hand ---> "+/Biddings: Dictionary<Player, (Bidding,Poignee)>" Biddings
Hand ..> Player

Biddings --> Bidding
Biddings --> Poignee

IRules ..> Validity
@enduml
```

##### Game
Représente une partie en local sur l'application. Elle est composée d'un identifiant unique, d'un nom, d'une date de début et de fin, d'une liste de `Player`, d'une liste de  [`Hand`](#hand) et d'une référence vers les règles utilisées ([`IRules`](#irules)) pour cette partie.

##### Hand
Représente une manche en local sur l'application. Elle est composée d'un identifiant unique, d'un numéro, d'une date, d'un score du preneur, de 2 booléens indiquant si le preneur possède le 21 et/ou l'excuse, d'un dictionnaire de  [`Player`](#player) ayant comme valeur leurs différents paris représentés par un tuple ([`Bidding`](#bidding),[`Poignee`](#poignee)) et d'une référence vers les règles utilisées ([`IRules`](#irules)) pour cette manche.

L'utilisation d'un tuple pour les paris a été choisie pour éviter la création d'une classe qui ne stockerait que 2 enums. Cela permet de simplifier leur création et leur utilisation.

ℹ️ À noter : Les classes [`Game`](#game) et [`Hand`](#hand) possèdent un comparateur qui permet de vérifier l'égalité de deux objets sur toutes les propriétés de l'objet.

#### Enumérations {#enumerations}

##### Chelem
Énumération représentant les différents états d'un [`Chelem`](#chelem). Cette énumération sera utilisée dans [`FrenchTarotRules`](#frenchtarotrules) pour déterminer les points à attribuer ou retirer au parieur.

##### PetitResult
Énumération représentant les différents états d'un [`Petit`](#petitresult). Cette énumération sera utilisée premiérement dans [`FrenchTarotRules`](#frenchtarotrules) pour savoir si le parieur possède le petit ou non, puis pour les différentes mains.

##### Bidding
Énumération représentant les différents paris possibles. Cette énumération sera utilisée dans [`FrenchTarotRules`](#frenchtarotrules) pour déterminer le multiplicateur de score à appliquer au parieur.

##### Poignee
Énumération représentant les différents types de poignées possibles. Cette énumération sera utilisée dans [`FrenchTarotRules`](#frenchtarotrules) pour déterminer la prime de score à appliquer au parieur.

### Ranking

:warning: :construction: :construction: 
En cours d'écriture

### Manager, DataManager

```plantuml
@startuml Class Diagram

package Model {

class Manager {
    +SetDataManager(iLoader: ILoader, iSaver : ISaver) : void
    +SavePlayer(player : Player) : Task<Player>
    +LoadAllPlayer(page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadAllPlayerByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByFirstName(firsName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByLastName(lastName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByNickname(nickname : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByFirstNameAndLastName(lastName : string, firstName : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByFirstNameAndNickname(firstName : string, nickname : string, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByLastNameAndNickname(lastName : string, nickname : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +CreatePlayer(firstName : string, lastName : string, nickname : string, avatar : string) : Player
    +SaveGame(game : Game) : Task<Game>
    +LoadGameByName(name : string) : Task<Game?>
    +LoadGameByStartDate(startDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByEndDate(endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateInterval(startDate : DateTime, endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndGroup(startDate : DateTime, endDate : DateTime, group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndPlayer(startDate : DateTime, endDate : DateTime, player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadAllGames(page : int, pageSize : int) : Task<IEnumerable<Game>>
    +CreateGame(name : string, rules : IRules, startDate : DateTime) : Game
    +LoadRule(name : string) : Task<IRules?>
    +LoadAllRules(page : int, pageSize : int) : Task<IEnumerable<IRules>>
    +SaveGroup(group : Group) : Task<Group>
    +LoadGroupsByName(name : string) : Task<Group?>
    +LoadAllGroups(page : int, pageSize : int) : Task<IEnumerable<Group>>
    +LoadGroupsByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Group>>
    +CreateGroup(name : string) : Group
    +CreateHand(id : ulong, handNumber : int, rules : IRules, date : DateTime, takerScore : int, twentyOne : bool? , excuse : bool? , petit : PetitResult , chelem : Chelem, biddings : params KeyValuePair<Player, (Bidding, Poignee)>[]) : Hand
    +LoadHandByGame(game : Game, page : int, pageSize : int) : Task<IEnumerable<KeyValuePair<int, Hand>>>


}

class DataManager {

    +DataManager(iLoader : ILoader, iSaver : ISaver)
    +SavePlayer(player : Player) : Task<Player>
    +LoadAllPlayer(page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadAllPlayerByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByFirstName(firsName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByLastName(lastName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByNickname(nickname : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByFirstNameAndLastName(lastName : string, firstName : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByFirstNameAndNickname(firstName : string, nickname : string, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByLastNameAndNickname(lastName : string, nickname : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +CreatePlayer(firstName : string, lastName : string, nickname : string, avatar : string) : Player
    +SaveGame(game : Game) : Task<Game>
    +LoadGameByName(name : string) : Task<Game?>
    +LoadGameByStartDate(startDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByEndDate(endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateInterval(startDate : DateTime, endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndGroup(startDate : DateTime, endDate : DateTime, group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndPlayer(startDate : DateTime, endDate : DateTime, player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadAllGames(page : int, pageSize : int) : Task<IEnumerable<Game>>
    +CreateGame(name : string, rules : IRules, startDate : DateTime) : Game
    +LoadRule(name : string) : Task<IRules?>
    +LoadAllRules(page : int, pageSize : int) : Task<IEnumerable<IRules>>
    +SaveGroup(group : Group) : Task<Group>
    +LoadGroupsByName(name : string) : Task<Group?>
    +LoadAllGroups(page : int, pageSize : int) : Task<IEnumerable<Group>>
    +LoadGroupsByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Group>>
    +CreateGroup(name : string) : Group
    +CreateHand(id : ulong, handNumber : int, rules : IRules, date : DateTime, takerScore : int, twentyOne : bool? , excuse : bool? , petit : PetitResult , chelem : Chelem, biddings : params KeyValuePair<Player, (Bidding, Poignee)>[]) : Hand
    +LoadHandByGame(game : Game, page : int, pageSize : int) : Task<IEnumerable<KeyValuePair<int, Hand>>>
}

interface ILoader {

    +LoadGameByName(name : string) : Task<Game?>
    +LoadGameByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByStartDate(startDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByEndDate(endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateInterval(startDate : DateTime, endDate : DateTime, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndGroup(startDate : DateTime, endDate : DateTime, group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByDateIntervalAndPlayer(startDate : DateTime, endDate : DateTime, player : Player, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadGameByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadAllGames(page : int, pageSize : int) : Task<IEnumerable<Game>>
    +LoadPlayerByFirstNameAndLastName(lastName : string, firstName : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByFirstNameAndNickname(firstName : string, nickname : string, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByLastNameAndNickname(lastName : string, nickname : string , page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadAllPlayer(page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadAllPlayerByGroup(group : Group, page : int, pageSize : int) : Task<IEnumerable<Player>>
    +LoadPlayerByFirstName(firsName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByLastName(lastName : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadPlayerByNickname(nickname : string, page : int, pageSize : int)  : Task<IEnumerable<Player>>
    +LoadGroupsByName(name : string) : Task<Group?>
    +LoadAllGroups(page : int, pageSize : int) : Task<IEnumerable<Group>>
    +LoadGroupsByPlayer(player : Player, page : int, pageSize : int) : Task<IEnumerable<Group>>
    +LoadRule(name : string) : Task<IRules?>
    +LoadAllRules(page : int, pageSize : int) : Task<IEnumerable<IRules>>
    +LoadHandByGame(game : Game, page : int, pageSize : int) : Task<IEnumerable<KeyValuePair<int, Hand>>>

}

interface ISaver {
    +SavePlayer(player : Player) : Task<Player>
    +SaveGame(game : Game) : Task<Game>
    +SaveGroup(group : Group) : Task<Group>
}

}

Manager --> "-_dataManager {readonly}" DataManager
DataManager --> "~Saver" ISaver
DataManager ---> "~Loader" ILoader


@enduml
``` 

##### Manager

S'occupe de gérer toutes les interactions de l'utilisateur sur l'application, comme l'action d'ajouter un joueur, de voir sa liste de parties, de créer une partie etc. Cette classe utilisera la classe [`DataManager`](#datamanager) pour être reliée à la base de données.

##### DataManager

S'occupe de gérer les interactions de l'utilisateur et de faire l'intermédiaire entre la base de données et l'application, cette classe est donc utilisée par la classe [`Manager`](#manager).

Elle est reliée à deux interfaces, [`ISaver`](#isaver) et [`ILoader`](#iloader), ces deux interfaces lui permettent d'utiliser des Saver et Loader génériques, ce qui permet donc d'avoir un loader et un saver différents s'ils implémentent ces interfaces, donc de relier notre classe [`DataManager`](#datamanager) à des bases de données différentes.

##### ILoader

Interface qui permet de définir un loader et qui sera donc compatible avec notre classe [`DataManager`](#datamanager).

##### ISaver

Interface qui permet de définir un saver et qui sera donc compatible avec notre classe [`DataManager`](#datamanager).

## Entity Framework

Toutes les classes de [`TarotDb`](#tarotdb) et [`Taort2B2Model`](#tarot2b2model) sont `internal` et ne sont donc pas accessibles depuis l'extérieur de la DLL.
Ce choix a été fait car le fonctionnement interne d'Entity Framework pour le stockage des données n'est pas censé être connu de l'utilisateur.
Cependant seules les classes [`DbLoader`](#dbloader) et [`DbSaver`](#dbsaver) sont `public` afin de permettre l'accès à la base de données depuis l'extérieur.

### TarotDb

```plantuml
@startuml Class Diagram
~class TarotDbContext {
}

~class GameEntity {
}

~class HandEntity {
}

~class PlayerEntity {
}

~class UserEntity {
}

~class GroupEntity {
}

~class BiddingPoigneeEntity {
}

~enum BiddingDb {
}

~enum PoigneeDb {
}

~enum ChelemDb {
}

~enum PetitResultDb {
}

GameEntity " *" -- " *  " PlayerEntity
GameEntity -left- " *     " HandEntity

HandEntity -- " * " BiddingPoigneeEntity
HandEntity --> PetitResultDb
HandEntity --> ChelemDb

PlayerEntity -- "*" BiddingPoigneeEntity
PlayerEntity "*" -right- "*" GroupEntity
PlayerEntity  <|-- UserEntity

BiddingPoigneeEntity --> BiddingDb
BiddingPoigneeEntity --> PoigneeDb




TarotDbContext --> " * " GameEntity
TarotDbContext --> " * " HandEntity
TarotDbContext --> " * " PlayerEntity
TarotDbContext --> " *   " UserEntity
TarotDbContext --> " * " GroupEntity
@enduml
```
ℹ️ À noter : Toutes les classes 'Entity' sont des classes Entity et ne contiennent aucune logique métier. Elles sont utilisées par Entity Framework pour la persistance des données.

#### Entités {#entites}	

```plantuml	
@startuml

~class PlayerEntity {
    +/Id: ulong
    +/FirstName: string
    +/LastName: string
    +/Nickname: string
    +/Avatar: string
}

~class UserEntity {
    +/Email: string
    +/Password: string
}

~class GroupEntity {
    +/Id: ulong
    +/Name: string
}

~class GameEntity {
    +/Id: ulong
    +/Rules: String
    +/Name: String
    +/DateStart: DateTime
    +/DateEnd: DateTime?
    +/Players: HashSet<PlayerEntity>
    +/Hands: HashSet<HandEntity>
}

~class HandEntity {
    +/Id: ulong
    +/Number: int
    +/Date: DateTime
    +/Score: int
    +/TwentyOne: bool?
    +/Excuse: bool?
}

~class BiddingPoigneeEntity {
    +/HandId: ulong
    +/PlayerId: ulong
}

~enum ChelemDb {
    Unknown = 0
    Announced = 1
    Success = 2
    Fail = 4
    NotAnnouncedSuccess = Success
    AnnouncedSuccess = Announced | Success
    AnnouncedFail = Announced | Fail
}

~enum PetitResultDb {
    Unknown = 0
    Owned = 1
    NotOwned = 2
    Lost = 4
    AuBout = 8
    AuBoutOwned = Owned | AuBout
    LostAuBout = Lost | AuBout
}

~enum BiddingDb {
    Unknown = 0
    Prise = 1
    Petite = Prise | 2
    Garde = Prise | 4
    GardeSansLeChien = Prise | 6
    GardeContreLeChien  = Prise | 8
    Opponent = 16
    King = 32
}

~enum PoigneeDb {
    None = 0
    Simple = 1
    Double = 2
    Triple = 3
}

PlayerEntity " * +/Players" -right- "+/Groups  * " GroupEntity : "                                "
UserEntity -up-|>  PlayerEntity

GameEntity "+/Games  *  "-- " +/Players * " PlayerEntity
GameEntity "+/Game" -- " +/Hands   *" HandEntity

HandEntity "+/Hand   " -- " +/Biddings  *" BiddingPoigneeEntity
HandEntity --> "  +/Petit" PetitResultDb
HandEntity --> "+/Chelem  " ChelemDb

BiddingPoigneeEntity " +/Biddings * " --- " +/Player" PlayerEntity
BiddingPoigneeEntity --> "+/Bidding " BiddingDb
BiddingPoigneeEntity --> "+/Poignee" PoigneeDb
@enduml
```

##### PlayerEntity
Représente un [`Player`](#player) dans la base de données. Il est identifié par son `Id` unique.
Afin de bien faire la relation en base de données, il est nécessaire de rajouter une liste de [`GroupEntity`](#groupentity) et de [`GameEntity`](#gameentity) afin que les tables de jointure soient bien créées.

##### UserEntity
Représente un [`User`](#user) dans la base de données. Il est identifié par son `Id` unique. (Cet `Id` est hérité de [`PlayerEntity`](#playerentity))

##### GroupEntity
Représente un [`Group`](#group) dans la base de données. Il est identifié par son `Id` unique.

##### GameEntity
Représente un [`Game`](#game) dans la base de données. Il est identifié par son `Id` unique.
Afin de bien faire la relation en base de données, il est nécessaire de rajouter une liste de [`PlayerEntity`](#playerentity) afin que les tables de jointure soient bien créées.

##### HandEntity
Représente une [`Hand`](#hand) dans la base de données. Il est identifié par son `Id` unique.
Les dictionnaires ne peuvent pas être stockés en base de données, il est donc nécessaire de rajouter une liste de [`BiddingPoigneeEntity`](#biddingpoigneeentity)

##### BiddingPoigneeEntity
Contient les informations de [`Bidding`](#bidding) et de [`Poignee`](#poignee) pour chaque [`Player`](#player) de la partie.
Elle fera également office de table de jointure entre [`HandEntity`](#handentity) et [`PlayerEntity`](#playerentity).

#### TarotDbContext

```plantuml
@startuml
~class TarotDbContext {

}

~class PlayerEntity {
}

~class UserEntity {
}

~class GroupEntity {
}

~class GameEntity {
}

~class HandEntity {
}

~class BiddingPoigneeEntity {
}

TarotDbContext --> " +/Games  *" GameEntity
TarotDbContext --> "+/Hands *         " HandEntity
TarotDbContext --> "+/Players * " PlayerEntity
TarotDbContext --> "+/Users *" UserEntity
TarotDbContext --> "+/Groups *" GroupEntity

TarotDbContext ..> BiddingPoigneeEntity
@enduml
```
Représente le contexte de la base de données afin de pouvoir interagir avec celle-ci.
Toutes les classes [`Entity`](#entites) excepté [`BiddingPoigneeEntity`](#biddingpoigneeentity) sont configurées en "conventions" afin de ne pas avoir à les configurer manuellement.
[`BiddingPoigneeEntity`](#biddingpoigneeentity) étant une table de jointure, elle sera configurée avec la "fluent API".
De plus avec les nouvelles fonctionnalités d'Entity Framework 6, les tables de jointures simples sont automatiquement créées si les relations "many to many" sont configurées avec la "fluent API".
Toutes ces configurations sont faites dans la méthode `OnModelCreating` de la classe [`TarotDbContext`](#tarotdbcontext).

ℹ️ À noter : Toutes les propriétés vers une [`Entity`](#entites) sont des `DbSet` afin de pouvoir stocker les données dans la base de données.

### Tarot2B2Model

```plantuml
@startuml Class Diagram
package "Tarot2B2Model" {
    
    ~abstract class EnumsExtensions {
    }

    ~abstract class EnumsMapper {
    }

    ~abstract class Mapper {
    }

    ~abstract class GameExtensions {
    }

    ~abstract class HandExtensions {
    }

    ~abstract class PlayerExtensions {
    }

    ~abstract class UserExtensions {
    }

    ~abstract class GroupExtensions {
    }

    ~class DbLoader {
    }

    ~class DbSaver {
    }

    EnumsExtensions ..> EnumsMapper
    Mapper <.. GameExtensions
    Mapper <.. HandExtensions
    Mapper <.. PlayerExtensions
    Mapper <.. UserExtensions
    Mapper <.. GroupExtensions
    HandExtensions ..> EnumsExtensions
}

    package "Model" {
    interface ILoader
    interface ISaver
}

    package "TarotDb" {
}

    DbLoader ..|> ILoader
    DbSaver ..|> ISaver


    Tarot2B2Model ..> Model
    Tarot2B2Model .right.> TarotDb

    
    DbSaver -[hidden]-> ISaver
    DbSaver -[hidden]-> ISaver
    DbSaver -[hidden]-> ISaver
    DbSaver -[hidden]-> ISaver
    DbSaver .right[hidden]-> DbLoader : ""
    Tarot2B2Model .right[hidden]-> Model
    Tarot2B2Model .right[hidden]-> Model
@enduml
```

ℹ️ À noter : Toutes les classes [`Extensions`](#methodes-dextension) et [`Mapper`](#mapper-enumsmapper) sont des classes statiques et sont utilisées pour convertir les données entre les classes [`Entity`](#entites) et les classes [`Model`](#modèle).
Les classes [`Extensions`](#methodes-d'extension) ont donc une dépendance directe vers les classes [`Entity`](#entites) et les classes [`Model`](#modèle). Elles utilisent un `Mapper` qui permet de ne pas dupliquer les objets lors de la conversion entre [`Model`](#modèle) et [`Entity`](#entites) en gardant les références des objets déjà convertis et les réutilisent lorsque cela est nécessaire.

### Mapper, EnumsMapper

```plantuml
@startuml
~class EnumsMapper <TModel, TEntity> {
        - _mapper: HashSet<Tuple<TModel, TEntity>> {readonly}
        + EnumsMapper(tuples: (TModel, TEntity)[])
        + GetModel(entity: TEntity): TModel
        + GetEntity(model: TModel): TEntity
    }

    ~abstract class EnumsMapper. {
        {static} + BiddingMapper: EnumsMapper<Bidding, BiddingDb>
        {static} + ChelemMapper: EnumsMapper<Chelem, ChelemDb>
        {static} + PetitResultMapper: EnumsMapper<PetitResult, PetitResultDb>
        {static} + PoigneeMapper: EnumsMapper<Poignee, PoigneeDb>
    }

    ~class Mapper <TModel, TEntity> {
        - _mapper: HashSet<Tuple<TModel, TEntity>> {readonly}
        + Reset()
        + Map(model: TModel, entity: TEntity)
        + GetModel(entity: TEntity): TModel?
        + GetEntity(model: TModel): TEntity?
    }

    ~abstract class Mapper. {
        {static} + GameMapper: Mapper<Game, GameEntity>
        {static} + HandMapper: Mapper<Hand, HandEntity>
        {static} + PlayerMapper: Mapper<Player, PlayerEntity>
        {static} + UserMapper: Mapper<User, UserEntity>
        {static} + GroupMapper: Mapper<Group, GroupEntity>
    }

    "Mapper."  -up-> " * " Mapper
    "EnumsMapper."  -up-> " * " EnumsMapper
@enduml
```

##### Mapper <TModel, TEntity>
Représente un mapper générique entre deux types.
Il permet de garder une référence vers les objets mappés afin de ne pas avoir à les mapper plusieurs fois.
Cela permet d'éviter de créer des doublons dans la base de données.

##### Mapper
Classe statique qui implémente des mappers typés de [`Mapper <TModel, TEntity>`](#mapper-tmodel-tentity).
Il possède actuellement un mapper pour chaque [`Entity`](#entites) du [`Model`](#modèle).

##### EnumsMapper <TModel, TEntity>
Représente un mapper générique entre deux types d'énumérations.
Il permet de traduire correctement les enums entre les [`Entity`](#entites) et le [`Model`](#modèle).
Cela permet d'éviter que la base de données ne contienne des valeurs incorrectes ou renvoie des valeurs incorrectes si les valeurs des enums du [`Model`](#modèle) sont modifiées.

ℹ️ À noter : Le `HashSet` possède un `ValueTuple` et non un `Tuple` afin d'obtenir les valeurs par défaut des enums si aucune valeur n'est trouvée. 

##### EnumsMapper
Classe statique qui implémente des mappers typés de [`EnumsMapper <TModel, TEntity>`](#enumsmapper-tmodel-tentity).
Il possède actuellement un mapper pour chaque enum du [`Model`](#modèle).

### Méthodes d'extension {#methodes-dextension}

```plantuml
@startuml Class Diagram
package "TarotDb" {}
package "Model" {}
package "Tarot2B2Model" {
    ~abstract class Mapper {
}

~abstract class EnumsMapper {
}

~abstract class EnumsExtensions {
        {static} - ToEntity<TModel, TEntity>(model: TModel): TEntity
        {static} - ToModel<TModel, TEntity>(entity: TEntity): TModel
        {static} + ToEntity<BiddingDb, Bidding>(model: BiddingDb): Bidding
        {static} + ToEntity<ChelemDb, Chelem>(model: ChelemDb): Chelem
        {static} + ToEntity<PetitResultDb, PetitResult>(model: PetitResultDb): PetitResult
        {static} + ToEntity<PoigneeDb, Poignee>(model: PoigneeDb): Poignee
        {static} + ToModel<Bidding, BiddingDb>(entity: Bidding): BiddingDb
        {static} + ToModel<Chelem, ChelemDb>(entity: Chelem): ChelemDb
        {static} + ToModel<PetitResult, PetitResultDb>(entity: PetitResult): PetitResultDb
        {static} + ToModel<Poignee, PoigneeDb>(entity: Poignee): PoigneeDb
    }

    ~class GameExtensions {
        {static} + ToEntity(game: Game): GameEntity
        {static} + ToModel(gameEntity: GameEntity): Game
    }

    ~class HandExtensions {
        {static} + ToEntity(hand: Hand): HandEntity
        {static} + ToModel(handEntity: HandEntity): Hand
    }

    ~class PlayerExtensions {
        {static} + ToEntity(player: Player): PlayerEntity
        {static} + ToModel(playerEntity: PlayerEntity): Player
    }

    ~class UserExtensions {
        {static} + ToEntity(user: User): UserEntity
        {static} + ToModel(userEntity: UserEntity): User
    }

    ~class GroupExtensions {
        {static} + ToEntity(group: Group): GroupEntity
        {static} + ToModel(groupEntity: GroupEntity): Group
    }

    EnumsExtensions ..> EnumsMapper
    Mapper <.. GameExtensions
    Mapper <.. HandExtensions
    Mapper <.left. PlayerExtensions
    Mapper <.. UserExtensions
    Mapper <.up. GroupExtensions

    HandExtensions ..> EnumsExtensions
    HandExtensions ..> PlayerExtensions

    GameExtensions ..> HandExtensions
    GameExtensions ..> PlayerExtensions
}

Tarot2B2Model ..> TarotDb
Tarot2B2Model ..> Model
@enduml
```

##### PlayerExtensions
Méthodes d'extension pour convertir un [`Player`](#player) en [`PlayerEntity`](#playerentity) et vice-versa.

##### UserExtensions
Méthodes d'extension pour convertir un [`User`](#user) en [`UserEntity`](#userentity) et vice-versa.

##### GroupExtensions
Méthodes d'extension pour convertir un [`Group`](#group) en [`GroupEntity`](#groupentity) et vice-versa.

##### GameExtensions
Méthodes d'extension pour convertir un [`Game`](#game) en [`GameEntity`](#gameentity) et vice-versa.
Il utilise les méthodes d'extension de [`PlayerExtensions`](#playerextensions) et [`HandExtensions`](#handextensions) pour convertir les objets liés.

##### HandExtensions
Méthodes d'extension pour convertir un [`Hand`](#hand) en [`HandEntity`](#handentity) et vice-versa.
Il utilise les méthodes d'extension de [`PlayerExtensions`](#playerextensions) pour convertir les objets liés.

[`BiddingPoigneeEntity`](#biddingpoigneeentity) n'a pas besoin de méthode d'extension car il représente une table de jointure et non une entité du [`Model`](#modèle). 

##### EnumsExtensions
Méthodes d'extension pour convertir les enums du [`Model`](#modèle) en enums de la base de données et vice-versa.
Elle possède 2 méthodes génériques privées `ToEntity<TModel, TEntity>(model: TModel): TEntity` et `ToModel<TModel, TEntity>(entity: TEntity): TModel` afin d'utiliser l'intropection pour trouver le mapper correspondant.
Les versions publiques sont des versions typées pour chaque enum du [`Model`](#modèle).

ℹ️ À noter : Les méthodes d'extension possèdent une dépendance vers le [`Model`](#modèle) et le [`TarotDb`](#tarotdb) pour pouvoir transformer les [`Entity`](#entites) vers les objets [`Model`](#modèle) et vice-versa.
Elles possèdent également une dépendance vers les [`Mapper`](#mapper) et [`EnumsMapper`](#enumsmapper) pour pouvoir récupérer les objets mappés.
De plus tous les paramètres des méthodes d'extension possèdent le keyword `this` pour pouvoir être appelés directement sur l'objet.

### DbLoader, DbSaver

:warning: :construction: :construction:
En cours d'écriture

## Patrons de conception 

### Façade

#### 💬 Intention

Façade est un patron de conception structurel qui fournit un accès simplifié à un ensemble de classes. La Façade fournit une interface de plus haut niveau, qui rend le sous-système plus facile à utiliser.


#### 🏗️ Diagramme de classe

``` plantuml
@startuml
SousSysteme1 <-up- Facade
SousSysteme2 <-up- Facade
SousSysteme3 <-up- Facade
@enduml
```
La Façade fournit une interface simplifiée pour un sous-système complexe. La Façade reçoit les requêtes du client, puis elle sait où les rediriger et comment les utiliser. Le client utilise la Façade pour communiquer avec le sous-système.

Les classes du sous-système ne sont pas conscientes de l'existence de la façade. Elles opèrent et interagissent indépendamment de la façade, directement à l'intérieur de leur propre système.

Pour éviter de polluer une façade avec des fonctionnalités qui pourraient la rendre complexe, il est préférable de créer des Façades supplémentaires. Elles peuvent être utilisées à la fois par les autres façades mais également par les clients. 

#### 💡 Applicabilité

 Utilisez la façade si vous avez besoin d’une interface limitée mais directe à un sous-système complexe. Elle propose une interface simple, qui rend le sous-système plus facile à utiliser.

#### 👍 Avantages et inconvénients

:heavy_check_mark: Avantages
- Permet de simplifier l'interface d'un sous-système complexe.
- Permet de rendre le sous-système plus facile à utiliser.
- Permet de rendre le sous-système plus facile à étendre.  

:x:Inconvénients
  - Peut introduire une complexité supplémentaire si le patron de conception est utilisé de manière abusive.


#### 🕵 Utilisation dans le projet

```plantuml
@startuml
DataManager <-up- Manager
ILoader <-up- DataManager
ISaver <-up- DataManager

interface ILoader 
interface ISaver 
@enduml
```

Dans notre projet, nous avons utilisé la Façade pour simplifier l'interface de DataManager. DataManager est un sous-système complexe qui contient deux interfaces ILoader et ISaver (ILoader et ISaver sont des Statégies). Le client utilise la façade Manager pour communiquer avec DataManager et donc avec ILoader et ISaver. 

### Fabrique simple

#### 💬 Intention
La Fabrique Simple est un patron de conception qui définit une interface pour créer des objets dans une classe mère, mais délègue le choix des types d'objets à créer aux sous-classes.

#### 🏗️ Diagramme de classe

```plantuml
@startuml
Produit <-left- Createur
CreateurConcret -up-|> Createur
ProduitConcret .up.|> Produit

interface Produit
abstract class Createur{
    + CreerProduit(): Produit
    + UneOperation()
}

class CreateurConcret{
    + CreerProduit(): Produit
}

@enduml
```
##### Produit
Définit l'interface des objets que la Fabrique Simple peut créer.

##### ProduitConcret
Implémente l'interface Produit.

##### Createur
Déclare la fabrique, qui renvoie un objet de type Produit. La Fabrique Simple peut également fournir une implémentation par défaut de la fabrique.

##### CreateurConcret
Surcharge la méthode creerProduit() pour créer des objets de type ProduitConcret.

#### 💡 Applicabilité
Utilisez la fabrique simple lorsque : 
-   Une classe ne peut anticiper les types d'objets qu'elle doit créer. 
-   Une classe veut que ses sous-classes définissent les types d'objets qu'elle crée.
-   Les classes déléguent la responsabilité de créer des objets à d'autres classes, appelées des créateurs.


#### 👍 Avantages et inconvénients

:heavy_check_mark: Avantages
- Permet de désolidariser le Créateur de la classe des produits concrets.
- Permet de centraliser la création des objets dans un seul endroit.


:x:Inconvénients
  - Peut compléxifier le code à cause de l'introduction de nombreuses sous-classes.


#### 🕵 Utilisation dans le projet
```plantuml
@startuml
IRules <-left- RulesFactory
FrenchTarotRules .up.|> IRules

interface IRules
abstract class RulesFactory{
    {static}+ Create(name: string): IRules
}
@enduml
```


On a dégradé le patron au vu de notre utilisation, car on souhaite simplement retourner le produit concret créé. 
On a une classe abstraite RulesFactory qui contient une méthode Create qui prend en paramètre le nom de la règle à créer.

### Stratégie

#### 💬 Intention
La Stratégie est un patron de conception comportemental qui définit une famille d'algorithmes, encapsule chacun d'eux et les rend interchangeables. Stratégie permet à l'algorithme de varier indépendamment des clients qui l'utilisent.

#### 🏗️ Diagramme de classe

```plantuml
@startuml
Contexte --right--> Strategie : - strategie
StrategieConcreteA .up.|> Strategie
StrategieConcreteB .up.|> Strategie
note left of Contexte : strategie.algorythme();

class StrategieConcreteA{
    + Algorithme()
}
class StrategieConcreteB{
    + Algorithme()
}
interface Strategie{
    + Algorithme()
}
class Contexte{
    + FaireQuelqueChose()
}

@enduml
```
##### Stratégie
Déclare une interface commune à tous les algorithmes supportés. Contexte utilise cette interface pour appeler l'algorithme défini par une Stratégie Concrete.

##### StrategieConcrete
Implémente l'algorithme, en utilisant la Stratégie.

##### Contexte
Contient une référence vers une des Strategies Concretes et communique avec elle via l'interface de la Stratégie.

#### 💡 Applicabilité
Utilisez la Stratégie lorsque :
- Vous voulez avoir différentes variantes d’un algorithme à l’intérieur d’un objet à disposition, et pouvoir passer d’un algorithme à l’autre lors de l’exécution.
- Vous avez beaucoup de classes dont la seule différence est leur façon d’exécuter un comportement.
- Vous voulez isoler la logique métier d’une classe, de l’implémentation des algorithmes dont les détails ne sont pas forcément importants pour le contexte.
- Vous voulez utiliser ce patron si votre classe possède un gros bloc conditionnel qui choisit entre différentes variantes du même algorithme.

#### 👍 Avantages et inconvénients

:heavy_check_mark: Avantages
- Permet d'ajouter de nouvelles stratégies sans changer le code du contexte.


:x:Inconvénients
  - Les clients doivent pouvoir comparer les différentes stratégies et choisir la bonne.


#### 🕵 Utilisation dans le projet
```plantuml
@startuml
DataManager -down-> ILoader : ~ /Loader
DataManager -down-> ISaver : ~ /Laver
ILoader <|.down. Stub
ILoader <|.down. DbLoader
ISaver <|.down. DbSaver

interface ILoader {
}

class Stub {
}

class DbLoader {
}

class DataManager {
}

interface ISaver {
}

class DbSaver {
}
@enduml
```

Dans notre projet, nous avons utilisé le patron Stratégie pour charger et sauvegarder les données. Cela nous permet de changer facilement de source de données sans avoir à modifier le code du DataManager.

