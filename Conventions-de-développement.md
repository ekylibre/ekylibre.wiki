Ekylibre est un support pour le développement d'un ERP. En tant que contributeur développeur, vous pouvez participer aux 2 principaux aspects d'Ekylibre :

1. Le framework Ekylibre (la base quoi)
2. Les modules métiers Ekylibre (gestion des données)

Pour que tout le monde puisse avancer dans le même sens, il y a des conventions et des principes à suivre (mais que du bon sens!) .

## Conventions générales

### Simplicité
Ekylibre est basé sur l'idée : **Simplicité ⇒ Fiabilité ⇒ Adhésion**. Si Ekylibre, dans son développement comme dans son utilisation, est simple, alors les utilisateurs/développeurs auront plus facilement confiance et donc adhéreront d'autant plus facilement.

Et attention, il est souvent plus compliqué de faire simple qu'il n'est simple de faire compliqué.

### Langue de développement
La langue de développement utilisé est l'anglais. Même si le logiciel est né en France, pour faciliter les échanges et la compréhension mutuelle, le système est développé dans cette langue.
Seuls les fichiers de localisation (placés dans `config/locales`) contiennent d'autres langues. Voir ci-dessous pour plus de détails.

## Conventions des modules métiers

### Écriture du code
Pour que tout le monde se comprennent, il faut que le code soit humain en suivant ces principes :
* Éviter toute forme d’abréviation ou de codification qui ne respectent pas de standards internationalement reconnu et qui de fait, nuisent à la compréhension.
* Pas de préfixes/suffixes servant de méta-information sur l'objet.
* Des commentaires pour chaque méthode expliquant son rôle, ses paramètres d'entrées et ses sorties. [YARD](http://rubydoc.info/docs/yard) est recommandé pour toutes ces descriptions car il rend l'information directement lisible sur [RDoc.info](http://rubydoc.info/github/ekylibre/ekylibre/master/frames).
* Utiliser `rake clean:code` qui supprime les espaces en fin de ligne dans tous les fichiers avant de publier des modifications. 

### Nommage des classes et méthodes
Il existe une liste de mot clés à bannir : `alias`, `and`, `break`, `case`, `class`, `def`, `default`, `do`, `else`, `elsif`, `ensure`, `false`, `if`, `include`, `location`, `module`, `next`, `nil`, `not`, `or`, `redo`, `require`, `rescue`, `retry`, `return`, `self`, `super`, `then`, `true`, `type`, `undef`, `unless`, `until`, `when`, `while` et `yield`.
La plupart de ces mot-clés sont issu du langage Ruby et SQL. D'autres sont des mot-clés utilisé par Rails (comme `location`).

Les tables qui sont des _"types"_ ne peuvent intégrer la mention `type`, pour cette raison, nous utilisons la mention `nature`. Exemple : `sale_nature`, `subscription_nature`...

### Migrations
Chaque table doit contenir un minimum de colonnes pour le suivi. Pour les ajouter rapidement, il faut utiliser les méthodes `stamps` et `add_stamps_indexes`. Exemple :
```ruby
    ...
    create_table :animals do |t|
      ...
      t.stamps
    end
    add_stamps_indexes :animals
    ...
```

### Nommage des clés étrangères
Si Rails permet facilement de gérer les clés étrangères en les nommant sur la base de la table distante, il faut éviter de le faire si la nom de la clé perd son sens. Il est préférable de rajouter une option `:class_name` pour définir la table :
```ruby
# app/models/entity.rb
class Entity < CompanyRecord
  ...
  belongs_to :proposer, :class_name => "Entity"
  ...
end
```
Dans cet exemple, l'utilisation de `entity` à la place de `proposer` aurait été source d’ambiguïté : Est-ce que `entity` est le parrain, responsable, le créateur ?

### Nommage et caractéristiques des colonnes/attributs

* Pour les périodes, il est recommandé d'utiliser `started_at` et `stopped_at` (ou éventuellement `started_on` et `stopped_on` pour des durées en journées entières).
* De manière générale, il est recommandé d'utiliser des `timestamp` ou `datetime` pour les informations temporelles en remplacement des `date` qui manque de précision.
* Toute description d'un modèle destiné à l'utilisateur seulement se met dans une colonne `comment`. Cette information n'a pas apparaitre sur les documents officiels. Dans ces cas-là, il faut nommer la colonne `description`.
* Les valeurs décimales sont toutes de type `decimal`, leurs _précision_ et _échelle_ doivent être renseignées :
  * Les colonnes monétaires doivent être du type `decimal(19,4)`.
  * Les colonnes de taux de conversion (monétaires ou non) doivent être du type `decimal(19,10)`.
* Les colonnes booléennes doivent toujours être obligatoirement renseignées et par défaut à FAUX (`false`).
* Les colonnes booléennes utilisées pour exprimer la notion _"par défaut"_ doivent être intitulées `by_default` (en remplacement de `default` qui est un mot clé)

### Modèles
Tous les modèles (sauf `Company`) héritent de `CompanyRecord`. Cette convention permet de gérer facilement les comportements communs à l'ensemble des modèles spécifiques à la structure.
```ruby
# app/models/event.rb
class Event < CompanyRecord
  ...
end
```

Vous pouvez utiliser les méthodes de scaffolding d'Ekylibre pour gagner du temps
`rails g backend_scaffold MyModel` où MyModel est le nom de votre modele.

Ex avec le modèle Campaign

```bash
rails g backend_scaffold Campaign
       route  resources :campaigns do
  collection do
    get :list
    unroll_all
  end
end
      create  app/models/campaign.rb
      create  app/controllers/backend/campaigns_controller.rb
      create  app/views/backend/campaigns/index.html.haml
      create  app/views/backend/campaigns/show.html.haml
      create  app/views/backend/campaigns/_form.html.haml
      create  test/fixtures/campaigns.yml
      create  test/unit/campaign_test.rb
      create  test/functional/backend/campaigns_controller_test.rb
```

Il faut juste veiller à éditer le fichier contenant les routes `route.rb` et repositionner les routes nouvelles au bon endroit.

### Contrôleurs
Tous les modèles (de la partie Administration) héritent de `AdminController`. Cette convention permet de gérer facilement le contrôle des accès. Exemple :
```ruby
# app/controllers/events_controller.rb
class EventsController < AdminController
  ...
end
```


### Traductions
Les fichiers de traduction se trouvent dans `config/locales/<locale>`. Le code de la `locale` est basé sur le standard [ISO 639-3](http://fr.wikipedia.org/wiki/ISO_639-3).
Ils sont au format YAML. Pour chaque langue, on retrouve les mêmes fichiers. Ceux qui nous intéressent sont :
* `action.yml` relatif aux vues et contrôleurs
* `models.yml` relatif aux modèles 

Pour mettre à jour, les fichiers de traduction, il faut utiliser la commande `rake clean:locales`. Cette procédure parcourt l'application à la recherche des traductions manquantes (sauf celles des vues pour l'instant) et met à jour les fichiers de la langue de référence (l'anglais). Dans un second temps, les fichiers des autres locales sont mis à jour en fonction de cette référence.
Cette procédure n'est pas destructive, il complète et annote les traductions actuelles :
* Les lignes précédées de `# ` sont en attente de traduction
* Les lignes suivies de ` #?` ne sont pas utilisables (sauf dans le cas de la pluralisation)

Il est important de **respecter l'orthographe, la grammaire et la typographie de la langue** car ce sont des facteurs directs de la compréhension de l'interface.

### Aide
Les fichiers d'aides se trouvent dans `config/locales/<locale>/help`. Il est possible d'écrire un fichier d'aide pour chaque action (`new`, `create`, `edit`...) de chaque contrôleur. Les fichiers sont alors nommés `<contrôleur>-<action>.txt`. Exemple : `sales-index`, `accounts-mark`...

En cas, d'absence de fichier d'aide spécifique à l'action, le fichier `<contrôleur>-index.txt` est utilisé par défaut, s'il existe.

Le format des fichiers est inspiré du format [textile](http://fr.wikipedia.org/wiki/Textile_%28langage%29).

## Conventions au sein du framework Ekylibre
Le framework suit les conventions de Ruby on Rails.

### Thèmes
_À venir. En attente de la centralisation des thèmes._

### Entre `lib` et gems
