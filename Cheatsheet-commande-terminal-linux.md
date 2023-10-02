# Cheatsheet commande terminal linux 
* `chmod` : modifier les permissions d'un fichier ou d'un répertoire.
* `su` : permettre à un utilisateur de se connecter à un compte d'utilisateur différent sans se déconnecter de sa session actuelle.
* `umask` : permettre de donner les valeurs numériques des permissions exprimées de manière alphabétique (ex : `umask 666` => rw-rw-rw-).
* `systemd` : pour lister les services actifs : `systemctl list-units --type service`.
* `mv` : déplacer : `mv /home/malekalmorte/fichier.txt /tmp/`.
* `mv` : renommer (toto en tutu) : `mv toto totu`.
* `cd -` : nous ramène au répertoire précédemment visité.
* `pwd` : permet de voir dans quel répertoire on se trouve.
* `cat` : permet d'afficher le contenu d'un ou plusieurs fichiers (texte).
* `grep` : permet de rechercher un mot dans un fichier (`grep "le mot" fichier.txt`).
* `tail` : permet d'afficher les x dernières lignes d'un fichier.
* `ps` : permet d'afficher les processus actifs sur le système.


***

* Les fichiers de **configuration des services** se trouve dans `/etc`.
* Les fichiers des **utilisateurs** se trouve dans `/home`.
* Les fichiers spéciaux relatifs aux **périphériques** se trouve dans `/dev`.
* Les fichiers de log du système se trouvent dans `/var/log/messages`.

***

* Valeurs numériques des permissions exprimés alphabétiquement : `r vaut 4, w vaut 2, x vaut 1`.

