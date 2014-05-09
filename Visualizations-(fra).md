# Description générale
Visualization est un DSL interne d'Ekylibre qui permet d'afficher une carte avec les contrôles de visualisation suivants:
* Choix du fond de carte et des différentes couches superposables
* Choix des couches de données légendées (simple, choropleth, catégories, bubble) avec affichage des tooltips
* Choix des contrôles affichés (plein écran, échelle, recherche, zoom) 

# Développeur
Explications adressées aux développeurs souhaitant contribuer au projet ekylibre.

## Dépendances
### Leaflet
Leaflet est une librairie moderne et open-source pour les cartes interactives et compatibles avec les applications mobiles.

Elle ne pèse que 33 KB de JavaScript, et possède presque toutes les composantes dont vous aurez besoin pour faire une carte en ligne.

[Clickez ici pour télécharger Leaflet](http://leafletjs.com/index.html)

Un des intérêts de Leaflet est aussi que des développeurs qui ne font pas partie de son équipe de développement peuvent ajouter des plugins permettant de nouvelles fonctionnalités.

Les plugins sont des fichiers JavaScripts qui se trouvent dans le dossier:
 
vendor/assets/leaflet

De plus lorsqu'un plugin est ajouté, cela doit être mentionné dans le fichier app/assets/javascripts/application.js de cette manière: 

//= require leaflet/"nom du plugin"

Les plugins qui sont utilisés sont:
* draw
* wicket
* tilelegend
* activelayers
* staticlayerswitcher
* selectlayers
* fullscreen
* providers

## API

## Mise en place de l'espace de travail : 

### Aptana
Si vous ne l'avez pas déjà fait, installez [Aptana](http://www.aptana.com/products/studio3/download)

# Utilisateur
## Rappel des besoins 
La configuration de la carte se fait via un fichier haml.

## Utilisation / Mode d'emploi
A l'intérieur de votre fichier haml créer une balise visualization.
Exemple: 
* :ruby 
= visualization :my_cultivable_zone_of_hell do |v|

Dans cette balise vous pouvez définir les différents éléments que vous voulez afficher. Il y a cinq types d'éléments que vous pouvez afficher:
* Les backgrounds, qui sont les fonds de carte. Si vous en mettez plusieurs, un seul sera affiché. Le choix sera effectué 


### Fonds
Pour choisir les fonds que vous voulez, tapez une commande 
*   - v.background :default_base, "OpenStreetMap.HOT"

# Définitions
## DSL
Un DSL (Domain Specific Language, langage spécifique de domaine), est un langage de programmation conçu spécifiquement pour exprimer des solutions à un problème dans un domaines spécifique.
## Plugin
Un plugin, ou module d'extension en français, est un paquet qui complète un logiciel hôte pour lui apporter de nouvelles fonctionnalités.
