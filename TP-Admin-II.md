# TP1

## Prompt pour interagir avec un container
`docker exec -it <nom-du-container-déjà-lancé> /bin/bash`  

ou  

`docker run -it <nom-du-container-à-lancé> /bin/bash`  


## Pour créer une image sur base d'un Dockerfile
`docker build -t mon-apache-perso .` et mettre le Dockerfile dans le répertoire spécifié à la fin (courant ici)

## Créer et démarrer un nouveau container sur des ports spécifique

`docker run -d -p 80:80 -p 8080:8080 --name <nom-premier-container> <nom-deuxième-container>`

## Exercices récapitulatifs

## 4.1 Démarrer un serveur Web Apache

### Dans le Dockerfile :
```Dockerfile
FROM httpd:latest

# Copier la configuration Apache sur le ports 8080
COPY ./custom-httpd.conf /usr/local/apache2/conf/custom-httpd.conf

# Activer le virtualhost sur le port 8080
RUN echo "Include /usr/local/apache2/conf/custom-httpd.conf" >> /usr/local/apache2/conf/httpd.conf

# Créer le répertoire DocumentRoot pour le virtualhost sur le port 8080
RUN mkdir -p /usr/local/apache2/htdocs/8080

# Copier les pages d'accueil personnalisées
COPY index.html /usr/local/apache2/htdocs/index.html
COPY index_8080.html /usr/local/apache2/htdocs/8080/index_8080.html
```

### Dans le custom-httpd.conf
```md
# custom-httpd.conf

Listen 8080

<VirtualHost *:8080>
	ServerName monsite8080.com
	DocumentRoot /usr/local/apache2/htdocs/8080
	DirectoryIndex index_8080.html
</VirtualHost>
```

### Créer 2 fichier html (`index.html et index_8080.html`)

### Commande à lancer :  

`docker pull httpd`  
`docker build -t mon-apache-perso .`  
`docker run -d -p 80:80 -p 8080:8080 --name mon-apache-perso mon-apache-perso`

## 4.2 Lancer un résolveur Bind dans un container Docker

`docker pull ubuntu/bind9`  
`docker run -d -p 53:53/tcp -p 53:53/udp --name bind-container ubuntu/bind9`

## 4.3 Container avec script Python  

`docker pull python:3.9-slim`

### Dans le fichier Dockerfile :  

```Dockerfile
# Utilisez une image Python comme image de base
FROM python:3.9-slim

# Copiez votre script Python dans le conteneur
COPY script.py /usr/src/app/script.py

# Exécutez votre script Python au démarrage du conteneur
CMD ["python", "/usr/src/app/script.py"]
```

### Dans le fichier script.py :

```py
from datetime import datetime

# Obtenir l'heure actuelle
now = datetime.now()

# Afficher l'heure sur stdout
print(f"Nous sommes le {now.date()} à {now.time()}")
```

`docker build -t heure-container .`  
`docker run heure-container`

# TP2

## 1.1 Bind Mount (pour le partage de données avec l’hôte)

Créer un répertoire `html` avec un fichier `index.html` à l'intérieur

### Pour lancer en mode Bind Mount

`docker run  -it -p 80:80 --name web --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ custom-nginx`

### Modifier un fichier dans le répertoire modifiera aussi dans le container

**Note** : si vous utilisez les Bind Mount pour éditer des fichiers de configuration, n’oubliez pas qu’il faut redémarrer le service correspondant pour que la modification de config soit prise en compte.

## 1.2 Volume Docker

Un Volume Docker est un répertoire de l’hôte placé sous contrôle de Docker. Il n’est pas destiné à être atteint depuis l’hôte lui-même, mais uniquement depuis un ou plusieurs containers.

### Pour créer le volume

`docker run  -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx`

### Pour vérifier si le volume a bien été créé

`docker volume inspect mon-volume`

### Modifier le site html dans /usr/share/nginx/html/index.html

### Vérifier si la modification est faite sur un autre container (sur le port 81)

`docker run  -p 81:80 --name web-volume1-2 --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx`

## **2. Les réseaux Docker**

## 2.1 Réseau par défaut

### Pour voir les interfaces réseau et adresses IP de chaque container

* `docker inspect` depuis l'hôte  
* `ip addr` depuis le container lui-même
**Note** dans ce dernier cas : Si la commande ip addr n’est pas disponible, installez le package iproute2.
Les containers peuvent-ils se joindre via ping ? **OUI**
Les containers ont-ils accès à Internet ? **OUI**

Par défaut, les containers appartiennent tous au réseau par défaut appelé bridge. Ce réseau par défaut est, comme son nom l’indique, de type “bridge”. Ils peuvent donc communiquer directement les uns avec les autres, ce qui n’est pas toujours souhaitable.

## 2.2 Réseau définis par l'utilisateur

### Créer un nouveau réseau `my-net`  

* `docker network create my-net`

### Pour vérifier si le réseau est créé  

* `docker network ls`

### Pour vérifier le subnet IP qui a été attribué
* `docker network inspect my-net`

### Pour démarrer un container et l'associer à ce réseau
* `docker run --net=my-net --name=web-my-net custom-nginx`

Ce nouveau container peut-il contacter les deux précédents ? **NON**  
A-t-il accès à Internet ? **OUI**  
Deux containers du même réseau peuvent se contacter ? **OUI**

**Note** dans les réseaux définis par l’utilisateur (et contrairement au réseau par défaut), une résolution DNS est assurée par Docker.  
On peut faire un ping sur base du nom du container : `ping web-my-net`  

**Note** Il est possible de définir vous-même les adressages IP des réseaux Docker, lors de leur création :  
* `docker network create --subnet=10.10.10.0/24 custom-network`.  
De même, il est possible d’assigner une adresse IP spécifique à un container lors de sa création, avec l’option “ip” :  
* `docker run --net my-net --name web-my-net --ip "10.10.10.10" custom-nginx`

## **3. Docker-compose**

Un fichier docker-compose permet de réunir dans un fichier unique tous les paramètres d'une infrastructure Docker comportant plusieurs objets : containers, volumes, réseaux, ...

Voici un exemple de fichier docker-compose.yaml qui regroupe l’ensemble des opérations effectuées dans le début de ce TP : deux containers web sont connectés à un subnet dédiés, et partagent un même volume. Chacun d’eux a un port publié sur l’hôte.

```yml
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx  
    ports:
      - 80:80    
    networks:
      - my-net  
    volumes: 
      - web-volume:/usr/share/nginx/html/
  web2: 
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net: 
    driver: bridge 
    ipam: 
      config: 
        - subnet: 10.0.1.0/24
```

### Pour créer et démarrer les conteneurs, les réseaux et les volumes définis dans le fichier docker-compose.yaml :  
* `docker-compose up`

### Modifier la page `index.html` partagée : `/usr/share/nginx/html` et modifier le fichier index.html.  
La modification se fait pour les 2 fichiers.

### Pour trouver l'adresse IP des containers :
* `docker inspect tp2-web1-1 | grep IPAddress`
* dans le container : `ip addr`  

### Pour tester :  
* `ping <addr-ip>` ou `ping tp2-web1-1`

## **4. Exercices récapitulatifs**

## 4.1 Mise en application simple

```yaml
version: "3"
name: tp2-4
services:
  containerA:
    image: <image_A>
    networks:
      - reseau1
    volumes:
      - volume1:/app
      - /chemin/vers/repertoire_partage_sur_hote:/src

  containerB:
    image: <image_B>
    networks:
      - reseau1
      - reseau2
    volumes:
      - volume1:/app1
      - volume2:/app2

  containerC:
    image: <image_C>
    networks:
      - reseau2
    volumes:
      - volume2:/app

networks:
  reseau1:
    driver: bridge
  reseau2:
    driver: bridge

volumes:
  volume1:
  volume2:

```

## **4.3 Exemple du tutoriel Docker**

