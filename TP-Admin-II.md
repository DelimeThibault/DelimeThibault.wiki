# TP Admin II

## TP1

### Prompt pour interagir avec un container
`docker exec -it <nom-du-container-déjà-lancé> /bin/bash`  

ou  

`docker run -it <nom-du-container-à-lancé> /bin/bash`  


### Pour créer une image sur base d'un Dockerfile
`docker build -t mon-apache-perso .` et mettre le Dockerfile dans le répertoire spécifié à la fin (courant ici)

### Créer et démarrer un nouveau container sur des ports spécifique

`docker run -d -p 80:80 -p 8080:8080 --name <nom-premier-container> <nom-deuxième-container>`

### Exercices récapitulatifs

**4.1 Démarrer un serveur Web Apache**

* Dans le Dockerfile :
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

* Dans le custom-httpd.conf
```md
# custom-httpd.conf

Listen 8080

<VirtualHost *:8080>
	ServerName monsite8080.com
	DocumentRoot /usr/local/apache2/htdocs/8080
	DirectoryIndex index_8080.html
</VirtualHost>
```

* Créer 2 fichier html (`index.html et index_8080.html`)

* Commande à lancer :  

`docker pull httpd`  
`docker build -t mon-apache-perso .`  
`docker run -d -p 80:80 -p 8080:8080 --name mon-apache-perso mon-apache-perso`

**4.2 Lancer un résolveur Bind dans un container Docker**

`docker pull ubuntu/bind9`  
`docker run -d -p 53:53/tcp -p 53:53/udp --name bind-container ubuntu/bind9`

**4.3 Container avec script Python**  

`docker pull python:3.9-slim`

Dans le fichier Dockerfile :  

```Dockerfile
# Utilisez une image Python comme image de base
FROM python:3.9-slim

# Copiez votre script Python dans le conteneur
COPY script.py /usr/src/app/script.py

# Exécutez votre script Python au démarrage du conteneur
CMD ["python", "/usr/src/app/script.py"]
```

Dans le fichier script.py :

```py
from datetime import datetime

# Obtenir l'heure actuelle
now = datetime.now()

# Afficher l'heure sur stdout
print(f"Nous sommes le {now.date()} à {now.time()}")
```

`docker build -t heure-container .`  
`docker run heure-container`
