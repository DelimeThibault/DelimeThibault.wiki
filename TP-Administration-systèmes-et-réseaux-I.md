# TP2 Découverte de Wireshark

## 5. Filtres

* **Affichez les message DNS véhiculés dans des datagrammes UDP** :
	```udp.port == 53```.


* 1. : **Affichez les trames envoyées par votre machine, sur base de sa ou ses adresses IP** :
	```ip.src == [adresse_IP]```.

* 2. : **Affichez les segments TCP dont le port destination est le port 80/http** :
        ```tcp.dstport == 80```.

* 3. : **Lancez un ping, puis affichez tous les paquets correspondant aux ICMP Echo Request** :
        ```icmp.type == 8```.  
Ce filtre se concentre sur les paquets ICMP de type 8, qui correspondent aux ICMP Echo Request.
	
* Ethernet II est dans la couche **Liaison de données** qui est la **deuxième couche** du modèle OSI.

# TP3 Découverte de TCP

## 2. Découverte de l'en-tête TCP

* 2. : **Sur combien de bits est-il encodé** ?
        ```[TCP segment Len: 1448]```

[TCP segment len: 1448] est une information utile pour comprendre la taille des données transportées dans un segment TCP, ce qui peut être essentiel pour l'analyse de la performance, la détection de problèmes et la compréhension de la communication réseau.

## 3. Questions sur l'en-tête TCP

* 1. : **Quelle est la longueur de l'en-tête TCP ? Cette taille peut-elle varier** ?
        ```[Header length : 32 bytes (8)```  
La longueur minimal est de 20 octets (160 bits). Cette longueur est fixe. Mais elle peut augmenter en fonction de la présence et de la longueur des options. Mais la plupart des en-têtes TCP ont une longeur de base de 20 octets (32bits).

* 2. : **Certains numéros de ports utilisés ont-ils un usage particulier** ?  
**Port 80 (HTTP)** : Le port 80 est réservé pour le trafic HTTP (Hypertext Transfer Protocol), qui est le protocole standard utilisé pour les sites web. Les serveurs web utilisent ce port pour recevoir des requêtes HTTP et renvoyer des pages web.  
**Port 443 (HTTPS)** : Le port 443 est réservé pour le trafic HTTPS (Hypertext Transfer Protocol Secure), qui est une version sécurisée d'HTTP utilisant le chiffrement SSL/TLS. Il est utilisé pour des transactions sécurisées sur le web, telles que les achats en ligne et l'accès à des comptes en ligne.  
**Port 25 (SMTP)** : Le port 25 est utilisé pour le protocole SMTP (Simple Mail Transfer Protocol), qui gère la transmission des courriers électroniques.  
**Port 21 (FTP)** : Le port 21 est réservé pour le protocole FTP (File Transfer Protocol), qui est utilisé pour le transfert de fichiers entre des serveurs et des clients.  
**Port 22 (SSH)** : Le port 22 est souvent utilisé pour le protocole SSH (Secure Shell), qui permet un accès sécurisé à distance à des serveurs pour des tâches d'administration.  
**Port 53 (DNS)** : Le port 53 est réservé pour le protocole DNS (Domain Name System), qui est utilisé pour la résolution des noms de domaine en adresses IP.  
**Port 67 et 68 (DHCP)** : Les ports 67 et 68 sont utilisés pour le protocole DHCP (Dynamic Host Configuration Protocol), qui attribue des adresses IP dynamiques aux clients sur un réseau.  

* 3. : **Il existe trois catégories de numéros de ports** :  
Ports bien connus (Well-Known Ports) :  
Plage de valeurs : 0 à 1023.  
Les ports bien connus sont réservés pour les services système et les protocoles largement utilisés. Ils sont normalement associés à des protocoles standard et des applications importantes, comme HTTP (port 80), FTP (port 21), SMTP (port 25), et d'autres. Ces numéros de ports sont normalisés et largement reconnus, ce qui permet une communication cohérente sur le réseau.  
Ports enregistrés (Registered Ports) :  
Plage de valeurs : 1024 à 49151.  
Les ports enregistrés sont utilisés par des applications et des protocoles spécifiques qui ne sont pas aussi largement reconnus que les ports bien connus. Ils sont attribués par l'IANA aux développeurs d'applications et aux entreprises pour garantir que les numéros de ports ne sont pas utilisés de manière conflictuelle. Les ports enregistrés sont couramment utilisés pour des services et des applications personnalisées.  
Ports dynamiques ou privés (Dynamic or Private Ports) :  
Plage de valeurs : 49152 à 65535.  
Les ports dynamiques ou privés sont destinés à des connexions temporaires et sont généralement attribués dynamiquement par le système d'exploitation pour les connexions sortantes. Ils ne sont pas attribués ou réservés pour des protocoles ou des applications 

