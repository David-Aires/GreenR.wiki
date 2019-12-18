 
# Projet d’intégration
 
## Nom du projet
**GreenR**
 
## Membres du groupe
* Aires David 
* Allard Renaud
* Azzouz Souhaib
* Lebrun Quentin
* Tongres Cyril
* Vanden Herrewegen Guillaume


### Rôles dans le groupe
* Scrum master : Tongres Cyril (change à chaque sprint)
* Product owner : David Aires
 
## Description du projet
Le but de ce projet est d'informer presque instantanément sur la qualité de l’air dans différents lieux dits grâce à notre GreenR. Les personnes vivantes à proximité de ces lieux pourront alors s’informer sur la qualité de l’air. De plus, ces données pourront aussi être utiles pour les communes, écoles, centre sportif et bien plus. 
Par exemple, devant les écoles, aux heures d'entrées et de sorties des classes, l'affluence des voitures détériore grandement la qualité de l'air. Cet air contient divers gaz néfastes pour la santé, cela informerait donc les différents dirigeants sur les dangers afin de pouvoir prendre des décisions nécessaires à l’amélioration de l’air.
Notre objectif est donc de créer un boîtier pouvant mesurer la présence de divers gaz néfastes ainsi que la température et l’humidité de l'air influençant les mesures  (la capture d'autres données intéressantes pour l'utilisateur pourra être ajoutée).
De plus, nous déploierons un site web et une application mobile qui permettra de visualiser le taux de gaz et d’avoir des graphiques précis sur l'évolution de la pollution.
 
### Aspects business 
Ainsi, notre projet se veut innovateur dans le domaine des infrastructures routières. En effet, certaines routes à forte fréquentation pourront être équipées de notre boitier qui automatiquement limitera la vitesse autorisée en fonction du taux de CO2 ou autres gaz néfastes.
De plus, un site web et une application permettront d’avoir un visuel de la pollution dans une zone donnée. Ainsi tout utilisateur pourra s’informer sur l’état de sa commune ou route. 
 
 
 
### Définition des aspects techniques 
* Website (apache 2)
* DB (MySQL)
* App Mobile (java developer kit)
* VPS (OVH) : deployer apache2 & mysql & DNS
* DNS (nom de domaine)
* Arduino (voir composant ci-dessous)
* Liste des composants électroniques : 
* MQ-135 gas sensor
* DHT11
* afficheur LCD I2C 16x2
* led verte, led jaune, led rouge / led rgb 
* Socket Adapter Plate For 8Pin NRF24L01
* NRF24L01+ 2.4GHz Antenna Wireless Transceiver Module
* Arduino nano/uno

 
### User Stories (et technical tasks) 
Le client doit pouvoir être informé du/de la : 
* Présence de gaz néfastes
* Taux d'humidité
* Température
 
Les utilisateurs de l'application mobile ont accès aux données principalement visuellement grâce à des graphiques mais des notifications pourront être ajoutées.
Base de données qui permettra de stocker les mesures prises par le boîtier et les lieux où le boîtier est installé.
Site web permettant de choisir le boitier à analyser et ainsi afficher des moyennes et graphiques sur l’état de l’air de la zone.
 
Liens vers nos espaces de travail  
Git : https://github.com/David-Aires/GreenR  
Wiki : https://github.com/David-Aires/GreenR/wiki  
Timesheet : https://clockify.me/timesheet  
Trello : https://trello.com/greenr1  
Documents : https://moodle.ephec.be/mod/wiki/view.php?pageid=55 