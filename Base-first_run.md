## Données de base

Avant toute chose, **Ekylibre** doit connaître certaines informations de base.
Ces informations sont stockés dans un fichier au format [YAML](http://fr.wikipedia.org/wiki/YAML).

* à la racine de votre dossier, créer un fichier `manifest.yml` ou bien récupérer celui qui est sur le [dépôt](https://raw.github.com/ekylibre/ekylibre/master/db/first_runs/demo/manifest.yml).
* ouvrez ce fichier et personnaliser le selon votre cas.

> Attention à bien respecter les indentations

> La liste des codes ou des références sont visibles sur le projet [open-nomenclature.org](http://open-nomenclature.org).

```yaml
currency: EUR 							#code monnaie
country: fr 							#code pays
language: fra 							#code langue
map_measure_srid: 2154 					#code référentiel spatial
demo: true 								#mode démo (oui/non)
company:
  last_name: GAEC DUPONT 				#nom
  addresses:
    email: gaec.dupont@truc.com 		#email de votre société
    mail:
      line_4: 8 rue du bouil bleu 		#adresse de votre société 
      line_6: 17250 SAINT-PORCHAIRE 	#code postal et ville de votre société
users:
  admin@ekylibre.org: 					#email de l'utilisateur 1 qui sert d'identifiant
    first_name: Christian 				#prénom
    last_name: DUPONT 					#nom
    password: 12345678 					#mot_de_passe
chart_of_account: fr_pcga 				#code plan comptable
financial_years:
  EX2010: 								#code de l'exercice comptable
    started_at: 2010-01-01 				#début exercice comptable (format AAAA-MM-JJ)
    stopped_at: 2010-12-31				#fin exercice comptable (format AAAA-MM-JJ)
catalogs:
  VENTE: 								#code d'un catalogue de prix
    name: Prix de vente 				#nom d'un catalogue de prix
    usage: sale 						#usage d'un catalogue de prix
  COUT:
    name: "Prix d'usage"
    usage: cost
  ACHAT:
    name: "Prix d'achat"
    usage: purchase
accounts:								#description de codes comptables
  banque: 								#code d'un compte comptable de banque
    name: Banque CRCA   				#nom du compte de banque
    number: 51210000    				#code comptable du code de banque
  caisse:								#code d'un compte comptable de caisse
    name: Caisse 						#nom d'un compte comptable de caisse
    number: 531101 						#code comptable du compte de caisse
cashes:
  caisse: 								#code d'une trésorerie
    name: Caisse 						#nom d'une trésorerie
    nature: cash_box					#nature d'une trésorerie
    journal: cash						#code journal d'une trésorerie
    account: caisse						#code comptable d'une trésorerie (décrit au dessus)
  banque:
    name: Compte courant CA 			
    journal: bank 
    account: banque 
    mode: iban 							#mode
    country: fr 						#code pays
    iban: "FR7611111222223333333333391" #numéro IBAN du compte
net_services:							#services web
  telepac:								#nom d'un service web (ex: TELEPAC)
    pacage_number: toto					#nom et valeur du premier identifiant pour ce service
    password: 12345						#nom et valeur du second identifiant pour ce service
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
identifiers:							#identifiants
  pacage_number: 12346578				#nom et valeur d'un identifiant
  husbandry_owner_number: FR01700006989
  cattling_root_number: 173513
  cattling_number: FR17387001
```

Ce fichier doit ensuite se trouver à la racine de votre dossier comme on peut le voir [ici](https://github.com/ekylibre/ekylibre/tree/master/db/first_runs/demo).

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[parcellaire|Parcellaire first_run]].