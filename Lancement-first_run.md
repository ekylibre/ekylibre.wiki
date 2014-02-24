
## Commnande

Le first_run est une méthode qui est appellée pour charger des données et les transcoder avant des les enregistrer dans la base de données.

* first_run : effectue un rollback complet si une erreur survient
* first_runs : effectue un rollback partiel (reprise possible à partir de l'erreur)

* options [ folder | max ]
  folder : le nom du dossier racine
  max : fixe une limite pour chaque partie du first_run ( 50 enregistrements pour chaque )

```cmd

cd /../../ekylibre

rake first_run folder=gaecjoulin max=50


```

**Validation**

***