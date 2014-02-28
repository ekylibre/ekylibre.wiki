## Lancement en mode local

Le first_run est une méthode qui est appelée pour charger les données de votre dossier et les transcoder avant de les enregistrer dans la base de données.

* first_run : effectue un *rollback* complet si une erreur survient (rien n'est enregistré dans la base de données)
* first_runs : effectue un *rollback* partiel (reprise possible à partir de l'erreur)

* options [ folder | max ]
  * folder : le nom du dossier racine
  * max : fixe une limite pour chaque partie du first_run ( 50 enregistrements pour chaque )

```cmd
cd /../../ekylibre
rake first_run folder=gaecjoulin max=50
```

**Validation**
À la fin de la commande, vous devez lancer votre serveur puis accéder à l'URL http://localhost:3000.
***

## Lancement en mode SaaS / mode de test hébergé

Vous devez compresser votre dossier avec un outil comme [7-zip](http://www.7-zip.org/) par exemple et le transmettre par mail à l'adresse suivante: first-run@ekylibre.org.

***
Retour au [[sommaire|First run n1]].

**Validation**
Vos données seront vérifiées en vue de l'import. Un fois importées, nous vous enverrons un lien pour accéder à votre application avec vos données.
***