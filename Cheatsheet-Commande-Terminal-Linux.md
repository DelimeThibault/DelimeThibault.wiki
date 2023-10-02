# Cheatsheet commande terminal linux 
## Les commandes pour naviguer et interagir avec le Shell Linux

* `cat` : permet d'afficher le contenu d'un ou plusieurs fichiers (texte).
* `cd -` : nous ramène au répertoire précédemment visité.
* `grep` : permet de rechercher un mot dans un fichier (`grep "le mot" fichier.txt`).
* `ls` : permet de lister les différents éléments présent dans le répertoire.
* `mkdir`: permet de créer un dossier.
* `mv` : déplacer un fichier/dossier : `mv /home/malekalmorte/fichier.txt /tmp/`.
* `mv` : renommer un fichier/dossier (ex : toto en tutu) : `mv toto totu`.
* `pwd` : permet de voir dans quel répertoire on se trouve.
* `su` : permettre à un utilisateur de se connecter à un compte d'utilisateur différent sans se déconnecter de sa session actuelle.
* `systemd` : pour lister les services actifs : `systemctl list-units --type service`.
* `tail` : permet d'afficher les x dernières lignes d'un fichier.
* `touch`: permet de créer un fichier.

## Les permissions et propriétaire de fichiers

* `adduser`: permet de créer un nouvel utilisateur.
* `chown` : permet de changer le propriétaire d'un fichier ou répertoire.
* `chgrp ` : permet de changer le groupe propriétaire d'un fichier ou répertoire.
* `chmod` : modifier les permissions d'un fichier ou d'un répertoire.
* `umask` : donner la valeur alphabétique de permissions exprimées de manière numérique (ex : rw-rw-rw- => 666).
* Valeurs numériques des permissions exprimés alphabétiquement : `r vaut 4, w vaut 2, x vaut 1`.

## Les commandes pour les processus

* `kill` : permet d'envoyer des signaux à des processus en cours d'exécution.
* `ps` : permet d'afficher les processus actifs sur le système.

## L'installation de programmes

* `apt update` : permet de mettre à jour la liste des paquets.
* `dpkg --list` : lister les programmes installés (pour Ubuntu).

## Les utilitaires réseau

* `arp` : (couche 2) permet de faire correspondre une adresse IP à l'adresse physique (MAC) d'un périphérique sur le réseau local.
* `ip addr` : pour afficher les informations sur les interfaces réseau (affiche les adresses IP, les masques de sous-réseau, les informations sur l'état des interfaces réseaux,... ).
* `ping` : (couche 3) permet de tester la connectivité réseau entre un ordinateur et un autre ordinateur distant ou serveur distant. Ainsi que la latence.
* `netstat` : permet d'afficher diverses informations sur les connexions réseau, les tables de routage, les interfaces réseau en cours d'utilisation, les statistiques réseau.
* `route` : (couche 3) permet d'afficher ou manipuler la table de routage sur un système.
* `traceroute` : (couche 3) est un outil de diagnostic réseau utilisé pour suivre le chemin qu'un paquet de données prend à travers un réseau pour atteindre sa destination.

## La localisation des fichiers

* Les fichiers de **configuration des services** se trouve dans `/etc`.
* Les fichiers des **utilisateurs** se trouve dans `/home`.
* Les fichiers spéciaux relatifs aux **périphériques** se trouve dans `/dev`.
* Les fichiers de log du système se trouvent dans `/var/log/messages`.

## Gestion des services

* `sudo systemctl start ssh` : permet de démarrer le service SSH.
* `systemctl list-units --type=service` : permet de lister les services démarrés sur la machine.
* `systemctl list-units --type=service --all | grep graphical` : permet d'afficher les services démarrés dans le target graphical.

