#  Horloge numérique

##  Description

Ce projet est une **horloge dynamique** développée en **HTML, CSS et JavaScript**.
Elle permet à l’utilisateur de :

* Consulter l’heure actuelle selon différents fuseaux horaires 
* Choisir une ville à partir d’une liste déroulante
* Afficher la date du jour 
* Basculer entre le format **12h (anglais)** et **24h (français)**

L’horloge se met à jour automatiquement chaque seconde grâce à **setInterval()**

##  Fonctionnalités

* ✅ Affichage de l’heure en temps réel
* ✅ Gestion de plusieurs fuseaux horaires 
* ✅ Affichage dynamique de la date
* ✅ Choix du format :
   * 24h (français 🇫🇷)
   * 12h (anglais 🇺🇸)

##  Technologies utilisées

* HTML5
* CSS3
* JavaScript (ES6+)

##  Structure du projet

📁 horloge-numerique
│── index.html
│── stylehorloge.css
│── function mettreAJourHorloge().js
│── README.md


##  Installation et utilisation

1. Télécharger ou cloner le projet :

git clone https://github.com/ton-username/horloge-mondiale.git

2. Ouvrir le fichier **index.html** dans un navigateur

 Aucun serveur ou installation supplémentaire n’est nécessaire


##  Fonctionnement

* L’utilisateur sélectionne une ville dans la liste
* Le fuseau horaire correspondant est utilisé via `toLocaleTimeString()`
* La date est affichée avec `toLocaleDateString()`
* La fonction est exécutée chaque seconde grâce à l'instruction JavaScript:

setInterval(mettreAJourHorloge, 1000);


##  Exemple de fuseaux utilisés

* Africa/Douala 🇨🇲
* Europe/Paris 🇫🇷
* America/New_York 🇺🇸
* Asia/Tokyo 🇯🇵


##  Auteur

Projet réalisé par **BIKOUNDI XAVIERA**


##  Licence

Ce projet est libre d’utilisation à des fins pédagogiques.


