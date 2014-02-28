## Données de base

Avant toute chose, **Ekylibre** doit connaître certaines informations de base.
Ces informations sont stockés dans un fichier au format [YAML](http://fr.wikipedia.org/wiki/YAML).

* à la racine de votre dossier, créer un fichier `manifest.yml` ou bien récupérer celui qui est sur le [dépôt](https://raw.github.com/ekylibre/ekylibre/master/db/first_runs/demo/manifest.yml).
* ouvrez ce fichier et personnaliser le selon votre cas.

> Attention à bien respecter les indentations

> La liste des codes ou des références sont visibles sur le projet [open-nomenclature.org](http://open-nomenclature.org).

```yaml
currency: EUR                                                   # Code monnaie
country: fr                                                     # Code pays
language: fra                                                   # Code langue
map_measure_srid: 2154                                          # Code référentiel spatial
demo: true                                                      # Mode démo (oui/non)
company:
  last_name: GAEC DUPONT                                        # Nom
  addresses:
    email: gaec.dupont@truc.com                                 # Adresse e-mail de votre société
    mail:
      line_4: 8 rue du bouil bleu                               # Adresse de votre société 
      line_6: 17250 SAINT-PORCHAIRE                             # Code postal et ville de votre société
users:
  admin@ekylibre.org:                                           # Adresse e-mail de l'utilisateur 1 qui sert d'identifiant
    first_name: Christian                                       # Prénom
    last_name: DUPONT                                           # Nom de famille
    password: 12345678                                          # Mot de passe
chart_of_account: fr_pcga                                       # Code plan comptable
financial_years:
  EX2010:                                                       # Code d'un exercice comptable
    started_at: 2010-01-01                                      # Début d'un exercice comptable (format AAAA-MM-JJ)
    stopped_at: 2010-12-31                                      # Fin d'un exercice comptable (format AAAA-MM-JJ)
catalogs:
  VENTE:                                                        # Code d'un catalogue de prix
    name: Prix de vente                                         # Nom d'un catalogue de prix
    usage: sale                                                 # Usage d'un catalogue de prix
  COUT:
    name: "Prix d'usage"
    usage: cost
  ACHAT:
    name: "Prix d'achat"
    usage: purchase
accounts:                                                       # Description de compte comptables
  banque:                                                       # Code d'un compte comptable de banque
    name: Banque CRCA                                           # Nom d'un compte de banque
    number: 51210000                                            # Numéro d'un compte de banque
  caisse:                                                       # Code d'un compte comptable de caisse
    name: Caisse                                                # Nom d'un compte comptable de caisse
    number: 531101                                              # Numéro d'un compte de caisse
cashes:
  caisse:                                                       # Code d'une trésorerie
    name: Caisse                                                # Nom d'une trésorerie
    nature: cash_box                                            # Type d'une trésorerie (compte bancaire ou caisse)
    journal: cash                                               # Code journal d'une trésorerie
    account: caisse                                             # Code comptable d'une trésorerie (décrit au dessus)
  banque:
    name: Compte courant CA                         
    journal: bank 
    account: banque 
    mode: iban                                                  # Mode de saisie IBAN ou BBAN (RIB)
    country: fr                                                 # Code pays de la banque
    iban: "FR7611111222223333333333391"                         # Numéro IBAN du compte
net_services:                                                   # Services en ligne
  telepac:                                                      # Nom d'un service web (ex: TELEPAC)
    pacage_number: 852364554                                    # Nom et valeur du premier identifiant pour ce service
    password: 12345                                             # Nom et valeur du second identifiant pour ce service
  synel:
    synel_username: 17387001
    password: 12345
  lilco:
    lilco_labratory_code: toto
    password: 12345
  msa:
    msa_username: toto
    password: 12345
  charentes_alliance_extranet:
    charentes_alliance_extranet_username: toto
    password: 12345
identifiers:                                                    # Identifiants
  pacage_number: 12346578                                       # Nom et valeur d'un identifiant
  husbandry_owner_number: FR01700006989
  cattling_root_number: 173513
  cattling_number: FR17387001
```

Ce fichier doit ensuite se trouver à la racine de votre dossier comme on peut le voir [ici](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo).

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[Parcellaire|Parcellaire first_run]].