## 1. Installation des outils _Ruby & co_

### 1.a. Dépendances

Dans une console, tapez `sudo apt-get -y update` puis :
```
sudo apt-get -y install build-essential zlib1g-dev libssl-dev libreadline-dev libyaml-dev libcurl4-openssl-dev curl git-core python-software-properties libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison libpq-dev nodejs ruby-dev openjdk-7-jdk libsqlite3-dev libspatialite-dev spatialite-gui libmagic-dev
```

Depuis la version 1.0, une machine virtuelle JAVA est nécessaire pour faire tourner l'application

`sudo gedit /etc/environment` ou `sudo kate /etc/environment`

puis rajouter le chemin de java sur votre machine à la fin du fichier. Dans mon cas (/usr/lib/jvm/java-1.7.0-openjdk-amd64)

```
JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-amd64
```

### 1.b. _Ruby & co_

ALT : pour les personnes voulant tester plusieurs environnements Ruby, vous pouvez passer par [RVM] (https://rvm.io/rvm/install).
```
curl -L https://get.rvm.io | bash -s stable --ruby
```
Pour les autres, Ruby sera normalement déjà installé. 

Une fois Ruby installé, il ne reste qu'à installer les _gems_ ci-dessous :
```
sudo gem install bundler
```

### 1.c. Base de données PostgreSQL

Installation du serveur PostgreSQL et de l'application d'administration PgAdmin (accepter les paquets supplémentaires).
```
sudo apt-get install postgresql pgadmin3
```

Connexion avec l'utilisateur _postgres_ et création d'un utilisateur _ekylibre_ qui pourra créer des bases de données (on vous demande de taper un mot de passe 'Mon_Mot-D3_p45Se!')
```
sudo -u postgres createuser -d -P ekylibre
```

### 1.d. Extension Géospatiale Postgis

```
sudo apt-get install python-software-properties
sudo apt-add-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get update
sudo apt-get install libjson0 libjson0-dev
sudo apt-get install postgis
```

Vérfier que l'utilisateur postgres possede un mot de passe autrement le changer
http://obroll.com/how-to-reset-postgres-password-in-postgresql-ubuntu-11-10-oneiric/

## 2. Configuration du projet Ekylibre

### 2.a. Git

Nous allons maintenant récupérer le projet dans un répertoire (`/home/ekydev/ekylibre` dans notre cas)

Taper dans une console `git clone https://github.com/ekylibre/ekylibre.git /home/ekydev/ekylibre`

### 2.b. Configuration locale du projet

Nous pouvons maintenant configurer notre projet : 

* Taper dans une console :
```
cd /home/ekydev/ekylibre
bundle install
```

### 2.c. Configuration de la base de données du projet

* Aller dans le répertoire `/home/ekydev/ekylibre/config` et copier le fichier `database.postgresl.yml` et le renommer en `database.yml` au même endroit.
* Compléter votre fichier de liaison entre votre application et votre base de données (`config/database.yml`) comme ci-dessous.
vérifier le chemin de postgis 'script_dir: /usr/share/postgresql/9.1/contrib/postgis-2.0'

```yml
development:
  adapter: postgis
  encoding: unicode
  database: ekylibre_development
  pool: 5
  username: ekylibre
  password: Mon_Mot-D3_p45Se!
  host: 127.0.0.1
  script_dir: /usr/share/postgresql/9.1/contrib/postgis-2.0
  postgis_extension: true
  su_username: ekylibre
  su_password: ekylibre
  schema_search_path: public

test:
  adapter: postgis
  encoding: unicode
  database: ekylibre_test
  pool: 5
  username: ekylibre
  password: Mon_Mot-D3_p45Se!
  host: 127.0.0.1
  script_dir: /usr/share/postgresql/9.1/contrib/postgis-2.0
  postgis_extension: true
  su_username: ekylibre
  su_password: ekylibre
  schema_search_path: public
```

* Lancer la création et la migration de votre base de données : `rake db:create db:migrate`

* Lancer le chargement des données de base : `rake db:seed`

* Lancer le chargement des données de démo : `rake db:demo`

* Lancer votre serveur local : `rails server` (ou `rails s`)
* Accéder à votre serveur local
[http://localhost:3000](http://localhost:3000)

Vous devriez voir l'écran de connexion d'Ekylibre. Si c'est le cas, c'est gagné !

***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].