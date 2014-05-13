Après avoir transcrit vos données de base, nous allons centraliser les informations concernant vos activités et vos productions.

## 1. Création de la liste des activités

>> Etape facultative si vous avez utilisé les fichiers `parcelle` de TéléPAC et si vous avez renseigné l'option `create_activities_from_telepac: true`

Afin de pouvoir utiliser les interventions correctement, il faut paramétrer dans **Ekylibre**, via un tableur, vos activités, campagnes, assolements.

>> Productions végétales : une activité comporte une ou plusieurs productions par campagne avec un ou plusieurs supports (parcelles) : Activité = Blé > Production 1 = Blé tendre (Campagne 2014) > Support 1 = Zone Champ Bousseau ZC01

>> Productions animales : une activité comporte une ou plusieurs productions avec un ou plusieurs supports (zones de bâtiment) : Activité = Vache Laitière > Production 1 = Vache Laitière (Campagne 2014) > Support 1 = Stabulation S05_D05

> Le renseignement des colonnes **obligatoires** est en gras.

Nom                      | Définition
---                      | ---
**Code activité**        | Code du type d'activité dans la [nomenclature](http://open-nomenclature.org/nomenclatures/production_natures)
Nom activité             | Nom personnalisé de votre activité (prend celui de la nomenclature autrement)
**code variant support** | Code du type de produit dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants)
Type activité            | Type d'activité (taper auxiliary pour une activité secondaire)
**Campagne**             | Campagne de production (année de récolte pour les productions végétales)
Code support             | Code du produit support de la production (code de la parcelle si production végétale, code d'une zone de bâtiment si production animale)
**Date de début**        | Date de début de la période de production au format AAAA-MM-JJ
**Date de fin**          | Date de fin de la période de production au format AAAA-MM-JJ
Irrigué          | Indiquer **1** si le support est irrigué
Nature de la culture | Indiquer **secondary** pour une culture 'secondaire' ou **nitrate_trap** pour une culture 'piège à nitrate'. La valeur par défaut est **main** pour une culture 'principale'
Usage          | Indiquer **fodder** pour une production de fourrage, **seed** pour une production de semence. La valeur par défaut est **grain** pour une production de grain
Indicateurs de rendement pour une production végétale | Couple clef/valeur séparés par des point-virgules ";" voir [nomenclature des indicateurs](http://open-nomenclature.org/nomenclatures/indicators) et [nomenclature des unités de mesure](http://open-nomenclature.org/nomenclatures/units)
Indicateurs d'une production | Couple clef/valeur séparés par des point-virgules ";" voir [nomenclature des indicateurs](http://open-nomenclature.org/nomenclatures/indicators) et [nomenclature des unités de mesure](http://open-nomenclature.org/nomenclatures/units)

> Votre fichier doit s’appeler `activities.csv` et doit garder ces colonnes dans l'ordre. Les lignes dont la première cellule est vide ne seront pas prisent en compte.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/activities.csv) et modifiez-le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]] ou passer à l'étape [[ Culture | Culture first_run ]].