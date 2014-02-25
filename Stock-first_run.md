
Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos stocks.

### Ajout manuel

#### création des stocks de matières

Afin de pouvoir utiliser vos produits, il faut les enregistrer dans Ekylibre via un tableur.

**obligatoire**

**name** = Nom de votre produit
**variant_nomen** = Code du type d'objet dans la _nomenclature_ (Blé, Paille, Vin...)
**default place** = Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
**born_at** = Date de naissance
variety = Code de la variété dans la _nomenclature_.
derivative_of = Code du dérivé de la variété dans la _nomenclature_.
**owner name** = Propriétaire
indicateurs = Couple clef/valeur séparé par ; les indicateurs disponibles sont visibles dans la _nomenclature_
unit_price = Prix pour une unité de population

>> votre fichier doit s'appeller `matters.csv` et doit garder ses colonnes de bases

* Récupérer l'exemple et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

Vous pouvez vous aider de l'exemple ci-dessous
EXEMPLE [içi](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/matters.csv)

#### création des équipements

Afin de pouvoir utiliser vos outils, il faut les enregistrer dans Ekylibre via un tableur.

**obligatoire**

**name** = Nom de votre outil
**variant_nomen** = Code du type d'objet dans la _nomenclature_ (Tracteur, Charrue, ...)
work_number = Numéro de travail
**born_at** = Date de naissance
owner name = Propriétaire
indicateurs = Couple clef/valeur séparé par ; les indicateurs disponibles sont visibles dans la _nomenclature_
unit_price = Prix pour une unité de 'price_indicator'
price_indicator = indicateur d'unité de prix les indicateurs disponibles sont visibles dans la _nomenclature_

>> votre fichier doit s'appeller `equipments.csv` et doit garder ses colonnes de bases

* Récupérer l'exemple et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

Vous pouvez vous aider de l'exemple ci-dessous
EXEMPLE [içi](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/equipments.csv)