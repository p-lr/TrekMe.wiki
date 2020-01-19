Ce tutoriel vous montre comment récupérer une clé de service IGN (appelée aussi clé d'API IGN). Ceci va vous permettre, dans TrekMe, de visionner les cartes IGN et télécharger une région de votre choix pour votre future rando.

**Attention**
* L'IGN requiert une inscription pour fournir une clé d'API. C'est du classique : nom, email, user + mot de passe. L'inscription est gratuite, et à renouveler une fois par an car la clé n'est valide que 12 mois. Cependant, l'IGN impose que pour toute personne stockant ses cartes pour un usage hors connexion TrekMe doit souscrire avec l’IGN une "license d'exploitation grand public numérique". Cette license coûte environ 8€ par an à TrekMe et vous serez invité à l'acheter quand vous voudrez créer votre première carte IGN. Si au bout d'un an vous ne renouvelez pas votre license, vous ne pourrez plus utiliser votre clé d'API pour télécharger des cartes.
* Votre clé d'API obtenue gratuitement vous donne accès à un volume annuel conséquent et largement suffisant pour un usage normal en mode consultation en ligne. Mais il est important de savoir que vous devez faire attention à ne pas dépasser le seuil de gratuité.

**Il est fortement recommandé de faire cette inscription sur votre écran d'ordinateur, avec le tutoriel sur votre téléphone ou dans un autre onglet.**


***
L'IGN procède en ce moment à une migration de leur infrastructure. Ils indiquent dans ce [communiqué](https://geoservices.ign.fr/blog/2019/01/11/Bascule-FAQ.html) qu'en ce qui concerne l'espace professionnel, des soucis techniques sont à l'origine d'une interruption de l'accès et de la modification de contrats Géoservices jusqu'au 4 Février 2020.
Les contrats en cours sont prolongés jusqu'au 28 Février. 
**Vous ne pouvez donc pas suivre ce tutoriel pour le moment ; il faut attendre le 4 Février 2020.** 
Veuillez m'excuser pour ce désagrément, indépendant de ma volonté.
***

## Rendez-vous [sur le portail professionnel de l'IGN](http://professionnels.ign.fr)

![0](https://user-images.githubusercontent.com/15638794/43994412-aca97768-9d9c-11e8-84ca-1f01032065b5.png)
  Cliquer sur "S'inscrire"

## Type de profil : choisir Particulier

![1](https://user-images.githubusercontent.com/15638794/43994478-c525a61c-9d9d-11e8-8005-df9984b3bbef.png)

## Informations personnelles

Il faut dans cette étape renseigner notamment une adresse email valide. Vous aurez besoin plus tard de votre adresse mail + mot de passe pour vous connecter à votre espace et récupérer votre clé d'API.
Validez la création de votre espace.

## Commande d'une clé

Une fois dans votre espace, cliquez sur "Récupérer mes clés d'accès aux services en ligne" dans le menu à gauche.

![3](https://user-images.githubusercontent.com/15638794/43994539-01809b3e-9d9f-11e8-9ec7-c7cb15ae8a72.png)

Vous arrivez sur une nouvelle page, où il faut maintenant cliquer sur "Commander une clé de géoservice" dans l'un des encadrés à droite.

![4](https://user-images.githubusercontent.com/15638794/43994563-4a9d361a-9d9f-11e8-981f-836bc82bc3aa.png)

Vous arrivez sur la page où on configure ses identifiants. Attention, ce ne sont pas les même identifiants que l'espace IGN que vous venez de créer. Il s'agit des identifiants associés à la clé IGN que vous recevrez. Oui, la clé est associée à un user + mot de passe.

![5](https://user-images.githubusercontent.com/15638794/43994582-b158f4c0-9d9f-11e8-8667-d63229621c87.png)

1. Choisir un nom pour ce "contrat". C'est au choix. Par ex : rando
2. Choix du géoservice : N°1 (gratuit)
   Quantité d'usage : moins de 2 000 000
3. Mode d'accès. Type de sécurisation : identifiant + mot de passe. Le premier champ est l'identifiant, le second est le mot de passe. Il est fortement recommandé, pour l'identifiant, de n'utiliser que des lettres minuscules (pas de chiffres, lettres majuscules, caractères spéciaux). Pour le mot de passe, éviter uniquement les caractères spéciaux.
4. Choix des ressources.

   Ne rien modifier (laisser "Ressources essentielles").

Notez bien quelque part le user et le mot de passe que vous venez de choisir. Sans eux, la clé d'API sera inutilisable. Faites très attention à ne pas vous fier à ce que vous voyez dans les deux champs que vous avez renseigné : une lettre "g" tronquée peut apparaître comme un "q". Donc si vous avez utilisé un générateur de code, fiez-vous plutôt à lui.

Enfin, cliquer sur "Ajouter au panier".

## Validation de la commande

Vous arrivez sur ce qui ressemble à une étape de paiement. Mais rassurez-vous, votre numéro de CB ne sera pas demandé, et donc rien ne sera débité.

![8](https://user-images.githubusercontent.com/15638794/43994595-ed9f1090-9d9f-11e8-9604-399761dadd0a.png)

Validez et cliquez sur "Poursuivre la commande".
Enfin, accepter les conditions générales de vente et valider la commande.

## Récupération de la clé

Vous recevrez un mail sous 24h vous confirmant la "livraison" de votre clé d'API. Il vous faudra alors vous connecter à votre espace (email + mot de passe).
Une fois connecté, cliquez sur "Récupérer mes clés d'accès aux services en ligne" dans le menu à gauche. 

Voici ce que j'ai dans mon espace (j'ai effacé ma clé):
![10](https://user-images.githubusercontent.com/15638794/43994748-6655b956-9da2-11e8-80a6-ea7679410a3e.png)

## Entrez vos identifiants dans TrekMe

Il ne vous reste plus qu'à revenir dans TrekMe, dans le menu de création de cartes (source IGN), et rentrer vos identifiants + clé IGN.
Pour cela, il est très fortement recommandé de procéder par copier-coller de la clé d'Api, donc vous devez vous connecter à votre espace IGN depuis votre téléphone. Ceci permet d'éviter des erreurs très difficiles à repérer (et d'avoir l'impression que malgré toutes vos tentatives, vos identifiants ne fonctionnent pas). 

Vous êtes parti pour un an ! Renouveler l'opération sera gratuit, mais pour utiliser votre nouvelle clé vous devrez à nouveau payer 8€ à l'IGN (dans TrekMe).
