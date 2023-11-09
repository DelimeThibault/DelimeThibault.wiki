# TP2 Découverte de Wireshark

## 5. Filtres

### Affichez les message DNS véhiculés dans des datagrammes UDP :
```udp.port == 53```

### 1. Affichez les trames envoyées par votre machine, sur base de sa ou ses adresses IP :
```ip.src == [adresse_IP]```

### 2. Affichez les segments TCP dont le port destination est le port 80/http :
```tcp.dstport == 80```

### 3. Lancez un ping, puis affichez tous les paquets correspondant aux ICMP Echo Request :
```icmp.type == 8```  
Ce filtre se concentre sur les paquets ICMP de type 8, qui correspondent aux ICMP Echo Request.

***
	
Ethernet II est dans la couche **Liaison de données** qui est la **deuxième couche** du modèle OSI.

# TP3 Découverte de TCP

** TCP fait parti de la couche Transport du Modèle OSI (couche 4)

## 2. Découverte de l'en-tête TCP

### 2. Sur combien de bits est-il encodé ?
```[TCP segment Len: 1448]```

[TCP segment len: 1448] est une information utile pour comprendre la taille des données transportées dans un segment TCP, ce qui peut être essentiel pour l'analyse de la performance, la détection de problèmes et la compréhension de la communication réseau.

## 3. Questions sur l'en-tête TCP

### 1. Quelle est la longueur de l'en-tête TCP ? Cette taille peut-elle varier ?
```[Header length : 32 bytes (8)```  
La longueur minimal est de 20 octets (160 bits). Cette longueur est fixe. Mais elle peut augmenter en fonction de la présence et de la longueur des options. Mais la plupart des en-têtes TCP ont une longeur de base de 20 octets.

### 2. Certains numéros de ports utilisés ont-ils un usage particulier ?
* **Port 80 (HTTP)** : Le port 80 est réservé pour le trafic HTTP (Hypertext Transfer Protocol), qui est le protocole standard utilisé pour les sites web. Les serveurs web utilisent ce port pour recevoir des requêtes HTTP et renvoyer des pages web.  
* **Port 443 (HTTPS)** : Le port 443 est réservé pour le trafic HTTPS (Hypertext Transfer Protocol Secure), qui est une version sécurisée d'HTTP utilisant le chiffrement SSL/TLS. Il est utilisé pour des transactions sécurisées sur le web, telles que les achats en ligne et l'accès à des comptes en ligne.  
* **Port 25 (SMTP)** : Le port 25 est utilisé pour le protocole SMTP (Simple Mail Transfer Protocol), qui gère la transmission des courriers électroniques.  
* **Port 21 (FTP)** : Le port 21 est réservé pour le protocole FTP (File Transfer Protocol), qui est utilisé pour le transfert de fichiers entre des serveurs et des clients.  
* **Port 22 (SSH)** : Le port 22 est souvent utilisé pour le protocole SSH (Secure Shell), qui permet un accès sécurisé à distance à des serveurs pour des tâches d'administration.  
* **Port 53 (DNS)** : Le port 53 est réservé pour le protocole DNS (Domain Name System), qui est utilisé pour la résolution des noms de domaine en adresses IP.  
* **Port 67 et 68 (DHCP)** : Les ports 67 (serveur) et 68 (client) sont utilisés pour le protocole DHCP (Dynamic Host Configuration Protocol), qui attribue des adresses IP dynamiques aux clients sur un réseau.

### 3. Il existe trois catégories de numéros de ports :  
* **Ports bien connus (Well-Known Ports)** :  
Plage de valeurs : 0 à 1023.  
Les ports bien connus sont réservés pour les services système et les protocoles largement utilisés. Ils sont normalement associés à des protocoles standard et des applications importantes, comme HTTP (port 80), FTP (port 21), SMTP (port 25), et d'autres. Ces numéros de ports sont normalisés et largement reconnus, ce qui permet une communication cohérente sur le réseau.  
* **Ports enregistrés (Registered Ports)** :  
Plage de valeurs : 1024 à 49151.  
Les ports enregistrés sont utilisés par des applications et des protocoles spécifiques qui ne sont pas aussi largement reconnus que les ports bien connus. Ils sont attribués par l'IANA aux développeurs d'applications et aux entreprises pour garantir que les numéros de ports ne sont pas utilisés de manière conflictuelle. Les ports enregistrés sont couramment utilisés pour des services et des applications personnalisées.  
* **Ports dynamiques ou privés (Dynamic or Private Ports)** :  
Plage de valeurs : 49152 à 65535.  
Les ports dynamiques ou privés sont destinés à des connexions temporaires et sont généralement attribués dynamiquement par le système d'exploitation pour les connexions sortantes. Ils ne sont pas attribués ou réservés pour des protocoles ou des applications 

### 4. Que représente le numéro de séquence ? Comment est-il incrémenté entre deux segments d'une même connexion ?
Le numéro de séquence (Sequence Number) est un champ important dans l'en-tête TCP (Transmission Control Protocol) qui sert à identifier de manière unique chaque octet de données dans une connexion TCP. Il est utilisé pour garantir la fiabilité et l'ordonnancement correct des données lors de la transmission.  
Lorsqu'une connexion TCP est établie, chaque segment de données envoyé est accompagné d'un numéro de séquence. Le numéro de séquence initial est généralement choisi de manière aléatoire par l'expéditeur au début de la connexion. Ensuite, à chaque segment de données envoyé, le numéro de séquence est incrémenté pour refléter le nombre d'octets de données transmis depuis le début de la connexion. Cela garantit que chaque octet de données reçu peut être correctement ordonné à la réception.  
L'idée est d'attribuer un numéro de séquence unique à chaque octet de données transmis, ce qui permet de garantir l'intégrité et l'ordonnancement correct des données dans la connexion.

### 4. bis : En quoi consiste l'option "numéros de séquence relatifs" dans wireshark ?
Cela signifie que le premier numéro de séquence est fixé à zéro, et les numéros de séquence ultérieurs sont affichés en fonction de leur écart par rapport au premier numéro de séquence.  
En utilisant l'option "Numéros de séquence relatifs", il devient plus facile de suivre les différences de numéros de séquence entre les segments TCP, d'identifier d'éventuelles pertes de segments, et de comprendre comment les données sont ordonnancées au cours de la communication. Cela peut être particulièrement précieux pour l'analyse du trafic réseau dans des cas où l'ordre des données est crucial, comme dans le transfert de fichiers ou les communications en temps réel.

### 5. Que représente le champ "Acknowledgement Number" ?   
Le champ "Acknowledgment Number" (Numéro d'accusé de réception) permet de gérer la séquence correcte des données lors de la transmission, d'assurer que les données sont reçues dans le bon ordre et de garantir que des données sont retransmises si nécessaire en cas de perte ou d'erreurs. Il contribue ainsi à la fiabilité et à la robustesse des connexions TCP.  

### 5. bis : Quel est le lien avec le champ "Sequence number" (d'un autre segment à déterminer)** :  
Le champ "Sequence Number" indique l'ordre des données envoyées, tandis que le champ "Acknowledgment Number" indique l'ordre des données attendues.  

### 5. bis : Le flag ACK (du même segment) :  
Le flag "ACK" confirme ainsi la réception des données.  
Le flag "ACK" est essentiel pour la fiabilité du protocole TCP, car il permet de garantir que les données sont correctement reçues et ordonnancées dans la communication réseau. Il joue un rôle clé dans le contrôle de flux et la gestion des erreurs de transmission.

### 6. Quels sont les liens entre les champs WINDOW annoncés par chaque intervenant et le débit de la connexion TCP ?  
En résumé, la taille de la fenêtre annoncée par le récepteur dans un segment TCP affecte la vitesse à laquelle les données sont transmises dans la connexion. Un récepteur avec une fenêtre de réception plus grande permet un débit plus élevé, tandis qu'une fenêtre de réception plus petite limite le débit. Cela permet un contrôle de flux efficace pour éviter la surcharge du récepteur et pour optimiser l'utilisation de la bande passante disponible.  

### 7. Le champ WINDOW peut-il varier au cours d'une même connexion TCP ?

La taille de la fenêtre dans une connexion TCP est flexible et peut évoluer en fonction des besoins, des conditions du réseau et de la capacité du récepteur. Cette flexibilité permet d'optimiser la transmission des données et d'assurer un contrôle de flux efficace tout au long de la connexion TCP.

## 4. Le playload TCP

### 1. Sélectionnez quelques trames contenant du TCP, et pour chacune, voyez si vous pouvez tirer des conclusions : 

* **La taille du payload TCP** :  
TCP payload (1460 bytes)

* **La taille de l'en-tête TCP** :  
0101 .... = Header Length: 20 bytes (5)

* **La taille du segment TCP** :  
Data Length + Header Length = taille total du segment TCP  
=> [TCP Segment Len: 1448] ?

### 2. Sur base de vos captures, listez les types de contenus véhiculés dans vos connexions TCP. Pourquoi ces applications utilisent-elles TCP ?

* HTTP (port 80) / HTTPS (port 443) (web)
* SMTP (port 25) (Mail)
* FTP (port 21) (File)
* SSH (port 22)

### 3. Dans quel sens sont échangées les données lors d'une connexion TCP ?
Le protocole TCP/IP s’appuie sur une liaison à trois voies pour établir une connexion entre un périphérique et un serveur, ce qui garantit que plusieurs connexions par socket TCP peuvent être transférées dans les deux sens simultanément. Le périphérique et le serveur doivent tous deux synchroniser et accuser réception des paquets avant le début de la communication, puis ils peuvent négocier, séparer et transférer les connexions par socket TCP.

### 4. Filtre pour reconstituer tout le contenu applicatif d'une connexion TCP

`tcp.stream eq 0`

# TP4 : TCP, suite + UDP

## 2. Échauffement

### 1. Combien de connexions TCP sont contenues dans la trace ? (Utilisez le menu statistics => conversations)
Il n'y a qu'une seul connexion TCP dans cette trace.

### 2. Isolez la connexion débutant à la trame 1.
* **Quel est son contenu ?**  
Étant donnée le port de destination, qui est le port 80, le protocole utilisé est HTTP.

* **Quels sont les numéros des trames débutant cette connexion (3 way handshake) ?**  
1 : SYN
2 : SYN-ACK
3 : ACK

### 3. Affichez les numéros de séquence et numéros d'ACK en tant que colonne. Pour cela, dans la fenêtre détaillant le contenu de la trame sélectionnée, cliquez sur le champ souhaité et choisissez "Apply as column".
* **Quels sont les numéros de séquence utilisés dans la direction client => serveur ?**  
726
* ** Combien de données par segment ?**  
0
* **A quoi correspondent ces données ?**  
/
***
* **Quels sont les numéros de séquence utilisés dans la direction serveur=> client?**  
Le numéro varie entre 1449 à 20273
* ** Combien de données par segment ?**  
1448
* **A quoi correspondent ces données ?**  
Le port source du serveur : 80 => HTTP

* **Quand les segments ACK sont-ils envoyés ?

