# Fonctionnement

De base, l'api utilise la base de donnée **sicen** pour fonctionner. Les schémas, suivant, sont utilsés par l'api:

| Schéma     | Table              | Description                      |
|------------|--------------------|----------------------------------|
| inpn       | taxref_v8          | Données sur les taxons           |
| saisie     | saisie_observation | Données sur les observations		 |
| export     | grille_10km        | Grille 10km											 |
| ign_geofla | commune            | Limite des communes							 |

Les requêtes sont déclarées dans le fichier `ebean-orm.xml` dans le répertoire `conf/META-INF/`. La structure
du xml est la suivante:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<entity-mappings>
    <entity class="models.MonModel">
    	<raw-sql name="nom_de_la_requete">
    		 <columnMapping column="une_colonne_de_la_requete" property="propriete_du_model" />
    		<query>
					// ici la requête SQL
				</query>
			</raw-sql>
    	<raw-sql name="nom_de_la_requete">
				...
			</raw-sql>
		</entity>
		...
</entity-mappings>
```

>En fait, les modèles sont utilisés pour contenir le résultat d'une requête. Ce système permet de convertir
direct une classe Java (un modèle) en JSON.

## Les urls disponibles

Pour le moment, voici un listing des uris que gère l'api:

| Uri																 | Description													 |
|------------------------------------|---------------------------------------|
| /apiv1/taxon/:cdnom/informations   | Informations sur le taxon						 |
| /apiv1/taxon/:cdnom/geojson			   | Geojson du taxon (suivant une emprise)|
| /apiv1/taxon/:cdnom/parents			   | Parents du taxon											 |
| /apiv1/taxon/:cdnom/brothers			 | Fréres du taxon											 |
| /apiv1/taxon/:cdnom/first_child_obs| Premiers fils du taxon								 |

Les routes sont définies dans le fichier de configuration du même nom dans le répertoire `conf/`

## Cheminement d'une requête

Soit la route:

`GET /apiv1/taxon/:id/informations	controllers.TaxonController.showInformations(id: Long)`

Lorsque l'on exécute l'url: `http://..../apiv1/taxon/185290/informations`. La méthode du controllers
**TaxonController** est exécuté avec le paramètre _id_. À partir de là, on peut directement faire les
traitements ici. Toutefois l'exécution des requêtes est laissé à une autre classe en l'occurence
**TaxonManager**. La méthode du controller est donc consice:

```java
public static Promise<Result> showInformations(Long id)
{
	return TaxonManager.showInformations(id);
}
```

Voici à présent le code de la méthode _showInformations_ de la classe **TaxonManager**:

```java
public static Promise<Result> showInformations(Long id)
{
InformationsModel res = Ebean.createNamedQuery(InformationsModel.class, "show")
		.setParameter("id", Long.toString(id))
		.findUnique();

return createResponse(res, "L'identifiant "+id+" n'existe pas pour cette ressource");
}
```

Le principe est simple. On demande d'exécuter la requête via l'orm **Ebean**. La méthode
_createNamedQuery_ permet de spécifier:

* un modèle: celui qui va contenir le résultat de la requête
* le nom de la requête: Le second paramètre correspond au nom de la requête définie dans
le fichier `ebean-orm.xml` pour le modèle demandé en premier paramètre.

