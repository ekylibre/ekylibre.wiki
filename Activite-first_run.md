Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos activités et vos productions.

## 1. création de la liste des activités

Afin de pouvoir utiliser les interventions correctement, il faut paramétrer dans Ekylibre, via un tableur, vos activités, campagnes, assolements.

>> le renseignement des colonnes **obligatoires** est en gras

Nom | Définition
--- | ---
**nom** | Nom de votre produit
**variant_nomen** | Code du type d'objet dans la _nomenclature_ (Blé, Paille, Vin...)
code place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
**date naissance** | Date de naissance
variété | Code de la variété dans la _nomenclature_.
derivé | Code du dérivé de la variété dans la _nomenclature_.
nom du propriétaire | Propriétaire
**indicateurs** | Couple clef/valeur séparé par ; (les indicateurs disponibles sont visibles dans la _nomenclature_ ) il faut au moins la présence de l'indicateur population
notes | description
prix unitaire | Prix pour une unité de population

>> votre fichier doit s'appeller `matters.csv` et doit garder ses colonnes de bases

* Récupérer l'[EXEMPLE](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/activities.csv) et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.


***
Retour au [[sommaire|First run n1]].