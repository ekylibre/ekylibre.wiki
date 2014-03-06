Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos parcelles.

## 1. Création des formes des parcelles

### A. Avec récupération via TéléPAC

Si vous avez déjà télédéclaré vos productions, il vous suffit de vous connecter à [télépac](https://www3.telepac.agriculture.gouv.fr) et récupérer vos îlots et/ou parcelles dans la partie "Exports Données" puis "Export îlots et parcelles (shape)".

* Créer un dossier `telepac` à la racine de votre dossier. 
* Récupérez vos fichiers parcelles et/ou ilôts au format zippé depuis le site de [telepac](https://www3.telepac.agriculture.gouv.fr).
* Dézipper vos fichiers dans le répertoire `telepac`.
* renommer vos fichiers en parcelle.* et/ou ilot.*

> Dans ce cas, les activités, les productions et l'assolement sont créées automatiquement.

### B. Sans récupération via TéléPAC

Si vous souhaitez importer votre parcellaire automatiquement,il faut disposer du ou des fichiers _shape_ correspondants ou les faire vous-même.
Si vous souhaitez les faire, vous pouvez utiliser [QGIS](http://www.qgis.org/fr/site/).

* Dessinez vos parcelles avec [QGIS](http://www.qgis.org/fr/site/) en prenant soin de créer un attribut 'number' qui représentera votre clef d'identification avec votre fichier de correspondance.

> Le SRID de votre couche doit être en 4326 ([WGS84](http://fr.wikipedia.org/wiki/WGS_84)) et votre fichier doit s'appeler `cultivable_zones.shp`.

> Nous vous conseillons d'ajouter un fond de carte de type "satellite" pour vous aider.

* Sauvegardez vos fichiers dans le répertoire `alamano/zones`.

Vous pouvez vous aider de l'[exemple](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo/alamano/zones) de la démonstration.

## 2. Création du fichiers d'informations complémentaires sur vos parcelles

Il faut ensuite créer un fichier de correspondance entre vos formes de parcelles et leur informations.

La colonne `Shape Number` permet de mentionner la _shape_ qui correspond à la parcelle concernée.

Nom          | Définition
---          | ---
**Name**         | Nom de la parcelle
**Nature**      | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (laisser land_parcel par défault)
**Code**         | Numéro de travail (de la forme LP01 ou LP1-1 si TelePAC)
**Shape Number** | Code d'identification de la forme dans le fichier `cultivable_zones.shp`
**Ilot code**    | Code de l’îlot (numéro de 1 à 100 en général)
Code Place   | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP01 = Ma Zone cultivable est dans la parcelle LP01,LP1-1)
soil_nature  | Code du type de sol dans la [nomenclature](http://open-nomenclature.org/nomenclatures/soil_natures)
soil_depth (cm)  | Valeur de la profondeur du sol en cm
available_water_capacity_per_area (l/m2) | Valeur de la réserve utile du sol en litre par m2

* Récupérez le fichier [exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/land_parcels.csv) et adaptez-le à votre cas.
* Sauvegardez vos fichiers dans le répertoire `alamano`.

> Votre fichier doit s’appeler `land_parcels.csv` et doit garder ses colonnes de bases.

## 3. Création du fichiers d'informations complémentaires sur vos zones cultivables

>> Facultatif si vous utilisez TelePAC

Il faut ensuite créer un fichier de correspondance entre vos zones cultivables et leur informations.

La colonne `Shape Number` permet de mentionner la _shape_ qui correspond à la parcelle concernée.

Nom          | Définition
---          | ---
Name         | Nom de la parcelle
Nature       | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Parcelle, Zone cultivable...)
Code         | Numéro de travail
Shape Number | Code d'identification de la forme dans le fichier `cultivable_zones.shp`
Ilot code    | Code de l’îlot
Code Place   | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP01 = Ma Zone cultivable est dans la parcelle LP01)
Description  | Zone libre

* Récupérez le fichier [exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/cultivable_zones.csv) et adaptez-le à votre cas.
* Sauvegardez vos fichiers dans le répertoire `alamano`.

> Votre fichier doit s’appeler `cultivable_zones.csv` et doit garder ses colonnes de bases.

> Dans ce cas, les activités et les productions ne sont pas créées automatiquement, mais vous pouvez les
[[créer vous-même|Activite first_run]] avec l'assolement et les productions.

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[Zone|Zone first_run]].
