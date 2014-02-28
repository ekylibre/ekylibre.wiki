Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos stocks.

## A. Ajout manuel

### 1. création des stocks de matières

Afin de pouvoir utiliser vos produits, il faut les enregistrer dans Ekylibre via un tableur.

le renseignement des colonnes **obligatoires** est en gras

Nom | Définition
--- | ---
**nom** | Nom de votre produit
**variant_nomen** | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Blé, Paille, Vin...)
code place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
**date naissance** | Date de naissance
variété | Code de la variété dans la [nomenclature](http://open-nomenclature.org/nomenclatures/varieties).
derivé | Code du dérivé de la variété dans la [nomenclature](http://open-nomenclature.org/nomenclatures/varieties).
nom du propriétaire | Propriétaire
**indicateurs** | Couple clef/valeur séparé par ; (les indicateurs disponibles sont visibles dans la [nomenclature](http://open-nomenclature.org/nomenclatures/indicators) ) il faut au moins la présence de l'indicateur population
notes | description
prix unitaire | Prix pour une unité de population

>> votre fichier doit s'appeller `matters.csv` et doit garder ses colonnes de bases.

>> Vous pouvez sauter des lignes pour plus de clarté, les lignes qui possède leur première colonne vide ne sont pas prise en compte dans le processus d'import.

* Récupérer l'[EXEMPLE](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/matters.csv) et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

### 2. création des équipements

Afin de pouvoir utiliser vos outils, il faut les enregistrer dans Ekylibre via un tableur.

le renseignement des colonnes **obligatoires** est en gras

Nom | Définition
--- | ---
**nom** | Nom de votre outil
**variant_nomen** | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Tracteur, Charrue, ...)
code | Numéro de travail
code place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
**date naissance** | Date de naissance
marque | Marque de l'équipement
modèle | Modèle de l'équipement
nom du propriétaire | Propriétaire
indicateurs | Couple clef/valeur séparé par ; (les indicateurs disponibles sont visibles dans la [nomenclature](http://open-nomenclature.org/nomenclatures/indicators) )
prix unitaire | Prix pour une unité d'indicateur de prix
indicateur de prix | indicateur d'unité de prix (les indicateurs disponibles sont visibles dans la [nomenclature](http://open-nomenclature.org/nomenclatures/indicators) )

>> votre fichier doit s'appeller `equipments.csv` et doit garder ses colonnes de bases.

>> Vous pouvez sauter des lignes pour plus de clarté, les lignes qui possède leur première colonne vide ne sont pas prise en compte dans le processus d'import.

* Récupérer l'[EXEMPLE](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/equipments.csv) et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]] ou allez à [[Etape Lancement|Lancement first_run]]