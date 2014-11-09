## 1. Installation des briques logicielles

L'installation n'est possible que sur une Ubuntu 14.04 (32 ou 64 bits):

1) Installer la clé GPG publique du dépôt Ekylibre:
```bash
wget -q http://apt.ekylibre.com/ekylibre-keyring.gpg -O- | sudo apt-key add -
```
2) Créer le fichier du dépôt dédié Ekylibre:
```bash
cat <<-EOF | sudo tee /etc/apt/sources.list.d/ekylibre.list
# ekylibre
deb http://apt.ekylibre.com trusty main
EOF
sudo apt-get update
```
3) Installer les paquets nécessaires:
```bash
sudo apt-get install ekylibre postgresql-9.3 postgresql-9.3-postgis-scripts nginx 
```

## 2. Configuration des dépendances
1) Configurer le serveur de bases de données Postgres
```bash
 sudo -i -u postgres psql -f /usr/share/doc/ekylibre/examples/ekylibre.psql
```
2) Configurer le serveur relais nginx
```bash
sudo cp -a /usr/share/doc/ekylibre/examples/nginx.conf /etc/nginx/sites-available/ekylibre.conf
sudo ln -sf /etc/nginx/sites-available/ekylibre.conf /etc/nginx/sites-enabled/ekylibre.conf
sudo rm /etc/nginx/sites-enabled/default
```

## 3. Configuration du projet Ekylibre

1) Renseigner votre configuration de base de données (`/etc/ekylibre/database.yml`):
```bash
sudo cp /usr/share/doc/ekylibre/examples/database.yml /etc/ekylibre/
```

2) Charger le schéma de base de données, incluant les extensions postgis
```bash
cd /usr/share/ekylibre
sudo -u www-data RAILS_ENV=production ./bin/rake db:schema:load
```

3) En option: 
Mode mono-instance(recommandée pour une première installation). À la fin du fichier **/etc/ekylibre/production.rb**:
```ruby
  # Configure Nginx integration. Don't choose both.
  #   1) Sub domain
  require 'apartment/elevators/subdomain'
  config.middleware.use 'Apartment::Elevators::Subdomain'

  # OR 2) Host Hash
  # require 'apartment/elevators/host_hash'
  # config.middleware.use 'Apartment::Elevators::HostHash', {'localhost' => 'demo'}
```
devient 
```ruby
  # Configure Nginx integration.
  require 'apartment/elevators/host_hash'
  config.middleware.use 'Apartment::Elevators::HostHash', {'localhost' => 'default'}
```
Pour obtenir une instance nommée _default_ et accessible sur [http://localhost](http://localhost) 

4) Initialiser l'instance par défaut:
```bash
cd /usr/share/ekylibre
sudo -u www-data RAILS_ENV=production ./bin/rake first_run:default
````

5) Lancer le service ekylibre et le service nginx:
```bash
sudo service ekylibre start
sudo service nginx restart
````
6) Accéder à votre serveur:
[http://localhost](http://localhost)

Vous devriez voir l'écran de connexion d'Ekylibre. Si c'est le cas, c'est gagné !

Dans le cas contraire, tous les journaux sont dans **/var/log/ekylibre/**, et ceux de nginx dans **/var/log/nginx/**

## 4. Réinitialiser son instance:

```bash
cd /usr/share/ekylibre
sudo -u www-data RAILS_ENV=production ./bin/rake tenant:drop TENANT=default
sudo -u www-data RAILS_ENV=production ./bin/rake first_run:default
````
À noter qu'il n'est pas nécessaire d'arrêter le service ekylibre ou nginx pour faire ses opérations.

## 5. Déploiement des données de démonstration
En option: Déployer les données de [demo](https://github.com/ekylibre/first_run-demo) (le paramètre max permet de limiter le nombre d'élèment à importer) : 
1) Télécharger et charger les données
```bash
cd /usr/share/ekylibre
sudo service ekylibre stop
sudo apt-get install -y unzip
sudo wget https://github.com/ekylibre/first_run-demo/archive/master.zip 
sudo mkdir db/first_runs && sudo chown www-data:www-data db/first_runs
sudo -u www-data unzip -d db/first_runs master.zip
sudo mv db/first_runs/first_run-demo-master db/first_runs/demo
sudo -u www-data RAILS_ENV=production rake2.0 first_run max=50 target=demo
sudo rm -rf master.zip db/first_runs/demo
```
2) Si l'on n'est pas dans l'approche par _sous-domaine_, il faut préciser le nom d'instance que l'on vient de créer.
Dans **/etc/ekylibre/production.rb**, remplacer les lignes:
```ruby
  require 'apartment/elevators/host_hash'
  config.middleware.use 'Apartment::Elevators::HostHash', {'localhost' => 'public'}
```
Par 
```ruby
  require 'apartment/elevators/host_hash'
  config.middleware.use 'Apartment::Elevators::HostHash', {'localhost' => 'demo'}
```

Et relancer le service ekylibre:
```bash
sudo service ekylibre start
````

***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].