Ekylibre est un support pour le développement d'un ERP. En tant que contributeur développeur, vous pouvez participer aux 2 principaux aspects d'Ekylibre :

1. Le framework Ekylibre (la base quoi)
2. Les modules métiers Ekylibre (gestion des données)

Pour que tout le monde puisse avancer dans le même sens, il y a des conventions et des principes à suivre (mais que du bon sens!) .

## Conventions générales
### Langue et internationalisation (I18n)
La langue de développement utilisé est l'anglais. Même si le logiciel est né en France, pour faciliter les échanges et la compréhension mutuelle, le système est développé dans cette langue.
Seuls les fichiers de localisation (placés dans `config/locales`) contiennent d'autres langues. Il existe un utilitaire qui facilitent la traduction dans diverses langues.

## Conventions des modules métiers
### Maître-mots : Simplicité et clarté
Pour que tout le monde se comprennent, il faut que le code soit humain en suivant ces principes :
* Éviter toute forme d’abréviation qui nuisent à la compréhension.
* Pas de préfixes servant de méta-information

### Nommage des tables/modèles
Il existe une liste de mot clés à bannir : `alias`, `and`, `break`, `case`, `class`, `def`, `do`, `else`, `elsif`, `ensure`, `false`, `if`, `include`, `location`, `module`, `next`, `nil`, `not`, `or`, `redo`, `require`, `rescue`, `retry`, `return`, `self`, `super`, `then`, `true`, `type`, `undef`, `unless`, `until`, `when`, `while` et `yield`.
La plupart de ces mot-clés sont issu du langage Ruby. D'autres sont des mot-clés utilisé par Rails (comme `location`).

Les tables qui sont des _"types"_ ne peuvent intégrer la mention `type`, pour cette raison, nous utilisons la mention `nature`. Exemple : `sale_nature`, `subscription_nature`...

### Fichiers d'aide
Les fichiers d'aides se trouve dans `config/locales/<locale>/help`. Il est possible d'écrire un fichier d'aide pour chaque action (`new`, `create`, `edit`...) de chaque contrôleur. Les fichiers sont alors nommés `<contrôleur>-<action>.txt`. Exemple : `sales-index`, `accounts-mark`...

En cas, d'absence de fichier d'aide spécifique à l'action, le fichier `<contrôleur>-index.txt` est utilisé par défaut, s'il existe.

Le format des fichiers est inspiré du format [textile](http://fr.wikipedia.org/wiki/Textile_%28langage%29).

## Conventions au sein du framework Ekylibre
Le framework suit les conventions Ruby on Rails qui font sa force.
