Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos parcelles.

## A. avec Telepac

Si vous avez déjà télédéclaré vos productions, il vous suffit de vous connecter à [telepac](https://www3.telepac.agriculture.gouv.fr) et récupérer vos îlots et/ou parcelles dans la partie "Exports Données" puis "Export îlots et parcelles (shape)".

* Créer un dossier `telepac` à la racine de votre dossier. 

* Récupérez vos fichiers au format zippé depuis le site de [telepac](https://www3.telepac.agriculture.gouv.fr).

* Dézipper vos fichiers dans le répertoire `telepac`.

>> Dans ce cas, les activités, les productions et l'assolement sont créées automatiquement.

## B. sans Telepac

### 1. création des parcelles

Si vous souhaitez importer votre parcellaire automatiquement,il faut diposer du ou des fichiers shape correspondant ou les faire vous-même.
Si vous souhaitez les faire, vous pouvez utiliser [QGIS](http://www.qgis.org/fr/site/)

* Dessiner vos parcelles avec [QGIS](http://www.qgis.org/fr/site/) en prennant soin de créer un attribut 'number' qui représentera votre clef d'identification avec votre fichier de correspondance

>> le SRID de votre couche doit être en 4326 et votre fichier doit s'appeller `cultivable_zones.shp`
>> Nous vous conseillons d'ajouter un fond de carte de type "sattelite" pour vous aider.

* Sauvegarder vos fichiers dans le répertoire `alamano/zones`.

Vous pouvez vous aider de l'[EXEMPLE](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo/alamano/zones)

### 2. création du fichiers de correspondances

Il faut ensuite créer un fichier de correspondance entre vos contours de parcelles et leur informations.

La colonne `Shape Number` permet de mentionner la shape qui correspond à la parcelle concernée.

Nom | Définition
--- | ---
Name | Nom de la parcelle
Nature | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Parcelle, Zone cultivable...)
Code | Numéro de travail
Shape Number | Code d'identification de la forme dans le fichier `cultivable_zones.shp`
Ilot code | Code de l'ilôt
Code Place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP01 = Ma Zone cultivable est dans la parcelle LP01)
Description | Zone libre

* Récupérer le fichier [EXEMPLE](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/cultivable_zones.csv) et adapter le à votre cas.

* Sauvegarder votre fichiers dans le répertoire `alamano`.

>> votre fichier doit s'appeller `cultivable_zones.csv` et doit garder ses colonnes de bases

>> Dans ce cas, les activités et les productions ne sont pas créées automatiquement.
[[créer ses activités, son assolement et ses productions|Activite first_run]].

***
Retour au [[sommaire|First run n1]] ou allez à [[Etape Zone|Zone first_run]]
