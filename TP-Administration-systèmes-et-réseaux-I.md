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
* **Quels sont les numéros de séquence utilisés dans la direction serveur => client ?**  
Le numéro varie entre 1449 à 20273
* **Combien de données par segment ?**  
1448
* **A quoi correspondent ces données ?**  
Le port source du serveur : 80 => HTTP

* **Quand les segments ACK sont-ils envoyés ? **  
Lorsqu'un dispositif reçoit des données TCP, il envoie un segment ACK pour informer l'émetteur que les données ont été reçues avec succès. Cela peut se produire après la réception d'un segment de données ou d'une série de segments.

### 4. Comment évolue la taille de la fenêtre 
* **Client => Serveur**  
Elle augmente au fur et à mesure : de 1449 à 52224.
* **Serveur => Client**  
Elle est identique : 7296.

### 5. Comment se termine la connexion TCP ? Donnez le numéro de la/les trames impliquée(s).
* Correctement. Il y a bien un FIN | FIN-ACK | ACK.
* Les 3 trames sont la 38, 39 et 40ème.

## 3. Retransmissions (Voir dans SEQ/ACK analysis)
### 1.1 Sur quoi se base Wireshark pour identifier qu'une trame est une retransmission TCP ?
Wireshark se base sur le numéro de séquence (SEQ) et le numéro d'acquittement (ACK). 

### 1.2 Que signifie le RTO indiqué ?
Le RTO est le Retransmission TimeOut. Le RTO représente la durée pendant laquelle un émetteur attend une confirmation (ACK) après l'envoi d'un segment avant de considérer que le segment a été perdu et de le retransmettre.

### 1.3 Comment évolue-t'il au fur et à mesure des retransmissions ?
Il augmente progressivement.  
Pour la 2ème trace : 0.206000000 seconds  
Pour la 3ème trace : 0.806000000 seconds  
Pour la 4ème trace : 2.006000000 seconds  
Pour la 5ème trace : 4.406000000 seconds  
Pour la 6ème trace : 9.211000000 seconds

### 1.4 Quel type de problème semble indiquer cette trace ?
Probablement : (pas sûr)

* Délais d'attente (Timeouts) : Des délais d'attente récurrents ou des segments de retransmission après expiration du RTO peuvent indiquer des problèmes de latence réseau ou des défaillances de communication.  
* Retransmissions fréquentes : Si vous observez de nombreux segments marqués comme des retransmissions, cela pourrait indiquer des problèmes de perte de paquets ou de congestion réseau.

### 2.1 Combien y a-t'il de segments identiques ?
Il y a 5 segments identiques. (quand le SEQ et ACK sont identiques => segments identiques).

### 2.2 Pourquoi y a-t'il duplication d'ACK ?
Retransmissions : Dans votre capture, la trame 8 est marquée comme une "Fast Retransmission". Cela suggère que l'émetteur a retransmis rapidement le segment, probablement en réaction à la détection d'une perte de paquets. Les ACK dupliqués peuvent être liés à cette retransmission.

### 2.3 Le problème finit-il par se résoudre ?
Oui car la dernière trame a pu être envoyé sans erreur.

### 2.4 Comment s'appelle le mécanisme montré dans cette trace ?
Le mécanisme de Fast Retransmission vise à améliorer l'efficacité de la retransmission dans des situations où une perte de paquets est probable, sans attendre le délai de temporisation complet. Cela peut contribuer à réduire les délais liés à la retransmission en cas de pertes de paquets isolées.

### 2.5 Quelle est la différence entre ce scénario et le précédent ?
* La trace précédente utilise le mécanisme de TCP Retransmission  
Cause : Ces trames sont marquées comme des "TCP Retransmission", indiquant qu'il s'agit d'une retransmission standard de segments.

Déclenchement : Généralement déclenchée lorsque le délai de temporisation (RTO - Retransmission TimeOut) expire, signalant que l'émetteur n'a pas reçu d'ACK pour le segment dans un délai donné.  

* La trace actuelle utilise le mécanisme Fast Retransmission :  
Cause : La trame est marquée comme une "Fast Retransmission", indiquant que le mécanisme a été déclenché rapidement en réponse à un problème perçu.  

Déclenchement : Généralement déclenchée lorsque le récepteur détecte des paquets hors séquence, signalant potentiellement une perte de paquets.

### Conclusion :
* La Fast Retransmission intervient rapidement en réponse à une détection précoce de problème (par exemple, paquets hors séquence), tandis que la TCP Retransmission intervient après expiration du délai de temporisation.

* La Fast Retransmission vise à accélérer la retransmission, tandis que la TCP Retransmission suit un mécanisme plus conventionnel.

**En résumé, la Fast Retransmission est généralement plus proactive et rapide, tandis que la TCP Retransmission suit un calendrier plus traditionnel basé sur les délais de temporisation.**

### Filtres wireshark
* Segments retransmis : `tcp.analysis.retransmission`
* Segments perdus : `tcp.analysis.lost_segment`
* Segments dupliqué : `tcp.analysis.duplicate_ack`

## 4. Options TCP
**MSS (Maximum Segment Size) :**
* Signification : Indique la taille maximale du segment (en octets) que l'émetteur est prêt à accepter. 
* Utilité : Permet d'optimiser la transmission de données en spécifiant la taille maximale des segments qui peuvent être envoyés sur le réseau.
* Filtre Wireshark : `tcp.options.mss`
* Utilisation : `tcp.options.mss == 1460` (Remplacez 1460 par la taille MSS que vous recherchez)

**SACK (Selective Acknowledgment) :**  
* Signification : Permet au récepteur d'indiquer sélectivement quels segments spécifiques ont été reçus avec succès. 
* Utilité : Améliore l'efficacité de la récupération des pertes de paquets en informant l'émetteur des segments manquants.
* Filtre Wireshark : `tcp.options.sack`
* Utilisation : Affichera tous les segments qui utilisent SACK.

**Timestamp :**  
* Signification : Fournit un champ de timestamp qui peut être utilisé pour synchroniser les horloges entre les systèmes et mesurer les délais.
* Utilité : Aide à mesurer le temps écoulé entre l'envoi et la réception des segments, facilitant la gestion du contrôle de flux et de congestion.
* Filtre Wireshark : `tcp.options.timestamp`
* Utilisation : Affichera tous les segments qui utilisent la marque de temps.

**No OP (No Operation) :**  
* Signification : Marque une option "No Operation" dans l'en-tête TCP, n'ayant aucune fonction particulière.
* Utilité : Peut être utilisé pour remplir l'en-tête avec des options de manière à atteindre une taille spécifique.
* Filtre Wireshark : `tcp.options.noop`
* Utilisation : Affichera tous les segments qui incluent l'option No Operation.

**Window Scale :**  
* Signification : Permet d'ajuster la taille de la fenêtre de réception annoncée dans les segments TCP en utilisant une échelle.
* Utilité : Permet d'optimiser l'utilisation de la fenêtre de réception dans des environnements réseau à haute latence ou à bande passante élevée.
* Filtre Wireshark : `tcp.options.wscale`
* Utilisation : Affichera tous les segments qui utilisent l'option Window Scale.

## 5. Découverte d'UDP
**Pour chaque champ ou flag :**  

### 1. Quel est son nom ?
UDP : User Datagram Protocol

### 2. Sur combien de bits est-il encodé ?
L'entête UDP (User Datagram Protocol) a une taille fixe de 8 octets, soit `8 octets × 8 bits/octet = 64 bits`.  
Cela inclut les champs tels que le port source, le port destination, la longueur et la somme de contrôle.

### 3. Donnez quelques exemples de valeur sur ce champ
* Port Source (Source Port) : 12345
* Port Destination (Destination Port) : 54321
* Longueur (Length) : 60 octets
* Somme de Contrôle (Checksum) : 0x7a3f

### Comparaison entre l'en-tête TCP et UDP

* En-tête TCP :  
<img width="586" alt="Screenshot 2023-11-13 at 12 21 10" src="https://github.com/DelimeThibault/DelimeThibault/assets/73597301/84f287c4-5b30-4a93-83f0-43b8c2b34619">

* En-tête UDP :  
<img width="397" alt="Screenshot 2023-11-13 at 12 21 20" src="https://github.com/DelimeThibault/DelimeThibault/assets/73597301/9648ee43-7a70-43a5-aaa2-c410156448e1">

* Connection-oriented vs Connectionless:
TCP est un protocole orienté connexion. Il établit une connexion avant d'envoyer des données et garantit la livraison des données dans l'ordre.
UDP est un protocole sans connexion. Il envoie simplement des datagrammes sans établir de connexion préalable, et il n'assure pas la livraison ou l'ordre des datagrammes.

* Contrôle de flux et de congestion :
TCP utilise des mécanismes de contrôle de flux et de congestion pour réguler le flux de données et éviter la saturation du réseau.
UDP n'a pas de mécanismes intégrés de contrôle de flux et de congestion.

* Taille de l'en-tête :
L'en-tête TCP est plus grand en raison de ses fonctionnalités supplémentaires, comme le suivi des numéros de séquence, les bits de contrôle, les options, etc.
L'en-tête UDP est plus court et plus simple.

* Fiabilité :
TCP garantit la fiabilité et l'ordre des données en utilisant des mécanismes de retransmission, d'acquittement et de contrôle de flux.
UDP n'offre aucune garantie de fiabilité ou d'ordre des datagrammes.

* Utilisation typique :
TCP est souvent utilisé pour des applications nécessitant une communication fiable et ordonnée, telles que les transferts de fichiers, les connexions Web (HTTP), etc.
UDP est utilisé dans des applications où une perte occasionnelle de données est acceptable, comme les flux multimédias en streaming, les jeux en ligne, etc.  

**En résumé, TCP offre des fonctionnalités avancées pour assurer une communication fiable, tandis qu'UDP est plus léger et adapté aux applications où la perte occasionnelle de données n'est pas critique.**

### Sur quoi se base Wireshark pour le filtre "Follow UDP stream" (clique droit sur une trame / suivre => flux UDP) ?
Le filtre "Follow UDP Stream" de Wireshark est basé sur l'analyse des ports source et destination dans les trames UDP pour regrouper les trames associées à une même connexion et afficher le flux de données correspondant. Cela permet aux analystes réseau de mieux comprendre la communication entre deux parties sur le protocole UDP.