
**TrekMe ne nécessite plus de récupérer une clé IGN pour fonctionner. Ce tutoriel est donc obsolete.**

## Rendez-vous [sur la page du formulaire](https://www.sphinxonline.com/SurveyServer/s/etudesmk/Geoservices/questionnaire.htm)

![step1](https://user-images.githubusercontent.com/15638794/82424195-19a82800-9a85-11ea-88f4-4d8544751568.png)

* Il faut faire le deuxième choix ("Création de clé de Géoservices"). Cliquez sur "Suivant".
* Ensuite, il faut choisir "Clé pour un site Web (WMTS et services de géocodage, itinéraire…)" 
* Puis, vous devez choisir le type d’authentification. Choisissez "Identifiant et mot de passe". Il y a un champ où vous devez rentrer cette information sous la forme:
nom_utilisateur / mot_de_passe

Le "/" entre votre nom que vous choisissez et le mot de passe est important, ne l'oubliez pas. Par exemple, vous pourriez mettre:

![step-9](https://user-images.githubusercontent.com/15638794/82425590-01390d00-9a87-11ea-939d-92f8a0e45376.png)

**Consignes importantes**

```
Ne mettez pas d'espaces, de caractères spéciaux, d'accents, de lettres majuscules, 
ni dans votre nom d'utilisateur, ni dans le mot de passe.)
```




Notez bien ces identifiants quelque part, ne les oubliez pas.

* Dans l'étape suivante, choisissez "Utilisateur final grand public"
* Puis, choisissez "Moins de 2 000 000 de transactions"
* Enfin, dans la dernière étape, rentrez votre adresse mail, n° de téléphone, et choisissez le profil de compte "Particulier".
Vous recevrez par mail votre clé d'API IGN, sous quelques jours. Il est possible que l'IGN vous demande pour quelle raison vous avez choisi une sécurisation par identifiant + mot de passe. Répondez alors simplement que c'est pour l'application Android TrekMe qui nécessite ce type de sécurisation.

## Entrez vos identifiants dans TrekMe

Il ne vous reste plus qu'à revenir dans TrekMe, dans le menu de création de cartes (source IGN), et rentrer vos identifiants + clé IGN.
Pour cela, il est très fortement recommandé de procéder par copier-coller de chaque champ (utilisateur, mot de passe, et clé d'Api). Ceci permet d'éviter des erreurs très difficiles à repérer (et d'avoir l'impression que malgré toutes vos tentatives, vos identifiants ne fonctionnent pas).

Vous êtes parti pour un an ! Renouveler l'opération sera gratuit, mais pour utiliser votre nouvelle clé vous devrez à nouveau acheter la license IGN (dans TrekMe).

## Une petite remarque

Les utilisateurs expérimentés de TrekMe constateront qu'une clé obtenue via ce formulaire ne donne pas accès à la couche "Scan Express Standard" ; la couche classique est, elle, bien disponible.
Pour avoir accès à cette couche, répondez simplement au mail de l'IGN qui vous a indiqué que votre clé est fonctionnelle en mettant:

```
Bonjour,
J'ai bien réceptionné la clé et vous en remercie. Cependant je constate que cette clé n'a pas accès à 
la couche "GEOGRAPHICALGRIDSYSTEMS.MAPS.SCAN-EXPRESS.STANDARD" (WMTS).
Je souhaite si possible avec accès à cette couche.

Cordialement,
```