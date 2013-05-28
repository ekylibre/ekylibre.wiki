## Introduction

Nous avons maintenant une application avec laquelle nous pouvons interagir mais non finalisée car il manque encore pas mal de choses (les traductions, le routage, les droits et l'aide contextuelle).

## 1 - Ajout d'une traduction française

### A - Titre de notre page

Comme vous pouvez le constater, nous n'avons pas de titre à notre page, par contre nous voyons l'indication `fra.actions.animals.index` or nous souhaitons appeler notre page "Gestion des animaux"

@TODO : voir Brice `rake clean:locales`

Dans le fichier `actions.yml` qui se trouve dans `config/locales/fra`, nous allons ajouter les traductions voulues.

* Ajouter les traductions des actions relatives au modèle `animals`.

```yaml
# config/locales/fra/actions.yml
fra:
  actions:
    accounts:
      edit: "Modifier le compte\_: %{number} - %{name}"
      index: "Plan de comptes"
      load: "Charger un plan de compte"
      mark: "Lettrage du compte\_: %{number} - %{name}"
      new: "Créer un nouveau compte"
      reconciliation: "Lettrage de comptes"
      show: "Compte\_: %{number} - %{name}"
      unmark: "Délettrer un compte"
    animals:
      index: "Gestion des animaux"
      new: "Créer un animal"
      edit: "Modifier un animal"
      show: "animal %{name}"
```
Nous avons rajouté une traduction pour plusieurs actions, vous remarquerez l'utilisation d'une variable lors de l'action `show`, nous affichons un titre avec en paramètre le nom de l'animal.

Nous avons maintenant un titre pour chacune de nos vues.

![](https://github.com/ekylibre/ekylibre/raw/master/doc/guides/fra/contribute/images/animals_view_list.png).

### B - Étiquettes des champs de nos formulaires

Dans la même logique, nous allons traduire les étiquettes des champs de nos formulaires.
Il est préférable de garder un ordre alphabétique.

On peut voir à l'ecran "translation missing: fra.activerecord.attributes.animal.sex"
Nous allons donc ajouter, toujours dans la même logique, nos traductions.

* Ajouter les traductions comme ci-dessous

```ruby
# config/locales/fra/models.yml
fra:
  activerecord:
    models:
       animal: "Animaux" # ligne 228
    attributes:
      animal: "Animaux" # ligne 336
      identification_number: "Numéro d'identification" # ligne 592
      income_on: "entré le" # ligne 599
      outgone_on: "sortie le" # ligne 717
      sex: "sexe" # ligne 855
```
Nous avons maintenant des étiquettes de champs en français.

![](https://github.com/ekylibre/ekylibre/blob/master/doc/guides/fra/contribute/images/animals_view_edit.png).

### Translation_Conventions
* `config/locales/fra/models.yml` et `actions.yml`
* naming `fra.actions.animals.index` est une syntaxe YML
* variable convention `%{toto}`

## 2 - Ajouter des routes

Une route permet de lier une requête HTTP à un contrôleur, cela se situe dans le fichier `routes.rb` du répertoire `config`.

* Taper la route de base qui permet d'appeler l'index de votre projet lorsque l'on tapera `http://localhost/animals`.

```ruby
# config/routes.rb
  resources :animals do
    collection do
      get :list
    end
  end
```

## 3 - Ajouter des droits

@TODO : Brice Système de gestion de droits à caler.

```ruby
# config/rights.rb
# Consult & create animals
consult_animals:
  actions:
  - "animals::new"
  - "animals::list"
```

## 4 - Ajouter une aide contextuelle

* Créer le fichier `animals-index.txt` dans le répertoire `config/locales/fra/help`

```md
====== Animaux ======

===== Définition =====

===== Utilisation =====
Ici, vous pouvez [[>backend/animals#new|créer &plus;]], modifier ou même supprimer des animaux.

```

L'affichage d'une icône dans l'aide contextuelle se fait se cette façon &"nom de l'icone";
Le nom des icônes est définis dans le fichier `/config/icones.yml`


## 5 - Ajouter une entrée de menu

@TODO : Brice Refaire fonctionner les menus et leur logique

* Éditer le fichier `menus.yml` dans le répertoire `config` (@ ligne 672) et ajouter votre vue index "animals" 

```ruby
  - production:
  	- animals:
  	  - - "animals::index"
    - land_parcels:
      - - "land_parcels::index"
```


***

Retour à la [[journée 5|Jour 5 _ Apprendre Ekylibre]] ou au [[sommaire|Une semaine en Ekylibre]].

***
Agrilibre — Agricultural ERP project on Ekylibre
Copyright (C) 2012 — Author : David JOULIN