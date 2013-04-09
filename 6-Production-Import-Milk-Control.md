# Import de données liées aux contrôles de productions

## 1. General

*Owner* : [@ionosphere](https://github.com/ionosphere)

*Id* : 6-ANIMAL-IMPORT-001

*Description (FR)*

Certaines productions sont contrôlées globalement et/ou par animal. ces résultats sont souvent mis à disposition en ligne.
Il est necessaire de capitaliser ses informations pour pouvoir les récouper et résoudre les problèmes de productions quand il y en a.

## 2. User Story

```feature
Title : Récupérer les résultats d'analyse du lait

Tags : production, milk, animal, control, event
 
Narrative:
En tant qu'agriculteur 
Je veux récupérer mes résultats d'analyse de lait et les analyser
Afin de résoudre rapidement les problèmes et économiser du temps et de l'argent.

Scenario 1: Vérifier mes résultats
Given I am a dairy farmer with credidentials (a login and a password given by my dairy collecter)
  And I am a user with a minimum role "worker" on "production" module
  And I have some animals in "VL" group and in "production" state during "the current month"
When  I clic on the get my results button focus on "the current month"
Then  I could "consult" or "delete" dairy controls results
  And I could not "modify" dairy controls results
  And I could "saved" or "cancel" dairy controls results
 
Scenario 2: Show my result
Given I am a user with a minimum role "read-only" on "production" module
  And I have some dairy controls results "saved"
When  I clic on the "index" dairy controls results page 
Then  I could "consult" dairy controls results
  And I could not "deleted" or "modify" dairy controls results
```

## 3. Mockup


## 4. Card



***
Retour au [[sommaire|6-Production-Menu]].