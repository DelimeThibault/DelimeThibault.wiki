## Containers

### Démarrer un container

* `docker start <container_id> (ou son nom)`

### Démarrer un container à partir d'une image

* `docker run <image_name>`

`-d` Permet de récupérer le prompt de la console

`--name` Permet d'assigner un nom au container 

* **Exemple** : `docker run -d --name nom-container <nom_image>`

### Afficher les infos sur un container

* `docker inspect <container_id> (ou son nom)`

### Afficher les logs d'un container

* `docker logs <container_id> (ou son nom)`

### Lister les containers en cours d'exécution

* `docker ps`

### Lister tous les containers (y compris ceux qui sont arrêtés)

* `docker ps -a`

### Exécuter une commande dans un container en cours d'exécution

* `docker exec -it <container_id> <command>`

### Accéder à un shell dans un container

* `docker exec -it <container_id> /bin/bash`

### Arrêter un container

* `docker stop <container_id> (ou son nom)`

### Supprimer un container

* `docker rm <container_id> (ou son nom)`

---

## Publication de ports

* `docker run -d -p <host port>:<container port> <container>`

Exemple :  

* `docker run -d -p 80:80 --name web nginx`

Notre service sera accessible sur l’adresse IP de l’hôte, via le port 3000 (http://<host IP>:3000/). L’adresse locale de l’hôte et son port 3000, qui est donc redirigé vers l’adresse IP interne du container, sur le port 80.

--- 
## Images

### Pour construire une image à partir d'un Dockerfile

* `docker build -t <tag> <chemin du Dockerfile>

### Démarrer un container à partir d'une image

* `docker run <image_name>`

### Pour récupérer une image sur un repo distant

* `docker pull <image_name>`

### Pour partager une image

* `docker push <image_name>`

### Lister les images téléchargées

* `docker images`

### Supprimer une image

* `docker rmi <image_name>`

## Dockerfile

### Un fichier Dockerfile est un simple fichier texte listant des commandes. Les principales sont :
* FROM `<image>` : Indique l’image de base par dessus laquelle la nouvelle image sera construite.
* MAINTAINER `<nom>` : Documente le nom du responsable du fichier
* RUN `<commande>` : Indique une commande à exécuter dans la nouvelle couche à rajouter sur le système de fichiers.
* COPY `<src>` `<dst>` : Copie un fichier depuis l’hôte (au départ du répertoire source) vers la destination, à savoir le système de fichiers de l’image
* ENV `<key>` `<value>` : Définit une variable d’environnement pour l’image
* EXPOSE `<port>` : Indique que l’application qui tournera dans le container écoutera sur le port indiqué. Cette instruction ne modifie pas le comportement du container ni ne rend le port accessible de l’extérieur. Il s’agit juste d’une documentation de l’existence de cette ouverture de port pour le futur utilisateur de l’image.
* VOLUME `<point de montage>` : Indique un répertoire de montage pour un volume. Le nom du volume sera spécifié lors du lancement du container.
* CMD `[<commande>]` : Indique quelle commande exécuter au démarrage du container, si aucune commande n’a été indiquée dans le “docker run”
* ENTRYPOINT `[<commande>]` : Indique également la commande de démarrage du container. Contrairement à CMD, lorsque ENTRYPOINT est utilisé, lorsque ENTRYPOINT est utilisé, le dernier paramètre du ‘docker run’ ne va pas écraser la commande ENTRYPOINT mais y être concaténé.



---

## Volumes

### Créer un volume

* `docker volume create <vol-name>`

### Lister les volumes

* `docker volume ls`

### Inspecter un volume

* `docker volume inspect <vol-name>`

### Supprimer un volume

* `docker volume rm <volume_name>`

## Partage de données

### Bind Mounts
(Entre l'hôte et le container)

```dockerfile
docker run -d \
		--name web \
		--mount type=bind,source="$(pwd)"/src,target=/app nginx
```

### Volumes

```dockerfile
docker volume create db-vol

docker run -d \
           --name db \
           --mount source=db-vol,target=/var/lib/mysql \
           mysql:latest
```

## Communication réseau

* Les réseaux **bridge**, détaillés plus bas, dont le réseau par défaut
* Le réseau **“host”**, qui permet d’utiliser directement les fonctionnalités réseaux de l’hôte en supprimant l’isolation réseau.  Cette fonctionnalité est utilisée dans des cas exceptionnels, comme par exemple lorsque l’hôte n’héberge et ne sert que pour un seul container applicatif.  
* Le réseau **“none”**, qui sert à complètement désactiver le réseau sur un container
* Les réseaux **“overlay”**, qui sont permettent d’interconnecter des containers tournant sur des hôtes différents.  

```dockerfile
docker network ls  
docker network create <name>  
docker network inspect <name>  
docker network remove <name>  
docker network connect <network> <container>  
docker network disconnect <network> <container>
```

```dockerfile
docker volume create db-vol
docker network create net
docker run -d \
	   --name web \
	   -p 3000:80 \
	   --mount type=bind,source="$(pwd)"/src,target=/app \
	   --network=net
	   nginx
docker run -d \
	   --name db \
	   --mount source=db-vol,target=/var/lib/mysql \
	   --network=net \
	   mysql
```

## Docker-compose

Type de fichier en `.yml`

```yaml
version: "3" 
name: app-web-exemple 
services:
  web: 
    image: nginx 
    ports: 
      - 3000:80
    networks: 
      - net
    volumes: 
      - ./src:/app
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - net
    environment: 
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes: 
  db-data:
networks:
  net:
```

Pour lancer l'application :

`docker compose up -d` (-d pour ne pas avoir les logs)