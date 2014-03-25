Nous allons maintenant consolider les informations concernant vos cultures.

## 1. Création de la liste des cultures

>> Etape facultative si vous voulez saisir des interventions de plantations et/ou de semis dans le logiciel.

> Le renseignement des colonnes **obligatoires** est en gras.

Nom                      | Définition
---                      | ---
**Nom de la culture**    | Nom personnalisé de votre culture
**Code culture** | Code personnalisé de votre culture
**Code variant culture** | Code du type de culture dans la [nomenclature](http://open-nomenclature.org/nomenclatures/product_nature_variants)
**Code support**            | Code du produit support de la culture (code de la zone cultivable ,parcelle)
**Date d'implantation**        | Date de début de la période de production au format AAAA-MM-JJ
**Espèce/Variété** | Code de la variété de la culture dans la [nomenclature](http://open-nomenclature.org/nomenclatures/varieties)
**Indicateurs de la culture** | Couple clef/valeur séparés par des point-virgules ";" voir [nomenclature des indicateurs](http://open-nomenclature.org/nomenclatures/indicators) et [nomenclature des unités de mesure](http://open-nomenclature.org/nomenclatures/units)

> Votre fichier doit s’appeler `cultivations.csv` et doit garder ces colonnes dans l'ordre. Les lignes dont la première cellule est vide ne seront pas prisent en compte.

* Récupérez l'[exemple](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/cultivations.csv) et modifiez-le à votre guise.

* Sauvegardez votre fichier dans le répertoire `alamano`.

***
Retour au [[sommaire|First run n1]] ou passer à l'étape [[ Validation et lancement | Lancement first_run ]].