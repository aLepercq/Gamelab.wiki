![icon_GL_64px](https://user-images.githubusercontent.com/55810459/159874903-b4c961bf-683c-44a3-bd96-09177100864f.png)

# Sommaire
1. [Installation](#Installation)
2. [Générale](#Générale)
3. [Posts](#Posts)
4. [Trending](#Trending)
5. [Games](#Games)
6. [Profil](#Profil)

# Installation

* Récuperer le code depuis github.
* Ajouter le fichier .env au répertoire config
* Lancer le server :
  * Ouvrir un terminal sur VScode / IntelliJ
  * se mettre à la racine du projet
  * npm start
* Lancer le client :
  * Ouvrir un terminal sur VScode / IntelliJ
  * /cd client
  * npm start
* Aller sur http://localhost:3000

# Générale

## 2.1 Créer son compte
Remplir le formulaire d'inscription en respectant les spécifications: 
* pseudo et adresse mail unique
* adresse mail valide
* mot de passe de 6 caractère minimum et identiques
* accepter les CGU (accessible en cliquant dessus)

![image](https://user-images.githubusercontent.com/55810459/160026632-641f32ca-2958-4b6d-88b8-af896fa2bc45.png)

En cas d'erreur un message vous l'indique.
Ensuite vous devez vous connecter

## 2.2 Se connecter
Remplir le formulaire avec vos identifiants de connexion.

![image](https://user-images.githubusercontent.com/55810459/160027769-3d65448a-afc1-48eb-b375-978411845558.png)

Pour l'heure il n'y a pas de message d'erreur renvoyé en cas de mauvaise saisi.
Une fois connecté, vous n'aurez plus besoin de vous reconnecter lors de visites ultérieures pendant 21 jours.
Vous pouvez vous déconnecter à tout moment.

## 2.3 Se déconnecter
Il suffit de cliquer sur l'icone suivant, accessible depuis n'importe où sur le site: 
![image](https://user-images.githubusercontent.com/55810459/160027963-51669d57-8023-47b7-8ac1-f0b4fa8a594c.png)


## 2.4 Naviguer sur le site
La barre de navigation est accessible depuis toutes les pages du sites.

![image](https://user-images.githubusercontent.com/55810459/160028206-fc0cbc59-627b-4242-86ae-c500b4adedb8.png)

Cliquer sur le logo Gamelab, le titre ou l'icone Home vous amène sur la page Home du site.
Cliquer sur l'icone fusée vous amène sur la page Trending.
Cliquer sur l'icone manette vous amène sur la page Games.
Cliquer sur l'icone personnage ou votre pseudo ou votre photo de profil vous amène sur la page Profil.

# Posts

## 3.1 Ajouter un post
En haut de la page Home vous pouvez créer un nouveau post, la prévisualisation est instantanée.
Un post peut contenir:
* du texte avec ne limite de 1 000 caractère (C'est pas twitter ici).
* une image (l'upload ne fonctionne pas encore, oui ça twitter le fait): lien web
* une vidéo:
   * YouTube : lien youtube de type <embed>, exemple: https://www.youtube.com/embed/gypaGzIEiTE?list=RDgypaGzIEiTE
   * Dailymotion, Vimeo : pas supporté en v2022.03.24
* un gif: au format .gif, lien web uniquement

![image](https://user-images.githubusercontent.com/55810459/160031732-df43fa71-ca5f-40ed-9e36-9cd25cd27d28.png)

Cliquer sur "Annuler" pour annuler le post ou sur "Envoyer" pour l'envoyer.

## 3.2 Editer, Supprimer un post
Deux icones apparaissant sous vos post pour éditer ou supprimer.
![image](https://user-images.githubusercontent.com/55810459/160032173-8978a732-95fc-447e-9549-698603e708ae.png)

Il n'est pas encore possible d'éditer un lien vers une vidéo, une image ou un gif.

## 3.3 Ajouter un commentaire
Cliquer sur cet icone: 
![image](https://user-images.githubusercontent.com/55810459/160032426-042cd559-90f4-4463-b650-012fa9dad0ab.png)

Le chiffre à coter indique le nombre de commentaire que le post a reçu.

## 3.4 Editer, supprimer un commentaire
Cliquer sur cet icone ![image](https://user-images.githubusercontent.com/55810459/160032763-dc3216c8-4626-40e0-9f81-43bdcaa5435f.png)
Editer le commentaire ou le supprimer en cliquant sur : 
![image](https://user-images.githubusercontent.com/55810459/160032846-b887e01f-10d1-4596-8380-b7f96726ace8.png)


## 3.5 Aimer, Partager un post
Pour aimer un post, cliquer sur 
![image](https://user-images.githubusercontent.com/55810459/160033015-c49c06a3-a457-48e0-bdd4-2b83677bc055.png)
Il est actuellement nécessaire d'actualiser la page pour que le like soit pris en compte.
Le partage n'est pas encore possible

## 3.6 Aimer, Partager un commentaire
Fonctionnalités absente en v2022.03.24

## 3.7 Suivre, Ne plus suivre un utilisateur
Cliquer sur 
![image](https://user-images.githubusercontent.com/55810459/160033139-b7c2aadd-309b-40a8-9ee1-d98ade6dfa65.png)
pour suivre l'utilisateur.

Si l'utilisateur est déjà suivi, l'icone apparait comme ça
![image](https://user-images.githubusercontent.com/55810459/160033223-99152ea0-fa88-4a81-9589-11cd6c3701d0.png)

Pour l'heure suivre un utilisateur ne fonctionne pas.

# Trending

Fonctionnalités en cours de dev, ça arrive bientôt!

# Games

## 5.1 Ajouter un jeu
Remplir le formulaire et cliquer sur "Envoyer".

![image](https://user-images.githubusercontent.com/55810459/160030684-095401bf-c54f-435b-a8f6-16d6c270fb01.png)

Un message d'erreur vous indique si un champ est mal rempli.

Attention ne fonctionne pas en v2022.03.24

## 5.2 Modifier, Supprimer un jeu
Cliquer sur les icones suivant: 
![image](https://user-images.githubusercontent.com/55810459/160030615-ad6b0d0a-f154-473e-98df-9aac1ea3db89.png)

Attention seule la description peut être modifié en v2022.03.24

## 5.3 Acheter un jeu
Attention: ne fonctionne pas encore en v2022.03.24

## 5.4 Jouer à un jeu
Il suffit de cliquer sur l'illustration du jeu

![image](https://user-images.githubusercontent.com/55810459/160030938-ed3921cc-c43a-476d-a062-f8b598df455f.png)

## 5.5 Ajouter un avis
Attention: ne fonctionne pas encore en v2022.03.24

## 5.6 Modifier, Supprimer un avis
Attention: ne fonctionne pas encore en v2022.03.24

## 5.7 Partager sur les réseaux sociaux
Attention: ne fonctionne pas encore en v2022.03.24

# Profil

Se rendre sur la page "Profil" du site, accessible via ces deux icones, depuis n'importe où sur le site: 
![image](https://user-images.githubusercontent.com/55810459/160030171-f4fb3b5c-6a89-4049-9195-ddbb54385a1a.png) 
![image](https://user-images.githubusercontent.com/55810459/160030189-a4b7975a-2060-4273-a95c-665659b20118.png)

Se connecter.


## 6.1 Modifier sa photo de profil
Cliquer sur le bouton "Changer d'image", sélectionner la photo de votre choix sur votre PC. 
La prévisualisation est instantanée. Cliquer ensuite sur "Envoyer".

Attention l'upload d'image ne fonctionne pas encore en v2022.03.24

## 6.2 Modifier sa bio
Cliquer sur le champ de texte ou le bouton "Modifier bio" puis modifier la bio.
Cliquer ensuite sur "Valider modifications".

## 6.3 Voir ses abonnements et abonnés
Il suffit cliquer sur les boutons correspondants pour voir apparaitre la liste de vos abonnements ou abonnés.
Vous pouvez gérer vos abonnements depuis les pop-up.

Attention la gestion des abonnements ne fonctionne pas encore en v2022.03.24

## 6.4 Changer de thème
Vous avez accès à un choix limité de thèmes.
Il suffit de cliquer sur le nom du thème pour l'activer instantanément.

Passer la souris sur les couleurs vous indique leur utilisation.

![image](https://user-images.githubusercontent.com/55810459/160029048-e24651b2-60ef-45e8-b0cd-ae3aaa2d1b6d.png)

Attention: Il est nécessaire d'actualiser le site pour changer de nouveau de thème après avoir navigué sur les autres pages.

## 6.5 Gérer la sécurité de son compte

Fonctionnalités absente en v2022.03.24