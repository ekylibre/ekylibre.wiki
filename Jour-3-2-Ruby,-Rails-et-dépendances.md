## 1. Installation des outils ruby and co

### 1.a dépendances

>> dans une console, taper

```
sudo apt-get -y update
```

puis

```
sudo apt-get -y install build-essential zlib1g-dev libssl-dev libreadline-dev libyaml-dev libcurl4-openssl-dev curl git-core python-software-properties libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison libpq-dev nodejs ruby-dev
```

### 1.b Ruby and co.

ALT : pour les personnes voulant tester plusieurs environnements Ruby , vous pouvez passer par [RVM] (https://rvm.io/rvm/install)
```
\curl -L https://get.rvm.io | bash -s stable --ruby
```

pour les autres, ruby sera normalement déjà installé.il ne reste qu'à installer les paquets ci-dessous
```
sudo gem install bundler
```

### 1.c Postgresql

Installation du serveur Postgresql et de l'application d'administration PgAdmin (accepter les paquets supp.)
```
sudo apt-get install postgresql pgadmin3
```

Connexion avec l'utilisateur postgres et création d'un utilisateur ekylibre qui pourra créer des bases de données (on vous demande de taper un mot de passe 'Mon_Mot-D3_p45Se!')
```
sudo -u postgres createuser -d -P ekylibre
```

## 2. Configuration du projet Ekylibre

### 2.a git

Nous allons maintenant récupérer le projet dans un répertoire ( `/home/ekydev/ekylibre` dans notre cas )

>> taper dans une console

`git clone https://github.com/ekylibre/ekylibre.git /home/ekydev/ekylibre`

### 2.b Configuration locale du projet

Nous pouvons maintenant configurer notre projet

>> taper dans une console

```
cd /home/ekydev/ekylibre
bundle install
```

### 2.c Configuration de la base de données du projet

>> aller dans le répertoire `/home/ekydev/ekylibre/config` et copier le fichier `database.postgresl.yml` et le renommer en `database.yml` au même endroit.

>> compléter votre fichier de liaison entre votre application et votre base de données comme ci-dessous

```yml
development:
  adapter: postgresql
  encoding: unicode
  database: ekylibre_development
  pool: 5
  username: ekylibre
  password: Mon_Mot-D3_p45Se!
  host: 127.0.0.1

test:
  adapter: postgresql
  encoding: unicode
  database: ekylibre_test
  pool: 5
  username: ekylibre
  password: Mon_Mot-D3_p45Se!
  host: 127.0.0.1
```

>> lancer la création et la migration de votre base de données
`rake db:create db:migrate`

>> lancer votre serveur local
`rails s`

>> acceder à votre serveur local
[http://localhost:3000](http://localhost:3000)

Vous devriez voir l'écran de connexion d'Ekylibre
Si c'est le cas, c'est gagné !

***
retour [[Jour 3 _ apprendre l'environnement de developpement]]