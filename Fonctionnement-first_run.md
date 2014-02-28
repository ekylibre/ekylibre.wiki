## Introduction

Le first_run est une méthode qui est appellée pour charger des données existantes et les transcoder avant des les enregistrer dans la base de données.

Ce concept a été mis en place pour palier à la compléxité connu des erp qui d'habitude, nécessite de longues journées de paramétrages et de saisies avant de pouvoir s'en servir.

Plusieurs cas peuvent se présenter :

>> la source de vos données est connue (coopérative, telepac,...), les données seront récupérées puis déposées dans un dossier au nom de la source
  
>> la source de vos données est inconnue ou non normalisée, les données seront saisies dans un tableur puis déposées dans un dossier du répertoire `alamano`

Le but est de construire une arborescence de fichiers qui seront ensuite importés par Ekylibre.

* Etape 1 : Créer un dossier du nom de votre instance (ex : gaecjoulin)

* Etape 2 : Créer un sous-dossier "alamano" (ex : gaecjoulin/alamano)

Ce dossier va servir à stocker toutes vos données personnalisées ( tableur,...)

***
Retour au [[sommaire|First run n1]] ou allez à [[Etape Base|Base first_run]]