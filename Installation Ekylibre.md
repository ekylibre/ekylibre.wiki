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

1) La configuration initiale pse fait en ligne ou avec la méthode dite du _first_run_.
Si vous souhaitez avoir une instance initiale plus aboutie, il faut éditer le fichier **/var/ekylibre/db/first_runs/default/manifest.yml**. Voici un exemple simple de _first_run_ :
```yaml
---
currency: EUR                                    # Code monnaie, cf http://open-nomenclature.org/nomenclatures/currencies
country: fr                                      # Code pays, cf http://open-nomenclature.org/nomenclatures/countries
language: fra                                    # Code langue, cf http://open-nomenclature.org/nomenclatures/languages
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
    password: 12345678                           # Mot de passe
    employed: true
chart_of_account: fr_pcga                        # Code plan comptable, cf http://open-nomenclature.org/nomenclatures/charts_of_accounts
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