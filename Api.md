# API de TarotScorer

# Liste des API
- [gRPC](#grpc)
- [REST](#rest)
- [Gateway](#gateway)

# Choix des API

Il y a plusieurs raisons pour lesquelles nous avons choisi d'utiliser les trois API gRPC, REST et Gateway dans TarotScoreur.

## gRPC
gRPC est un cadre de développement de services de communication de données en temps réel qui utilise le protocole HTTP/2 pour transmettre des données. Il offre une communication rapide et efficace entre les différents composants de l'application. gRPC est particulièrement adapté aux applications requérant des performances élevées et une communication en temps réel.

## REST
L'API REST (Representational State Transfer) est une architecture populaire pour les API en raison de sa flexibilité et de sa compatibilité avec de nombreuses technologies et langages de programmation. Elle utilise les verbes HTTP standard (GET, POST, PUT, DELETE) pour effectuer des opérations sur les ressources. Cela la rend facile à utiliser pour les développeurs et les utilisateurs, ce qui en fait un choix idéal pour les applications nécessitant une interaction simple avec l'utilisateur final.


## Gateway
L'API Gateway joue un rôle clé dans l'architecture de TarotScoreur en agissant comme un point central pour gérer les requêtes entrantes et les rediriger vers les API appropriées. Techniquement, l'API Gateway fonctionne en interceptant les requêtes entrantes provenant d'utilisateurs ou d'autres applications et en les analysant pour déterminer l'API la mieux adaptée pour les traiter. Il peut effectuer des tâches telles que la vérification de l'authentification et de l'autorisation de l'utilisateur, la modification de la requête pour la rendre compatible avec l'API cible et la gestion des erreurs.

En utilisant l'API Gateway, nous bénéficions d'une gestion centralisée des requêtes, ce qui simplifie la gestion des politiques de sécurité et de l'accès aux données. L'API Gateway peut également être configuré pour masquer les API sous-jacentes, ce qui renforce la sécurité en limitant l'accès direct aux API. De plus, l'API Gateway peut également être utilisée pour gérer les trafics en effectuant des tâches telles que la répartition de la charge entre les API sous-jacentes, ce qui permet d'optimiser les performances de l'application.

En résumé, l'API Gateway apporte une gestion centralisée et sécurisée des requêtes, une meilleure utilisation des ressources en optimisant les performances et une flexibilité accrue pour les développeurs en leur permettant de gérer les requêtes et les API de manière centralisée. Cela rend TarotScoreur plus robuste, plus sécurisée et plus facile à maintenir à mesure que les besoins en termes de fonctionnalités et de performance évoluent.

## Conclusion

En conclusion, nous avons choisi ces trois API pour bénéficier de leurs avantages respectifs en matière de performance, de compatibilité et de gestion de l'accès aux données. gRPC offre une communication rapide et en temps réel, tandis que l'API REST offre une compatibilité et une flexibilité importantes pour les développeurs et les utilisateurs. L'API Gateway permet une gestion centralisée des requêtes et une meilleure sécurité en masquant les API sous-jacentes. En combinant ces trois API, nous obtenons une solution complète et efficace pour gérer les données et les interactions dans TarotScoreur.

# Architecture globale de l'application

## Schéma

<img src="./ressource/api/architecture_diagram.svg">

## Description

L'architecture de ce projet comporte trois API : gRPC, REST et Gateway. La Gateway est utilisée pour que le client puisse accéder à l'API REST, alors que pour l'API gRPC, le client peut accéder directement à l'API. Les deux API (gRPC et REST) sont connectées à une base de données SQLite.

Lorsqu'un utilisateur ou une application souhaite accéder aux données de l'application de tarot, ils commencent par faire une demande à la Gateway. La Gateway redirige alors la demande vers l'API REST, qui elle-même accède à la base de données SQLite pour trouver les informations demandées.

Si l'utilisateur ou l'application souhaite utiliser l'API gRPC, ils peuvent accéder directement à l'API gRPC sans passer par la Gateway. L'API gRPC accède également à la base de données SQLite pour trouver les informations demandées.

Cette architecture permet une communication rapide et efficace entre les différentes parties de l'application, ainsi qu'un accès fiable aux données de l'application de tarot.