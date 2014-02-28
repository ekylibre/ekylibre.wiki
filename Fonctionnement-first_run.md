## Introduction

Le *first_run* est une méthode qui est appelée pour charger des données existantes et les transcoder avant de les enregistrer dans la base de données.

Ce concept a été mis en place pour palier à la complexité connu des ERP qui d'habitude, nécessitent de longues journées de paramétrage et de saisie avant de pouvoir s'en servir.

2 cas peuvent se présenter :

* La source de vos données est connue (coopérative, télépac...), les données seront récupérées puis déposées dans un dossier au nom de la source. 
* La source de vos données est inconnue ou non normalisée, les données seront saisies dans un tableur puis déposées dans un dossier du répertoire `alamano`.

Le but est de construire une arborescence de fichiers qui seront ensuite importés dans **Ekylibre**.

### Préparer son dossier
Pour commencer voici les premières actions à entreprendre :

* Créer un dossier du nom de votre structure ou équivalent (ex : gaecjoulin)
* Créer un sous-dossier "alamano" (ex : gaecjoulin/alamano)

Ce dossier va servir à stocker toutes vos données personnalisées (tableurs...).

***
Retour au [[sommaire|First run n1]] ou allez à l'étape [[Base|Base first_run]].