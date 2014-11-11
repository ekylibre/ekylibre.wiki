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

## 2. Configurer ou Réinitialiser son instance:

1) La configuration initiale se fait avec la méthode dite du _first_run_. 
Si vous souhaitez avoir une instance initiale plus aboutie, il faut éditer le fichier **/var/ekylibre/db/first_runs/default/manifest.yml**. Voici un exemple simple de _first_run_ :
```yaml
currency: EUR                                    # Code monnaie
country: fr                                      # Code pays
language: fra                                    # Code langue
map_measure_srid: 2154                           # Code référentiel spatial
company:
  last_name: EKYLIBRE SAS                        # Nom
  addresses:
    email: default@nowhere.com                   # Adresse e-mail de votre société
    mail:
      line_4: 1, place de la Bourse              # Adresse de votre société
      line_6: 33000 BORDEAUX                     # Code postal et ville de votre société
users:
  admin@ekylibre.org:                            # Adresse e-mail qui sert d'identifiant
    first_name: Eky                              # Prénom
    last_name: LIBRE                             # Nom de famille
    password: ekylibre                           # Mot de passe
    employed: true
    password: ekylibre                           # Mot de passe
chart_of_account: fr_pcga                        # Code plan comptable
catalogs:
  VENTE:                                         # Code d'un catalogue de prix
    name: Prix de vente                          # Nom d'un catalogue de prix
    usage: sale                                  # Usage d'un catalogue de prix
  COUT:
    name: "Prix d'usage"
    usage: cost
  ACHAT:
    name: "Prix d'achat"
    usage: purchase
````

Il peut être complété en suivant [[ce guide|Base-first_run]]

2) Pour réinitialiser son instance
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