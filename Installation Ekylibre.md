## 1. Installation 

L'installation n'est possible que sur une Ubuntu 14.04 (32 ou 64 bits):

1) Télécharger le script d’installation

```bash
wget http://apt.ekylibre.com/install-ekylibre
````
Exécuter ce script en tant que root
````bash
sudo bash install-ekylibre
````

## 2. Réinitialiser son instance:

```bash
cd /usr/share/ekylibre
sudo -u www-data RAILS_ENV=production ./bin/rake tenant:drop TENANT=default
sudo -u www-data RAILS_ENV=production ./bin/rake first_run:default
````
À noter qu'il n'est pas nécessaire d'arrêter le service ekylibre ou nginx pour faire ses opérations.

## 3. Méthode manuelle

[[Installation manuelle]]

***
Retour à [[la journée 3|Jour 3 _ apprendre l'environnement de développement]] ou au [[sommaire|Une semaine en Ekylibre]].