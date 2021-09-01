# Infrastructure

## Schema

![AWS-Infrastructure](https://app.cloudcraft.co/view/4befe7f3-3b9d-4b03-ae85-cc02e00c1dd7?key=PDuLGVWr-l5RE-c3oZBjtw&interactive=true&embed=true)

## Vue d’ensemble

L’instance Route53 est un serveur DNS convertissant nos adresses IP en nom de domaine.
Ensuite un premier Load Balancer vient équilibrer la charge des requêtes effectuées vers le front-end web. Un second depuis le front-end vers le bot api, ces deux Load Balancer permettent à nos instances de se dupliquer dans la cas où la limite de charge est atteinte grâce à nos Auto Scaling group.

Le front-end interagit avec une instance de Cloudfront liée directement avec notre bucket S3 afin de rendre notre contenu statique disponible.

Le bot se charge d’effectuer les appels vers l’api de Discord et génère les commandes selon les requêtes utilisateurs. 

Ces commandes seront envoyées au service SQS afin de les ordonner pour être enfin consommer par une lambda.

Un serveur RDS (base de données relationnelle) sera mis en place et répliquer au travers de toutes nos zones de disponibilité.

Le service Elasticache permettra aux instances de font ou de back-end de rendre accessible certaines ressources plus rapidement.

## Stack technique

Route53: 
Contiendra nos enregistrements DNS afin de rerouter l’utilisateur vers nos IP publiques (CDN, front) ou privés (DB, Cache) 

LoadBalancer - Front:
    Ce LB sera publique et écoutera les requêtes web pour cibler l’application front-end 

LoadBalancer - Back:
    Ce LB sera privé et écoutera les requêtes internes grâces aux IP privées pour cibler l’api back-end. 

Instance EC2 (front-end) + Auto Scaling group: 
    Ces instances hébergent notre application front-end et sont extensibles selon la charge de requêtes.

Instance EC2 (API-bot) + Auto Scaling group:
    Ces instances hébergent notre application back-end et sont extensibles selon la charge de requêtes.
    Ces instances seront connectées à la base de données correspondant à sa zone de disponibilité.
Elles seront aussi connectées au serveur Discord afin de prendre en compte les commandes effectuées depuis l’interface web Discord.

Serveur RDS:
    Serveur de base de données répliqué sur toutes nos zones de disponibilités.

Service SQS:
    Service de “Message Queuing” mettant en file d’attente toutes les commandes envoyées par l’API.

Service Elasticache:
    Service qui facilite l'utilisation d'un cache en mémoire. Utilisé pour certaines ressources en front (contenu static, session utilisateur etc..), en back (données inscrites en db).

## Mise en production

### CI:
Une pipeline d'intégration continue se charge d’effectuer une passe de tests d’assurance qualités:
Linter
Dépendances
Build
Code smell
Vulnérabilités
Tests unitaires
    Cette pipeline sera déclenchée sur chaque Pull Request et sur chaque modification de nos branches ‘dev’, ‘preprod’, ‘prod’

### CD:
