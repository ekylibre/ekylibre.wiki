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

3) Initialiser l'instance par défaut:
```bash
cd /usr/share/ekylibre
sudo -u www-data RAILS_ENV=production ./bin/rake first_run:default
````

4) Lancer le service ekylibre et le service nginx:
```bash
sudo service ekylibre start
sudo service nginx restart
````
5) Accéder à votre serveur:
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


***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].