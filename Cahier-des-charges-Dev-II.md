# Cahier des charges

## 1. Présentation du client

Madame Durant est une développeuse d’application web Full Stack en freelance depuis + de 10 ans. Elle travaille avec des petites entreprises.

Mme Durant développe non seulement des sites web pour ses clients, mais assure aussi leur mise en production et leur maintenance.


## 2. Présentation du projet
Mme Durant passe beaucoup de temps dans la partie de maintenance, car chaque site est sur un hébergeur différent.
Le projet serait d’avoir un Dashboard réunissant les différents sites et avoir un aperçu de leur état. Avec des indicateurs de performance tels que : le temps chargement d’une page, les problèmes sur le serveur, …

Mme Durant voudrait avoir un outil pour réaliser toutes ces étapes depuis une seule et même interface.


## 3. Objectif du client

L’objectif du client au travers de ce projet est d’automatiser et faciliter le processus de monitoring afin de gagner du temps.


## 4. Intervenants

La cliente, Mme Durant.

Le prestataire, les étudiants de la haute école EPHEC-TI à Louvain-La-Neuve.


## 5. Cible / Utilisateurs

Le produit est destiné à l’usage exclusif de Mme Durant. Elle sera donc la seule et l’unique utilisatrice de la solution développée.


## 6. Demandes fonctionnelles

* L’utilisateur doit pouvoir spécifier la liste des sites à surveiller et pouvoir modifier cette liste.

* L’application doit pouvoir prendre en charge les différents types d’hébergement (Serveurs dédiés, VPS et autres hébergements de type Cloud).

* Chaque site doit être testé selon différentes méthodes : 

* Ping : Test de la joignabilité IP (KO = serveur Down), Test des performances

* DNS : Il est possible d’obtenir l’adresse IP du site via le DNS
* Web : Le site répond en HTTP par une page HTML, Les performances du site sont OK (stabilité dans le temps)
* Pour chaque test, il est possible de définir la fréquence de monitoring.
* Les sites sont testés soit manuellement, soit automatiquement selon la fréquence définie pour chaque test.
* L’utilisateur doit pouvoir voir d’un coup d’œil l’état de l’ensemble des sites (UP/DOWN/SLOW)
* L’utilisateur doit pouvoir examiner un site en particulier et retrouver l’historique des tests effectués (quels ports sont ouverts sur le serveur, le temps d’accès et de chargement de la page).
* Avoir des notifications si un site rencontre un problème afin d’avoir une réactivité plus accrue.


## 7.	Contraintes

Le client souhaite que le développement de l’application soit effectué en Python, puisque c’est le langage avec lequel il se sent le plus à l’aise, et qu’il souhaite être en mesure de maintenir l’application une fois mise en production.
Le code source doit être particulièrement conçu avec soin et avec une documentation adéquate.


## 8.	Charte graphique / ergonomie

Mme Durant souhaite une interface graphique afin de facilement visualiser les différents sites sur lesquels elle travaille. 

Elle souhaite également en + du Dashboard, avoir un outil en ligne de commande afin de pouvoir investiguer sur un site en particulier. 
 

## 9.	Enveloppe budgétaire

Le tarif horaire est de 20€/h.
L'estimation du temps de développement du projet est d'environ 2 à 3 mois.


## 10.	Planification

Des réunions sont planifiés toutes les 2 semaines avec Mme Durant.
