## Lister le contenu

### Lister les containers en cours d'exécution

* `docker ps`

### Lister tous les containers (y compris ceux qui sont arrêtés)

* `docker ps -a`

### Lister les images téléchargées

* `docker images`

### Afficher les logs d'un container

* `docker logs <container_id>`

### Exécuter une commande dans un container en cours d'exécution

* `docker exec -it <container_id> <command>`

### Accéder à un shell dans un container

* `docker exec -it <container_id> /bin/bash`

---

## Containers

### Démarrer un container

* `docker start <container_id>`

### Arrêter un container

* `docker stop <container_id>`

### Supprimer un container

* `docker rm <container_id>

---

## Images

### Démarrer un container à partir d'une image

* `docker run <image_name>`

### Supprimer une image

* `docker rmi <image_name>`

---

## Volumes

### Créer un volume

* `docker volume create <volume_name>`

### Supprimer un volume

* `docker volume rm <volume_name>`