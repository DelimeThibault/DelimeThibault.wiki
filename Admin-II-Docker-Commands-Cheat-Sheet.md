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

### Démarrer un container à partir d'une image

* `docker run <image_name>`

### Lister les images téléchargées

* `docker images`

### Supprimer une image

* `docker rmi <image_name>`

---

## Volumes

### Créer un volume

* `docker volume create <volume_name>`

### Supprimer un volume

* `docker volume rm <volume_name>`