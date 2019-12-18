## Introduction

Green-R vise à informer la population sur la qualité de l’air en temps réel à différents points stratégiques (école, commune, centre sportif, parc,...). 
Nous verrons ensemble les étapes réalisées durant ce sprint et où nous en sommes tant par rapport à notre objectif final.

## Avancement

### Étapes réalisées durant le sprint. 

* #### Localiser les boîtiers sur la carte de l’app mobile.
La prise des données est maintenant dynamique, on peut donc suivre en direct les déplacements des AirBox. La description est elle aussi prise dynamiquement via l’API de notre projet. 

Une des pistes d’amélioration serait de garder en cache les infos des marqueurs dont la recherche de l’utilisateur ne les concernent pas.

L’utilisation du clustering, au niveau de la visualisation des marqueurs dans les différentes régions, sera inévitable lorsqu’on aura plus de 10 AirBox actives.


* #### Accéder aux données RSE via le site web.
Afin d’informer les utilisateurs sur nos différents impacts positifs sur la société et l’environnement nous avons réalisé une partie sur nos différentes ODD. 
Les utilisateurs pourront alors savoir sur quels ODD nous avons un impact et comment.


* #### Amélioration du côté user friendly du site web.

L’aspect général du site a été amélioré. Nous avons amélioré l'aspect cliquable des boutons dans la page assistance, ajouté une visualisation 3d dans la page commande, vérifié si tous les liens du sites et boutons sont correctes et nous avons également ajouté une checkbox CGU pour chaque formulaire.



* #### Accéder aux infos du projet et société via l’app mobile.

Nous souhaitons que les utilisateurs puissent accéder rapidement aux informations de Green-R, à savoir: 
  * Une description du projet
  * Les membres de l’équipe
  * Les conditions générales d’utilisation
  * Des liens vers le site web, le github, les profils, ...

En mettant ces données dans l’application, notre but est de rapidement pouvoir être contacté en cas de souci mais que les utilisateurs puissent également savoir à qui s’adresser.


* #### Pouvoir utiliser l’application sur les 2 systèmes d’exploitation mobile.

L’application permettant de rapidement être au courant des infos des boitiers, il fallait toucher un maximum de personnes. Étant donné qu’un bon pourcentage de la population est sur iOS et qu’il n’y a pas de bouton retour sur ce système d'exploitation. Il fallait incorporer une méthode différente afin de pouvoir naviguer sur l’application. 
Il est désormais possible de naviguer grâce aux menus qui se situe au-dessus de chaque page ainsi qu’à l’aide d’un bouton retour sur la page Map. 


* #### Accès en temps réel via la page humidité, CO2 et température

 A travers cette tâche, nous mettons en place un code unique qui permettra aux 3 pages de mesures de récupérer les mesures via l’api et les afficher aux bons endroits. 

 Afin de réaliser cela, nous avons mis en place une requête ajax qui interroge l’api et retourne un code en json afin d’en ressortir plus facilement les données cibles. Nous utilisons donc une boucle qui complète un tableau (array) qui est retourné à la fonction de création d’un graphique (charte).




* #### Pouvoir réaliser un retour à la page Home depuis depuis la Map par un utilisateur iOS.

Un bouton Retour est maintenant présent en haut de la carte de la page Map. Il permet ainsi à tout utilisateur, IOS et Android, de retourner à la page Home.
Pour cela la fonction “.goBack”  de React Native est utilisée. 


A l’avenir, nous voudrions que le header présent dans la page Home soit aussi fonctionnel pour la page Map, ainsi nous n’aurions plus besoin du bouton retour puisque le header permettrait de naviguer entre toutes les pages.



* #### Accéder aux données des AirBox détaillés via un clique sur lien des marqueurs.(in progress)
Cette tâche n’est pas encore finie car nous avons des problèmes au niveau de la synchronisation entre les données et le clique sur le marqueur. 
Nous sommes donc à la recherche d’une solution, qui fonctionne, pour ce problème.


* #### L’utilisateur est notifié si il y a un taux de CO2 trop élevé.(in progress)
Cette tâche n’est pas encore finie, le but est de mettre en place un système de notification pour l’application lorsque la box, que l’utilisateur aurait choisi en tant que “favorite”, capterait un taux trop élevé de CO2. Pour le moment la page favoris et l’enregistrement du favoris a été mis en place mais depuis le début de la mise en place des notifications la page crash automatiquement à l’ouverture de celle-ci.
Nous sommes donc à la recherche du problème pour essayer de le régler. Nous avons aussi sous-estimé au début la difficulté de mettre en place les notifications.



* #### Pouvoir accéder aux conditions générales du projet.
Afin d’informer nos utilisateurs des “règles” mises en place par la société, il fallait rédiger des conditions générales d’utilisation(CGU) . Nous vendons également et il fallait donc ajouter les conditions de vente. 

Toutes ces règles permettent de définir les modalités d’accès et d’utilisation de notre site web et application.
Il n’est pas obligatoire de posséder des CGU mais, en cas de conflit avec un utilisateur, celles-ci aideront à prévenir et à éviter de problèmes juridiques.


## Conclusion du Sprint 
Nous avons réussi à finir presque toutes les users stories que nous nous étions fixés pour ce sprint 5. 
Nous avons un produit avec un visuel correct et fonctionnel, nous avons aussi notre site web complètement déployé avec toutes les fonctionnalités que nous souhaitons avoir. 
Du côté de l’app nous avons encore quelques bug mais celle-ci est opérationnel et viable, nous pouvons encore apporter des améliorations (réglage des bugs, notifications,...).
Nous pouvons conclure que ce sprint a été très bon surtout que nous avons pris contact avec différentes communes et écoles et tous ont été intéressés par le projet.