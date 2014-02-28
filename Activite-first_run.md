Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos activités et vos productions.

## 1. Création de la liste des activités

Afin de pouvoir utiliser les interventions correctement, il faut paramétrer dans **Ekylibre**, via un tableur, vos activités, campagnes, assolements.

> Le renseignement des colonnes **obligatoires** est en gras.

Nom                 | Définition
---                 | ---
**code_activite**   | Code du type d'activité dans la [nomenclature](http://open-nomenclature.org/nomenclatures/production_natures)
nom activité       | Nom personnalisé de votre activité (prend celui de la nomenclature autrement)
**code variant support**    | Code du type de produit dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants)

type_activite       | Type d'activité (taper auxiliary pour une activité secondaire)
**campagne**     | Campagne de production (année de récolte pour les productions végétales)
code support        | Code du produit support de la production (code de la parcelle si production végétale, code d'un groupe d'animaux si production animale)
**date début**  | Date de début de la période de production au format AAAA-MM-JJ
**date fin**  | Date de fin de la période de production au format AAAA-MM-JJ
Indicateurs de rendement pour une production végétale | Couple clef/valeur séparés par des point-virgules ";" voir [nomenclature des indicateurs](http://open-nomenclature.org/nomenclatures/indicators) et [nomenclature des unités de mesure](http://open-nomenclature.org/nomenclatures/units)
Indicateurs d'une production    | Couple clef/valeur séparés par des point-virgules ";" voir [nomenclature des indicateurs](http://open-nomenclature.org/nomenclatures/indicators) et [nomenclature des unités de mesure](http://open-nomenclature.org/nomenclatures/units)

> Votre fichier doit s’appeler `activities.csv` et doit garder ces colonnes dans l'ordre. Les lignes dont les premières colonnes sont vides ne seront pas prisent en compte.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/activities.csv) et modifiez le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]].