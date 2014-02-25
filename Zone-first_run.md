
Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos zones (Installations, Bâtiments, Pièces).

#### création des zones de bases

Si vous souhaitez importer vos zones automatiquement,il faut diposer du ou des fichiers shape correspondant ou les faire vous-même.
Si vous souhaitez les faire, vous pouvez utiliser [QGIS](http://www.qgis.org/fr/site/)

* Dessiner vos zones avec [QGIS](http://www.qgis.org/fr/site/) en prennant soin de créer un attribut 'number' qui représentera votre clef d'identification avec votre fichier de correspondance

>> le SRID de votre couche doit être en 4326 et votre fichier doit s'appeller `zones.shp`
>> Nous vous conseillons d'ajouter un fond de carte de type "sattelite" pour vous aider.

* Sauvegarder vos fichiers dans le répertoire `alamano/zones`.

Vous pouvez vous aider de l'exemple ci-dessous
EXEMPLE [içi](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo/alamano/zones)

#### création du fichiers de correspondances

Il faut ensuite créer un fichier de correspondance entre vos contours de zones et leur informations.

La colonne `Shape Number` permet de mentionner la shape qui correspond à la parcelle concernée.

Name = Nom de la zone
Nature = Code du type d'objet dans la nomenclature (Parcelle, Installation...)
Code = Code d'identification de la forme dans le fichier `zones.shp`
Code Place = Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon bâtiment est dans la parcelle LP00)
Description = Zone libre

* Récupérer l'exemple et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

>> votre fichier doit s'appeller `zones.csv` et doit garder ses colonnes de bases
>> vous devez commencer votre liste par les zones de bas niveau et terminer par les zones de haut niveau

Vous pouvez vous aider de l'exemple ci-dessous
EXEMPLE [içi](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/zones.csv)