
Après avoir transcris vos données de base, nous allons centraliser les informations concernant vos stocks.

### Ajout manuel

#### création des stocks de matières

Afin de pouvoir utiliser vos produits, il faut les enregistrer dans Ekylibre via un tableur.

le renseignement des colonnes *obligatoires* est en gras

Nom | Définition
--- | ---
*nom* | Nom de votre produit
*variant_nomen* | Code du type d'objet dans la _nomenclature_ (Blé, Paille, Vin...)
code place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
*date naissance* | Date de naissance
variété = Code de la variété dans la _nomenclature_.
derivé = Code du dérivé de la variété dans la _nomenclature_.
nom du propriétaire | Propriétaire
*indicateurs* | Couple clef/valeur séparé par ; (les indicateurs disponibles sont visibles dans la _nomenclature_ ) il faut au moins la présence de l'indicateur population
notes | description
prix unitaire | Prix pour une unité de population

>> votre fichier doit s'appeller `matters.csv` et doit garder ses colonnes de bases

* Récupérer l'exemple et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

Vous pouvez vous aider de l'exemple ci-dessous
EXEMPLE [içi](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/matters.csv)

#### création des équipements

Afin de pouvoir utiliser vos outils, il faut les enregistrer dans Ekylibre via un tableur.

le renseignement des colonnes *obligatoires* est en gras

Nom | Définition
--- | ---
*nom* | Nom de votre outil
*variant_nomen* | Code du type d'objet dans la _nomenclature_ (Tracteur, Charrue, ...)
code | Numéro de travail
code place | Numéro de travail de l'objet dans lequel se trouve l'objet courant (LP00 = Mon objet est dans l'objet qui porte le code LP00)
*date naissance* | Date de naissance
marque | Marque de l'équipement
modèle | Modèle de l'équipement
nom du propriétaire | Propriétaire
indicateurs | Couple clef/valeur séparé par ; (les indicateurs disponibles sont visibles dans la _nomenclature_ )
prix unitaire | Prix pour une unité d'indicateur de prix
indicateur de prix | indicateur d'unité de prix (les indicateurs disponibles sont visibles dans la _nomenclature_ )

>> votre fichier doit s'appeller `equipments.csv` et doit garder ses colonnes de bases

* Récupérer l'exemple et modifier le à votre guise.

* Sauvegarder votre fichier dans le répertoire `alamano`.

Vous pouvez vous aider de l'[EXEMPLE](https://github.com/ekylibre/ekylibre/blob/master/db/first_runs/demo/alamano/equipments.csv)