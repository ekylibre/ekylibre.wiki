Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos stocks.

## A. Ajout manuel

### 1. Création des stocks de matières

Afin de pouvoir utiliser vos produits, il faut les enregistrer dans **Ekylibre** via un tableur.

Les colonnes à renseigner **obligatoirement** sont en gras.


Nom                 | Définition
---                 | ---
**Nom**             | Nom de votre produit
**Variant**         | Code du type d'objet dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants) (Blé, Paille, Vin...)
Code emplacement    | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
**Né le**           | Date de naissance/production
Variété             | Code de la variété dans la nomenclature.
Dérivé de           | Code de la variété de **dérivation** dans la nomenclature. Exemple : Pour le *lait de vache*, la variété de dérivation est **vache**.
Propriétaire        | Nom du propriétaire
**Indicateurs**     | Couple clef/valeur séparés par des point-virgules ";" (les indicateurs disponibles sont visibles dans la nomenclature) il faut au moins la présence de l'indicateur _population_
Notes               | Description
Prix unitaire       | Prix pour une unité de population

> votre fichier doit s’appeler `matters.csv` et doit garder ses colonnes de bases.

> Vous pouvez sauter des lignes pour plus de clarté, les lignes qui possèdent leur première cellule vide ne sont pas prise en compte dans le processus d'import.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/matters.csv) et modifiez-le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

### 2. Création des équipements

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

>> Votre fichier doit s’appeler `equipments.csv` et doit garder ses colonnes de bases.

>> Vous pouvez sauter des lignes pour plus de clarté, les lignes qui possède leur première colonne vide ne sont pas prise en compte dans le processus d'import.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/equipments.csv) et modifiez-le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[Lancement|Lancement first_run]]