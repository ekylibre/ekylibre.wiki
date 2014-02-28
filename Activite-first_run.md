Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos activités et vos productions.

## 1. Création de la liste des activités

Afin de pouvoir utiliser les interventions correctement, il faut paramétrer dans **Ekylibre**, via un tableur, vos activités, campagnes, assolements.

> Le renseignement des colonnes **obligatoires** est en gras.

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

> Votre fichier doit s’appeler `matters.csv` et doit garder ces colonnes dans l'ordre. Les colonnes suivantes ne seront pas prise en compte.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/activities.csv) et modifiez le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]].