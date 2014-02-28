Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos zones (installations, bâtiments, pièces).

### 1. Création des zones de bases

Si vous souhaitez importer vos zones automatiquement,il faut disposer du ou des fichiers _shape_ correspondant ou les faire vous-même.
Si vous souhaitez les faire, vous pouvez utiliser [QGIS](http://www.qgis.org/fr/site/).

* Dessinez vos zones avec [QGIS](http://www.qgis.org/fr/site/) en prenant soin de créer un attribut 'number' qui représentera votre clef d'identification avec votre fichier de correspondance.

> Le SRID de votre couche doit être en 4326 et votre fichier doit s’appeler `zones.shp`.
> Nous vous conseillons d'ajouter un fond de carte de type "satellite" pour vous aider.

* Sauvegarder vos fichiers dans le répertoire `alamano/zones`.

Vous pouvez vous aider de l'[exemple](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo/alamano/zones) de la démonstration.

### 2. Création du fichier de correspondances

Il faut ensuite créer un fichier de correspondance entre vos contours de zones et leur informations.

La colonne `Shape Number` permet de mentionner la shape qui correspond à la parcelle concernée.

Nom         | Définition
---         | ---
Nom         | Nom de la zone
Nature      | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Parcelle, Installation...)
Code        | Code d'identification de la forme dans le fichier `zones.shp`
Code Place  | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon bâtiment est dans la parcelle LP00)
Description | Zone libre

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/zones.csv) et modifiez-le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

> Votre fichier doit s’appeler `zones.csv` et doit garder ses colonnes de bases.
> Vous devez commencer votre liste par les zones de bas niveau et terminer par les zones de haut niveau.

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[Stock|Stock first_run]].