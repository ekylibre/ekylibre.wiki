## 1. Installation des outils _Ruby & co_

MAJ du 21/07/2013 sous Xubuntu 13.04 x64

### 1.a. Dépendances

Dans une console, tapez `sudo apt-get -y update` puis :
```
sudo apt-get -y install build-essential wget zlib1g-dev libssl-dev libreadline-dev libyaml-dev libcurl4-openssl-dev curl git-core python-software-properties libxml2-dev libxslt-dev autoconf libc6-dev libncurses5-dev automake libtool bison nodejs ruby-dev openjdk-7-jdk tesseract-ocr tesseract-ocr-fra tesseract-ocr-eng tesseract-ocr-spa graphicsmagick pdftk libreoffice poppler-utils poppler-data ghostscript graphviz imagemagick qt4-default libqt4-dev libmagic1 libmagic-dev
```

Depuis la version 1.0, une machine virtuelle JAVA est nécessaire pour faire tourner l'application

`sudo gedit /etc/environment` ou `sudo kate /etc/environment` ou `sudo mousepad /etc/environment`

puis rajouter le chemin de java sur votre machine à la fin du fichier. Dans mon cas (/usr/lib/jvm/java-1.7.0-openjdk-amd64)

```
JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-amd64
```

### 1.b. Base de données PostgreSQL

Installation du serveur PostgreSQL et de l'application d'administration PgAdmin (accepter les paquets supplémentaires).
```
sudo apt-get install postgresql-9.1 postgresql-server-dev-9.1 libpq-dev pgadmin3
```

ne pas oublié de mettre un mot de passe à l'utilisateur postgres ou de créer un utilisateur ayant des droits d'admin (utile pour installer postgis)
cf http://doc.ubuntu-fr.org/postgresql
cf http://obroll.com/how-to-reset-postgres-password-in-postgresql-ubuntu-11-10-oneiric/

Connexion avec l'utilisateur _postgres_ et création d'un utilisateur _ekylibre_ qui pourra créer des bases de données (on vous demande de taper un mot de passe 'Mon_Mot-D3_p45Se!')
```
sudo -i -u postgres
createuser -P <nom_utilisateur>
```

### 1.c. Extension Géospatiale Postgis

#### Méthode 1 automatique

```
sudo apt-get install python-software-properties
sudo apt-add-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get update
sudo apt-get install libjson0 libjson0-dev
sudo apt-get install postgis postgresql-9.1-postgis-2.0
```

#### Méthode 2 manuelle

installer Geos (~> 3.3.8) depuis trac.osgeo.org/geos:
```
wget http://download.osgeo.org/geos/geos-3.3.8.tar.bz2 && tar xjvf geos-3.3.8.tar.bz2 && cd geos-3.3.8 && ./configure && make && sudo make install
```

installer Proj4 (~> 4.8) depuis trac.osgeo.org/proj:
```
wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz && tar xzvf proj-4.8.0.tar.gz && cd proj-4.8.0 && ./configure && make && sudo make install
```

installer PostGIS (~> 2.0) depuis postgis.net:
```
wget http://download.osgeo.org/postgis/source/postgis-2.0.3.tar.gz && tar xzvf postgis-2.0.3.tar.gz && cd postgis-2.0.3 && ./configure && make && sudo make install
```

### 1.d. Base de données Sqlite

pour ceux qui souhaite un environnement Sqlite
```
sudo apt-get install libsqlite3-dev libspatialite-dev spatialite-gui
```


### 1.e. _Ruby & co_

ALT : pour les personnes voulant tester plusieurs environnements Ruby, vous pouvez passer par [RVM] (https://rvm.io/rvm/install) ou [RBENV](https://github.com/sstephenson/rbenv).
```
curl -L https://get.rvm.io | bash -s stable --ruby
```
ou
```
sudo apt-get -y install ruby1.9.1 ruby1.9.1-dev
```

Pour les autres, Ruby sera normalement déjà installé. 

Une fois Ruby installé, il ne reste qu'à installer les _gems_ ci-dessous :

```
sudo gem install bundler
```

## 2. Configuration du projet Ekylibre

### 2.a. Git

Nous allons maintenant récupérer le projet dans un répertoire (`/home/ekydev/ekylibre` dans notre cas)

Taper dans une console `git clone https://github.com/ekylibre/ekylibre.git /home/ekydev/ekylibre`

### 2.b. Configuration locale du projet

Nous pouvons maintenant configurer notre projet : 

* Taper dans une console :
```
cd /home/ekydev/ekylibre
sudo bundle install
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

* Lancer le chargement des données de démo (le paramètre max permet de limiter le nombre d'élèment à importer) : `rake db:demo max=5`

* Lancer votre serveur local : `rails server` (ou `rails s`)
* Accéder à votre serveur local
[http://localhost:3000](http://localhost:3000)

Vous devriez voir l'écran de connexion d'Ekylibre. Si c'est le cas, c'est gagné !

***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].