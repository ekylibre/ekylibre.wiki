## 1. Installation des outils _Ruby & co_

MAJ du 26/06/2014

### 1.a. Dépendances

Pour ubuntu 13.10 x64
Dans une console, tapez `sudo apt-get -y update` puis :
```
sudo apt-get install postgresql-9.1 postgresql-server-dev-9.1 libpq-dev libqtwebkit-dev libmagic-dev libxml2-dev libxslt1-dev libgdal1-dev libjson0-dev zlib1g-dev build-essential wget openjdk-7-jdk graphicsmagick tesseract-ocr tesseract-ocr-fra tesseract-ocr-eng tesseract-ocr-spa pdftk libreoffice poppler-utils poppler-data ghostscript
```

variante pour ubuntu 14.04 x64 (postgresql 9.3)
```
sudo apt-get install postgresql postgresql-server-dev-all libpq-dev libqtwebkit-dev libmagic-dev libxml2-dev libxslt1-dev libgdal1-dev libjson0-dev zlib1g-dev build-essential wget openjdk-7-jdk graphicsmagick tesseract-ocr tesseract-ocr-fra tesseract-ocr-eng tesseract-ocr-spa pdftk libreoffice poppler-utils poppler-data ghostscript libreadline-dev
```

Depuis la version 1.0, une machine virtuelle JAVA est nécessaire pour faire tourner l'application

`sudo gedit /etc/environment` ou `sudo kate /etc/environment` ou `sudo mousepad /etc/environment`

puis rajouter le chemin de java sur votre machine à la fin du fichier. Dans mon cas (/usr/lib/jvm/java-1.7.0-openjdk-amd64)

```
JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-amd64
NOKOGIRI_USE_SYSTEM_LIBRARIES=1
```

### 1.b. Base de données PostgreSQL

Installation de l'application d'administration PgAdmin (accepter les paquets supplémentaires).
```
sudo apt-get install pgadmin3
```

ne pas oublier de mettre un mot de passe à l'utilisateur postgres ou de créer un utilisateur ayant des droits d'admin (utile pour installer postgis)
cf http://doc.ubuntu-fr.org/postgresql
cf http://obroll.com/how-to-reset-postgres-password-in-postgresql-ubuntu-11-10-oneiric/

Connexion avec l'utilisateur _postgres_ et création d'un utilisateur _ekylibre_ qui pourra créer des bases de données (on vous demande de taper un mot de passe 'Mon_Mot-D3_p45Se!')
```
sudo -i -u postgres
createuser -P <nom_utilisateur>
```

### 1.c. Extension Géospatiale Postgis

#### Méthode manuelle

installer Geos (~> 3.4.2) depuis trac.osgeo.org/geos:
```
wget http://download.osgeo.org/geos/geos-3.4.2.tar.bz2 && tar xjvf geos-3.4.2.tar.bz2 && cd geos-3.4.2 && ./configure && make && sudo make install
```

installer Proj4 (~> 4.8.0) depuis trac.osgeo.org/proj:
```
wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz && tar xzvf proj-4.8.0.tar.gz && cd proj-4.8.0 && ./configure && make && sudo make install
```

installer PostGIS (~> 2.1.0) depuis postgis.net:
```
wget http://download.osgeo.org/postgis/source/postgis-2.1.0.tar.gz && tar xzvf postgis-2.1.0.tar.gz && cd postgis-2.1.0 && ./configure && make && sudo make install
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

si vous utilisez RBENV, il faut installer Ruby avec l'option suivante pour pouvoir lancer le mode console

```
CONFIGURE_OPTS="--with-readline-dir=/usr/include/readline" rbenv install 2.0.0-p481
```

Pour les autres, Ruby sera normalement déjà installé. 

Une fois Ruby installé, il ne reste qu'à installer les _gems_ ci-dessous :

```
sudo apt-get install bundler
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

```yml
development:
  adapter: postgis
  host: 127.0.0.1
  encoding: unicode
  database: ekylibre_development
  pool: 5
  username: ekylibre
  password: ekylibre
  postgis_extension: true
  su_username: ekylibre
  su_password: ekylibre
  schema_search_path: public,postgis

test:
  adapter: postgis
  host: 127.0.0.1
  encoding: unicode
  database: ekylibre_test
  pool: 5
  username: ekylibre
  password: ekylibre
  postgis_extension: true
  su_username: ekylibre
  su_password: ekylibre
  schema_search_path: public,postgis
```

* Lancer la création et la migration de votre base de données : `rake db:create db:migrate`

* Lancer le chargement des données de démo (le paramètre max permet de limiter le nombre d'élèment à importer) : `rake first_run max=50`

* Lancer votre serveur local : `rails server` (ou `rails s`)
* Accéder à votre serveur local
[http://localhost:3000](http://localhost:3000)

Vous devriez voir l'écran de connexion d'Ekylibre. Si c'est le cas, c'est gagné !

***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].