## Introduction

Nous avons maintenant une application avec laquelle nous pouvons interagir mais non finalisée car il manque encore pas mal de choses (les traductions, le routage, les droits et l'aide contextuelle).

## 1 - Ajout d'une icone

1. Ouvrir le fichier `icon.svg` qui est dans le dossier `app/themes/tekyla/images` avec Inkscape puis cliquer sur "Entrer dans le groupe"

Dessiner votre icone sur la 1ere ligne en partant du bas uniquement.
 
2. Ouvrir le fichier `generate.rb` et rajouter le nom de votre icone à la suite de la liste `icons =`

Lancer ce script via une console `ruby generate`
 
3. Ouvrir le fichier `buton.css.scss` qui est dans le dossier `app/themes/tekyla/stylesheets` et rajouter le nom de votre icone à la suite de la liste `$buttons-names =`

4. Appeller vos icones en modifiant le fichier `screen.css.scss`


***

Retour à la [[journée 5|Jour 5 _ Apprendre Ekylibre]] ou au [[sommaire|Une semaine en Ekylibre]].

***
Agrilibre — Agricultural ERP project on Ekylibre
Copyright (C) 2012 — Author : David JOULIN