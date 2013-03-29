## Introduction

Nous cherchons à formaliser la modélisation des produits et des services utilisés dans Ekylibre.
Cette modélisation est largement inspiré du modèle CEMAgrim.

## 1. General

*Owner* : [@ionosphere](https://github.com/ionosphere)

*Id* : 0-SFD-Products

*Description (FR)*

Les produits doivent répondre à l'éxigence générale du projet "Simple et Complet"

Les différents diagrammes relatifs aux modeles "produits" peut être générés via les commandes suivantes dans Ekylibre :

```console
rake erd inheritance=true polymorphism=true title='Ekylibre_1.0_Product' filename='Ekylibre_model_Product' only="Fungus,BioProduct,Animal,Vegetal,LandParcel,Equipment,Matter,Place,Warehouse,Product,ProductNature,ProductVariety,ProductNatureCategory,ProductMembership,ProductLocalization,ProductGroup"
```

```console
rake erd title='Ekylibre_1.0_All' filename='Ekylibre_model_All' orientation='vertical'
```

```console
rake erd attributes=false title='Ekylibre_1.0_All_light' filename='Ekylibre_model_All_light'
```

## 2. Modeles

### 2.A Produit (Product)

#### Définitions

Un produit est un objet physique ou informationnel de l'entreprise.
Il est utilisé, produit ou mobilisé au sein de l'entreprise.

#### Régles de gestion intra-modèle

Un produit est rattaché à un animal ou un groupe d'animaux.
Un produit peut être actif ou inactif.
un évenement peut déclencher des phases ou cycles biologiques (vie, reproduction, ...).

#### Régles de gestion inter-modèle

## 3. User Stories

### 3.1 Eleveur

ID : #P001
Titre : Enregistrement d'une naissance

Résumé : En tant qu'exploitant agricole, je veux enregistrer un animal qui vient de naitre.

Notes :…

Tests d’acceptations :

    Tester avec un animal qui n'a pas de père connu : OK
    Tester avec une carte sofinco : KO
    Tester avec une carte expirée : KO
    Tester avec un numéro de carte incorrect : KO
    Tester avec un montant supérieur à 100 € : OK
