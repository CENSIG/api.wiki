# Pré requis

### Installer Docker

> Assurez-vous que votre machine dispose d'un système d'exploitation 64 bit (uname -m)

Afin de faciliter les tests et dans une optique d'harmonisation des environnements de développement, il est important d'avoir **Docker** installé. Si ce n'est pas le cas, référez-vous au [guide d'installation](https://docs.docker.com/installation/#installation)

### Récupérer l'image

Une fois l'installation terminé, récupérez l'image contenant les programmes nécessaires à l'exécution de l'api. Pour cela, exécutez dans un terminal:

`sudo docker pull sicenlr/rest-api`

### Cloner le dépôt

Clonez le dépôt **CENSIG/api**

`git clone https://github.com/CENSIG/api.git`

Créez le fichier `database.conf` dans le dossier `conf/`, et ajoutez les lignes suivantes:

```bash
db.default.driver=org.postgresql.Driver
db.default.url="jdbc:postgresql://IP:PORT/sicen"
db.default.user="USERNAME"
db.default.password="PASSWORD"
db.default.logStatements=true
```

Remplacez les constantes (**IP**, **PORT**, **USERNAME**, **PASSWORD**) par vos informations.

***

## Fonctionnement

De base, l'api utilise la base de donnée **sicen** pour fonctionner. Cette dernière possède les schémas suivant:

| Schéma     | Table              | Description                      |
|------------|--------------------|----------------------------------|
| inpn       | taxref_v8          | Données sur les taxons           |
| saisie     | saisie_observation |             |
| export     | grille_10km        |             |
| ign_geofla | commune            |             |

# Création du container

Un container Docker est une sorte d'instance d'une image. Pour créer le container de l'api, ouvrez un terminal et exécutez:

`sudo docker run --name api -it -p 9000:9000 -v /chemin/absolu/vers/repertoire/api:/api sicenlr/rest-api:latest activator run`

* **docker run**: Il s'agit de la commande pour créer et exécuter un container
* **--name**: Le nom (alias) donné au container
* **-it**: Il s'agit des options **-i** (interactive) et **-t** (tty). Cela permet d'obtenir dans la sortie standard du terminal les messages du container.
* **-p 9000:9000**: Il s'agit du port utilisé par la machine hôte et du port écouté par le container.
* **-v /chemin/absolu/vers/repertoire/api:/api**: Cette commande permet de monter un volume au sein du container. On indique d'abord le chemin absolu vers le répertoire que l'on souhaite monter (qui se trouve sur la machine hôte). Le contenu du répertoire sera monté dans le répertoire **/api** du container.
* **sicenlr/rest-api:latest**: Le nom de l'image a utiliser pour créer le container.

Le dernier paramètre est un peu particulier. En fait, il s'agit d'une commande que le container va exécuter dés sa création et à chaque fois qu'il sera démarré. Dans le cas de l'api, le dernier paramètre (**activator run**) correspond au programme qui va charger les dépendances de l'api et la démarrer.

À partir de là, **activator** se charge de télécharger les dépendences du projet (cela peut prende un certain temps). À la fin, vous devriez avoir le message suivant:

`[info] play - Listening for HTTP on /0:0:0:0:0:0:0:0:9000`

Cela signifie que le serveur est démarré et qu'il attend les requêtes.





