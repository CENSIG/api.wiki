# Pré requis

### Installer Docker

> Assurez-vous que votre machine dispose d'un système d'exploitation 64 bit (uname -m)

Afin de faciliter les tests et dans une optique d'harmonisation des environnements de développement, il est important d'avoir **Docker** installé. Si ce n'est pas le cas, référez-vous au [guide d'installation](https://docs.docker.com/installation/#installation)

### Récupérer l'image

Une fois l'installation terminée, récupérez l'image contenant les programmes nécessaires à l'exécution de l'api. Pour cela, exécutez dans un terminal:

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

Remplacez les constantes (**IP**, **PORT**, **USERNAME**, **PASSWORD**) par vos informations. Cependant,
si votre base de données (postgresql) est contenu dans un container alors veuillez ajouter les lignes suivantes
(de manière provisoire).

```bash
db.default.driver=org.postgresql.Driver
db.default.url="jdbc:postgresql://${?VARIABLE_ENV_IP}:${?VARIABLE_ENV_PORT}/sicen"
db.default.user="USERNAME"
db.default.password="PASSWORD"
db.default.logStatements=true
```

Les constantes **VARIABLE_ENV_IP** et **VARIABLE_ENV_PORT** sont, dans ce cas précis, des variables d'environnement du container docker.

> /!\ De base, l'api fonctionne avec la base de donnée **sicen**

***

## Fonctionnement

Pour plus d'explication sur le fonctionnement de l'api voir la page [fonctionnement](https://github.com/CENSIG/api/wiki/Fonctionnement).

# Création du container de l'API (mode développement)

Un container Docker est une sorte d'instance d'une image. 

## Ma base de données (PostgreSql) n'est pas dans un container Docker

Dans un premier temps, modifier l'accès à la base de donnée dans le fichier `database.conf`.
Supprimez **${?VARIABLE_ENV_IP}** et **${?VARIABLE_ENV_PORT}** par l'ip et le port de votre
base de donnée. Renseignez également l'utilisateur et le mot de passe.
Pour créer le container de l'api, ouvrez un terminal et exécutez:

`sudo docker run --name api -it -p 9000:9000 -v /chemin/absolu/vers/repertoire/api:/api sicenlr/rest-api:latest activator run`

## Ma base de données (PostgreSql) est dans un container Docker

### Je veux voir les variables d'environnement de mon container

Le but est de lié le container postgres avec le futur container de l'api. Avant cela, on va récupérer le nom des variables d'environnement
exposées par le container postgres sur le container de l'api. Tapez la commande suivante:

`sudo docker run --rm --link le_nom_de_votre_container:alias_de_votre_container sicenlr/rest-api env`

Par exemple, si je tape la commande:

`sudo docker run --rm --link db:db sicenlr/rest-api env`

J'obtiens le résultat suivant:

```bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/activator
HOSTNAME=bffa968ef665
DB_PORT=tcp://172.17.0.2:5432
DB_PORT_5432_TCP=tcp://172.17.0.2:5432
DB_PORT_5432_TCP_ADDR=172.17.0.2
DB_PORT_5432_TCP_PORT=5432
DB_PORT_5432_TCP_PROTO=tcp
DB_NAME=/mad_kirch/db
JAVA_VERSION=7u75
JAVA_DEBIAN_VERSION=7u75-2.5.4-2
HOME=/root
```
> Notez bien que l'alias que vous donnez au container lié et utilisé en préfixe de certaines variables d'environnements. Ici `db` devient `DB`.

Ouvrez le fichier `database.conf` et remplacez:

* **VARIABLE_ENV_IP** par **DB_PORT_5432_TCP_ADDR**
* **VARIABLE_ENV_PORT** par **DB_PORT_5432_TCP_PORT**

### Je connaît les variables d'environnement de mon container.

Remplacez dans le fichier `database.conf` les constantes **VARIABLE_ENV_IP** et **VARIABLE_ENV_PORT** par les
variables d'environnement de votre container.

Assurez-vous d'avoir un container (de l'image qui contient PostgreSql) démarré sur votre ordinateur puis tapez la commande:

```bash
sudo docker run --name api --link le_nom_de_votre_container:alias_de_votre_container -it -p 9000:9000 -v /chemin/absolu/vers/repertoire/api:/api sicenlr/rest-api:latest activator run
```

* **docker run**: Il s'agit de la commande pour créer et exécuter un container
* **--name**: Le nom (alias) donné au container
* **--link**: Ici, on crée un lien entre le container de l'api et celui de la base de donnée (si votre base est dans un container). Cette commande prend un paramètre de la forme **<nom_du_container>:<alias>**. Le **nom_du_container** est le nom que vous avez donné au container qui contient PostgreSql. L'alias sera utilisé pour certaines variable d'environnement.
* **-it**: Il s'agit des options **-i** (interactive) et **-t** (tty). Cela permet d'obtenir dans la sortie standard du terminal les messages du container.
* **-p 9000:9000**: Il s'agit du port utilisé par la machine hôte et du port écouté par le container.
* **-v /chemin/absolu/vers/repertoire/api:/api**: Cette commande permet de monter un volume au sein du container. On indique d'abord le chemin absolu vers le répertoire que l'on souhaite monter (qui se trouve sur la machine hôte). Le contenu du répertoire sera monté dans le répertoire **/api** du container.
* **sicenlr/rest-api:latest**: Le nom de l'image a utiliser pour créer le container.

Le dernier paramètre est un peu particulier. En fait, il s'agit d'une commande que le container va exécuter dés sa création et à chaque fois qu'il sera démarré. Dans le cas de l'api, le dernier paramètre (**activator run**) correspond au programme qui va charger les dépendances de l'api et la démarrer.

À partir de là, **activator** se charge de télécharger les dépendences du projet (cela peut prende un certain temps). À la fin, vous devriez avoir le message suivant:

`[info] play - Listening for HTTP on /0:0:0:0:0:0:0:0:9000`

Cela signifie que le serveur est démarré et qu'il attend les requêtes.

> Attention, l'api est en mode **développement**.

# Création du container de l'API (mode production)

## Ma base de données (PostgreSql) n'est pas dans un container Docker

Dans un premier temps, modifier l'accès à la base de donnée dans le fichier `database.conf`.
Supprimez **${?VARIABLE_ENV_IP}** et ${?VARIABLE_ENV_PORT} par l'ip et le port de votre
base de donnée. Renseignez également l'utilisateur et le mot de passe.

## Ma base de données (PostgreSql) est dans un container Docker

### Je veux voir les variables d'environnement de mon container

Pour cette partie, vous pouvez utiliser la procédure du mode [développement](#ma-base-de-donnees-(postgresql)-est-dans-un-container-docker).

### Je connaît les variables d'environnement de mon container.

Remplacez dans le fichier `database.conf` les constantes **VARIABLE_ENV_IP** et **VARIABLE_ENV_PORT** par les
variables d'environnement de votre container.

## Création du snapchot

Le snapshot est, en fait, une archive qui contient une version compilé du programme (de l'api). Pour créer, le snapshot, tapez la commande suivante (en changeant le chemin vers les sources):

```bash
sudo docker run --rm -v /chemin/vers/dossier/api:/api sicenlr/rest-api activator dist
```

Une fois la compilation terminé, le programme a crée l'archive dans le répertoire `target/universal/`.
Déplacez cette archive, par exemple dans le répertoire où se situe le dossier `api/`, puis dézippez l'archive
et renommez le dossier `api-dist`.

## Création du container de production

## Ma base de données (PostgreSql) n'est pas dans un container Docker

Tapez la commande (en changeant le chemin vers les sources):

```bash
sudo docker run --name api_prod -d -p 9000:9000 -v /chemin/vers/dossier/api-dist:/api sicenlr/rest-api ./bin/app -Dconfig.resource=prod.conf
```

## Ma base de données (PostgreSql) est dans un container Docker

> Assurez-vous que votre container de base de donnée soit actif

Il faut donc lié la base de donnée et le container de l'api. Tapez la commande (en changeant
le chemin vers les sources et le nom du container qui contient la base de donnée):

```bash
sudo docker run --name api_prod --link <nom-du-container-bdd>:<alias> -d -p 9000:9000 -v /chemin/vers/dossier/api-dist:/api ./bin/app -Dconfig.resource=prod.conf
```

L'api démarre grâce à l'exécution de la commande: `./bin/app -Dconfig.resource=prod.conf`
L'exécutable `./bin/app` est un simple fichier `bash` qui exécute l'application. Le paramètre
`-Dconfig.resource` permet de spécifier un fichier de configuration qui sera utilisé par l'application.







