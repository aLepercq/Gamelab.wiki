![icon_GL_64px](https://user-images.githubusercontent.com/55810459/159874586-939ca330-1647-4ab8-909a-073960b714df.png)

# Sommaire
1. [Technologies](#Technologies)
2. [Back-end](#Back-end)
3. [Front-end](#Front-end)

# Technologies

Gamelab est une appli full stack MERN. Le projet comprend le front (coté client), le back (coté serveur), la base de données et les protocoles déchange entre les 3 composantes. Le full stack MERN repose sur 4 technologies:
* MongoDB
* Express
* ReactJS
* NodeJS

Gamelab utilise 2 hébergeurs:
* Heroku*, pour l'applicatif coté server
* AWS, pour la base de données MongoDB

![image](https://user-images.githubusercontent.com/55810459/160292001-13d3a4a3-cb37-41ef-bdac-101fe2c8b115.png)

*Attention en v2022.03.24 - l'hébergement sur Heroku est lié au repo github mais le code n'est pas configuré pour permettre à Heroku de fonctionner.

## MongoDB

La base de données autorise seulement les adresses ip et profils de connexions de la whitelist.
Les profils de connexion (id + password) sont dans le fichier .env fournit.
Les adresses ip autorisées sont confidentielles, néanmoins pour la durée de l'évaluation toutes les ip seront acceptées.

![image](https://user-images.githubusercontent.com/55810459/161330198-f59a8faf-ea7c-4b0c-9df6-c1e2464c2e13.png)

Me contacter par mail si des problèmes de connexions surviennent.

# Back-end

## Schéma relationnel du back-end
![image](https://user-images.githubusercontent.com/55810459/161335731-5dd75a30-34d3-4360-8b33-bab2cd92df45.png)

Tous les fonctionnalités que l'utilisateur peut activer sont implémentées dans les controllers.
Ces controllers peuvent nécessiter l'utilisation d'autres modules:
* des models qui fournissent : 
   * la "composition" d'un objet (users, posts, games).
   * des actions automatique (login user, hash du password).
* des erreurs qui fournissent au client un message d'erreur lisible en fonction du code erreur renvoyé par la fonction.
* des middlewares comme l'authentification de l'utilisateur.

# Front-end

## Schema relationnel du front-end

![image](https://user-images.githubusercontent.com/55810459/161344863-510e1335-8951-47e8-99b9-0182e3eb20ff.png)


## Reducers

Ce sont des bases de données stockées en local qui permettent une navigation plus fluide une fois la page chargée.
Les reducers sont chargé au 1er chargement de la page puis lors d'interaction futur seront mis à jour en **parallèle** de la base de donnée MongoDB.
Nous avons donc un reducer par type d'objet à afficher : 
* allGames - pour stocker les infos des jeux
* allPost - pour stocker les infos des posts
* error - pour stocker les erreurs 
* game - pour stocker les infos contextuelles du jeu avec lequel on interagi
* post - pour stocker les infos contextuelles du post avec lequel on interagi
* user - pour stocker les infos propres à l'utilisateur connecté
* users- pour stocker les infos de tous les utilisateurs (pseudo, image, etc)

Les reducers sont mis à jour et renvoient des données en fonction de certaines actions bien défini.

## actions

On retrouve des actions propre à l'utilisateur, aux utilisateurs, aux posts et aux jeux.
Une action si activée par un composant de la page va déclencher une requête (get, post, put, etc) avec un chemin précis et propre à cette action.
L'action renverra alors via un dispatch dans le reducer concerné la réponse (données, erreurs, etc) du server.




