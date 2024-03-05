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

# TP5

**Le protocole applicatif utilise UDP**

## 2. DHCP : Analyse d'un échange DORA

**Filtre pour DHCP : `bootp`**  

### 1. Quelles sont les ports utilisés ? S'agit-il de TCP ou UDP ?
Le port utilisé est le port 67 en source et 68 en destination.  
Et l'inverse lors d'un broadcast (0.0.0.0 vers 255.255.255.255).  
Le protocole utilisé par DHCP est UDP.  

### 2.1 Indiquez l'adresse IP source et destination
Dans "Internet Protocol Version 4" il y a l'adresse source et de destination.

### 2.2 Indiquez l'adresse MAC source et l'adresse IP destination
Dans "Ethernet II", il y a l'adresse MAC source et destination

### 2.3 Indiquez la raison de l'utilisation d'adresse unicast ou broadcast

**DHCP Discover (Découverte) :**
* Adresse Utilisée : Broadcast.
* Raison : Le client envoie une requête de découverte en broadcast pour informer tous les serveurs DHCP potentiels sur le réseau de sa présence et pour obtenir des offres d'adresses IP disponibles.

**DHCP Offer (Offre) :**

* Adresse Utilisée : Unicast.
* Raison : Les serveurs DHCP répondent de manière unicast à la requête Discover du client, proposant des adresses IP spécifiques et d'autres informations de configuration.

**DHCP Request (Requête) :**
* Adresse Utilisée : Broadcast (pour informer tous les serveurs DHCP de la décision du client).
* Raison : Le client, après avoir choisi une offre, envoie une requête en broadcast pour informer tous les serveurs DHCP de sa décision et pour éviter des conflits potentiels sur l'adresse IP attribuée.


**DHCP Acknowledgment (ACK) :**
* Adresse Utilisée : Unicast.
* Raison : Le serveur DHCP envoie une réponse unicast au client pour confirmer que l'adresse IP a été attribuée avec succès. Cette communication unicast assure que seule la machine cliente concernée reçoit la confirmation.

**En résumé, l'utilisation d'adresses unicast dans les phases Offer et ACK permet une communication point à point entre le client et le serveur DHCP. L'utilisation d'adresses broadcast dans les phases Discover et Request permet de diffuser des informations à tous les serveurs DHCP potentiels sur le réseau, garantissant ainsi une découverte et une coordination efficaces.**

### 3. Est-ce que le client avait une adresse IP préalable ?
Étant donné que l'adresse source des requêtes DHCP Discover et Request on une adresse IP source 0.0.0.0

### 4. Quelle adresse IP est attribuée au client ? Pour combien de temps ?
L'adresse IP attribuée au client est 192.168.0.10.  
Dans DHCP => Renewal Time Value : (1800s) 30 minutes

### 5. Est-ce que le client souhaite obtenir d'autres informations qu'une adresse IP ?
Dans DHCP => Parameter Request List :
* Subnet Mask
* Router
* Domain Name Server
* Network time Protocol Servers

### 6. Outre l'adresse IP, quelles informations le serveur transmet-il au client ?

* Passerelle par défaut (Default Gateway) : L'adresse IP du routeur ou de la passerelle par défaut que le client doit utiliser pour accéder à des réseaux en dehors du sien.

* Serveurs DNS (Domain Name System) : Les adresses IP des serveurs DNS que le client peut utiliser pour résoudre les noms de domaine en adresses IP.

* Serveurs WINS (Windows Internet Name Service) : Les adresses IP des serveurs WINS, utilisés pour la résolution de noms NetBIOS dans les environnements Windows.

* Masque de sous-réseau (Subnet Mask) : La valeur du masque de sous-réseau qui détermine le réseau auquel appartient l'adresse IP attribuée.

* Durée du bail (Lease Time) : La période pendant laquelle le client est autorisé à utiliser l'adresse IP attribuée avant de devoir renouveler le bail.

* Serveur NTP (Network Time Protocol) : L'adresse IP du serveur NTP que le client peut utiliser pour synchroniser son horloge avec le temps du réseau.

* Domaine DNS (Domain Name) : Le nom de domaine auquel le client appartient.

* Autres options DHCP : Il existe de nombreuses autres options que le serveur DHCP peut transmettre, telles que des paramètres de configuration spécifiques au client, des informations d'identification, etc. Ces options sont définies par les spécifications DHCP et peuvent varier en fonction des besoins du réseau.

## 3. DNS Premières observations

**Le DNS permet la résolution de noms de domaines en adresses IP.**

### 1. Quels sont les champs de l'en-tête DNS ?
* ID (Identification) : L'identifiant de transaction de 16 bits qui identifie la réponse et correspond à l'identifiant de la requête associée. Il est généré par le client pour faire correspondre les réponses aux requêtes.

* Flags : Les flags sont des indicateurs binaires décrivant le type et l'état de la réponse.

* Questions : Indique le nombre de questions incluses dans la réponse DNS.

* Answer RRs (Answer Resource Records) : Indique le nombre de ressources de réponse incluses dans la réponse DNS.

* Authority RRs (Authority Resource Records) :  Indique le nombre d'enregistrements d'autorité inclus dans la réponse DNS.

* Additional RRs (Additional Resource Records) : Indique le nombre d'enregistrements d'informations supplémentaires inclus dans la réponse DNS.

* Queries : Indique les informations sur la question posée.

* Answers : Indique les informations sur les enregistrements de réponse.

### 2. Le DNS fonctionne-t-il au dessus de TCP ou d'UDP ? Pouvez-vous expliquer pourquoi ?
Le DNS utilise UDP pour des requêtes rapides et légères, tandis que TCP est utilisé pour des réponses plus importantes qui dépassent la taille maximale autorisée par UDP. Le choix entre UDP et TCP dépend de la nature de la requête DNS et des exigences de la transaction.

### 3. Quel(s) numéro(s) de port sont utilisés par le DNS ?
Le port UDP 53 est utilisé pour la majorité des transactions DNS, tandis que le port TCP 53 est utilisé lorsque des réponses plus importantes nécessitent une communication fiable. 

### 4.1 A qui est envoyée la requête DNS ?
Adresse IP destination => Internet Protocol Version 4

### 4.2 Dans quel domaine se situe cette machine ?
Domain Name System => Queries

## 4. Résolveur DNS

### 1.1 Comment votre machine sait-elle quel serveur DNS contacter ?
* La configuration du serveur DNS auquel votre machine doit envoyer des requêtes DNS est généralement définie soit manuellement par l'utilisateur, soit automatiquement via DHCP lors de la connexion au réseau.

* Résolution hiérarchique : Si votre machine ne peut pas obtenir d'informations de configuration DNS à partir de la configuration manuelle ou de la configuration DHCP, elle peut utiliser un processus de résolution hiérarchique. Elle peut d'abord consulter les serveurs DNS racines, puis les serveurs DNS de premier niveau (TLD), et ainsi de suite jusqu'à atteindre le serveur DNS responsable du domaine spécifique dans la requête DNS.

### 1.2 Pouvez-vous modifier cette configuration sur Windows ?
**Via l'interface graphique :**  

* Ouvrez le "Centre Réseau et partage" à partir du Panneau de configuration.
* Cliquez sur la connexion réseau active.
* Dans la fenêtre de statut, cliquez sur "Propriétés".
* Sélectionnez "Protocole Internet version 4 (TCP/IPv4)" dans la liste.
* Cliquez sur "Propriétés".
* Choisissez "Utiliser les adresses de serveurs DNS suivantes" et entrez les adresses IP des serveurs DNS que vous souhaitez utiliser.
* Cliquez sur "OK" pour appliquer les modifications.

** Via la ligne de commande (cmd)**  

* Pour voir la configuration DNS actuelle : `ipconfig /all`
* Pour changer le serveur DNS : `netsh interface ipv4 add dns "Nom de l'interface" adresse_dns_index`  
Remplacez "Nom de l'interface" par le nom de votre interface réseau (comme "Ethernet" ou "Wi-Fi") et "adresse_dns_index" par l'adresse IP du serveur DNS.

### 1.3 Et sur Linux ?

* Ouvrez le fichier /etc/resolv.conf avec un éditeur de texte en utilisant des privilèges d'administrateur. `sudo nano /etc/resolv.conf`
* Modifiez les lignes nameserver pour inclure les adresses IP des serveurs DNS que vous souhaitez utiliser.
* Enregistrez et fermez le fichier.

### 1.4 Et sur Mac ?
**Via l'interface graphique :**
* Cliquez sur l'icône Apple dans le coin supérieur gauche et sélectionnez "Préférences Système".
* Accédez à "Réseau".
* Sélectionnez la connexion réseau active (Wi-Fi ou Ethernet) dans la liste de gauche.
* Cliquez sur "Avancé" en bas à droite.
* Accédez à l'onglet "DNS".
* Ajoutez ou modifiez les adresses IP des serveurs DNS dans la liste.
* Cliquez sur "OK" pour appliquer les modifications.

** Via la ligne de commande (cmd) :** 
* Voir la configuration actuelle : `networksetup -getdnsservers Wi-Fi`
* Modifier les serveurs DNS : `sudo networksetup -setdnsservers Wi-Fi 8.8.8.8 8.8.4.4`
**Remplacez "Wi-Fi" par le nom de votre interface réseau (par exemple, "Ethernet" ou "Wi-Fi").**

### 3. Sur Linux, observez les fichiers `/etc/hosts`, `etc/host.conf` et `etc/resolv.conf`. À quoi sert chaque fichier ?
**1. `/etc/hosts` :**
* **Le fichier /etc/hosts est utilisé pour associer des adresses IP à des noms d'hôte. Chaque ligne du fichier mappe une adresse IP à un nom d'hôte.**
* Voici à quoi ressemble le fichier : `127.0.0.1 localhost   192.168.1.1 mycomputer`
* `127.0.0.1 localhost` : Cela mappe l'adresse IP 127.0.0.1 (localhost) au nom d'hôte "localhost". Cette ligne est essentielle pour les communications locales.
* `192.168.1.1 mycomputer` : Cela mappe l'adresse IP 192.168.1.1 au nom d'hôte "mycomputer". Vous pouvez ajouter d'autres entrées similaires pour d'autres machines de votre réseau local.

**2. `/etc/host.conf` :**
* **Le fichier `/etc/host.conf` est utilisé pour configurer la résolution des noms d'hôte.**
* Voici à quoi ressemble le fichier : `order hosts, bind` 
* `order hosts, bind` : Cette ligne spécifie l'ordre dans lequel les sources de résolution de noms d'hôte doivent être consultées. Dans cet exemple, il recherche d'abord dans le fichier `/etc/hosts (hosts)` et ensuite dans les serveurs DNS configurés dans `/etc/resolv.conf (bind)`.

**3. `/etc/resolv.conf`:**
* **Le fichier /etc/resolv.conf est utilisé pour configurer les paramètres de résolution DNS.**
* Voici à quoi ressemble une configuration typique dans le fichier `/etc/resolv.conf` : `nameserver 8.8.8.8   nameserver 8.8.4.4`
* `nameserver 8.8.8.8` : Cette ligne indique l'adresse IP du serveur DNS à utiliser pour la résolution des noms. Dans cet exemple, il utilise les serveurs DNS de Google.
* `nameserver 8.8.4.4` : C'est une autre entrée de serveur DNS de secours. Si la première échoue, le système essaiera le suivant.

## 5. L'outil Dig

**Le logiciel Dig permet de faire des requêtes DNS à un résolveur DNS.  
Par exemple : `dig @<serveur> -t <type> <nom>` :  
* `<serveur>` : l'adresse IP ou le nom d'un serveur de nom d'un résolveur.
* `<type>` : le type de Ressource demandé (A pour IPV4, AAAA pour IPV6, MX pour le serveur mail).
* `<nom>` : le nom de domaine pleinement qualifié de la machine dont on recherche l'IP.

### 1.1 Sur une machine Linux, ouvrez un terminal, et essayez d'envoyer une requête DNS pour obtenir l'adresse IP (v4 et v6) des serveurs web www.ephec.be, www.facebook.com, www.google.be, www.whitehouse.gov, ainsi que l'adresse IP du serveur mail de ephec.be.

* Pour www.ephec.be : `dig A www.ephec.be` (pas d'adresse IPv6)
* Pour www.facebook.com : `dig A www.facebook.com` et `dig AAAA www.facebook.com`
* Pour www.google.be : idem
* L'adresse IP du serveur mail de ephec.be : `dig mx ephec.be`

### 1.2 Explication détaillée de chaque ligne :
* Opcode et status : L'opcode (opération code) est "QUERY", indiquant une requête. Le statut est "NOERROR", ce qui signifie que la requête a réussi sans erreur.

* ID : Un identifiant numérique unique pour cette requête DNS.

* Flags : qr (QR bit) est à 1, indiquant une réponse. rd (Recursion Desired) est à 1, indiquant que le serveur DNS doit effectuer une recherche récursive.

* Sections : Il y a une QUESTION SECTION, une réponse (ANSWER), pas d'autorité (AUTHORITY), et une section ADDITIONAL.

* OPT PSEUDOSECTION : Indique que des options étendues (EDNS) sont utilisées.

* QUESTION SECTION : La requête porte sur le nom de domaine [www.google.be](http://www.google.be/) et est de type AAAA (IPv6).

* ANSWER SECTION : Fournit la réponse à la requête, indiquant que [www.google.be](http://www.google.be/) a l'adresse IPv6 2a00:1450:400e:811::2003.

* Query time : Temps nécessaire pour obtenir une réponse du serveur DNS (47 millisecondes dans cet exemple).

* SERVER : Indique l'adresse IP et le port du serveur DNS qui a répondu à la requête (212.224.129.90#53).

* WHEN : Indique le moment où la requête a été effectuée.

* MSG SIZE rcvd : Taille du message reçu (70 octets dans cet exemple).

### 1.3 Quel est le résolveur DNS qui fournit la réponse ? (pour google)
`;; SERVER: 212.224.129.90#53(212.224.129.90)`

### 1.4 Les informations sont-elles véhiculées par dessus TCP ou par dessus UDP ?

Par défaut : UDP
On peut le voir à la ligne `;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096`

### 2. Quelle réponse obtenez)vous lorsque vous invoquez `Dig` sans nom de domaine en paramètre ?
La commande dig sans spécifier de nom de domaine effectue une requête pour les serveurs racines du DNS et affiche les informations associées à cette requête dans la sortie.
* La requête commence par interroger les serveurs racines du DNS (a.root-servers.net. à m.root-servers.net.).

* Ensuite, la requête est dirigée vers les serveurs de noms du domaine national de premier niveau (TLD) ".be." (a.nsset.be. à z.nsset.be.).

* Des informations sur les signatures numériques (RRSIG) et les clés DNSSEC sont également incluses dans la réponse pour assurer l'intégrité et l'authenticité des données.

* La requête est ensuite envoyée aux serveurs de noms du domaine spécifique "ephec.be." (ns1.belnet.be., ns2.belnet.be., ns3.belnet.be.).

* Des informations sur les enregistrements DNSSEC sont à nouveau incluses pour ce domaine spécifique.

* Finalement, la requête atteint le serveur de noms du sous-domaine "[www.ephec.be](http://www.ephec.be/)." (ns1.belnet.be.).

* La réponse finale indique que l'adresse IP associée à [www.ephec.be](http://www.ephec.be/) est 185.162.31.218.

**Étape 1 - Serveurs Racines :**
* Domaine: "."
* Serveurs DNS ayant autorité: a.root-servers.net., b.root-servers.net., ..., m.root-servers.net.

**Étape 2 - TLD ".be." :**
* Domaine: ".be."
* Serveurs DNS ayant autorité: a.nsset.be., b.nsset.be., c.nsset.be., d.nsset.be., y.nsset.be., z.nsset.be.

**Étape 3 - Domaine "ephec.be." :**
* Domaine: "ephec.be."
* Serveurs DNS ayant autorité: ns1.belnet.be., ns2.belnet.be., ns3.belnet.be.

**Étape 4 - Sous-domaine "[www.ephec.be](http://www.ephec.be/)." :**
* Domaine: "[www.ephec.be](http://www.ephec.be/)."
* Serveur DNS ayant autorité: ns1.belnet.be.

### 4. Le protocole DNS peut être utilisé au dessus d'UDP ou de TCP. Beaucoup de serveurs DNS préfèrent utiliser UDP car il consomme moins de ressources sur le serveur. Cependant, TCP est utile
lorsqu'une réponse de taille conséquente est attendue. Vous pouvez forcer dig à utiliser tcp en utilisant dig +tcp. Utilisez UDP puis TCP pour faire une requête à un des serveurs racine. Quel
protocole est le plus rapide? (Conseil : Utilisez la commande time)

TCP est un peu plus rapide.

# TP6

## 2. Démarrage et observation du réseau GNS3

### 1.1 Y a-t'il des adresses IP attribuées ? A qui et quelles sont-elles ?
Les serveurs à droites sont configurés en IP statiques ainsi que le router RT-01
Les postes clients à gauches sont en DHCP.

### 1.2 Qu'en est-il de la connectivité Internet (ex: ping 8.8.8.8) ?
Les serveurs peuvent le faire mais les postes clients ne peuvent pas car la connexion DHCP ne fonctionne pas

### 2. Est-ce que la résolution DNS fonctionne (ex; ping www.google.com) ?
Impossible partout.

## 3. Configuration du DHCP

Sur le serveur DHCP il y a dhcp daemon d'installé. Il faut le configurer.

mettre : 
```
authoritative; # Le serveur est l'autorité finale pour attribuer les ad IP. Si un autre serveur DHCP apparait sur le réseau, votre serveur sera considéré comme le seul maitre en charge de l'attribution des adresses.
default-lease-time 7200; # Définit la durée par défaut d'un bail (allocation d'IP) en secondes. => 2h.
max-lease-time 7200; # idem mais la durée max aussi = à 2h.
subnet 192.168.0.0 netmask 255.255.255.0 { # Définit un sous-réseau avec l'adresse IP et un masque de sous-réseau.
        option routers 192.168.0.254; # Adresse du routeur par défaut pour ce sous-réseau.
        option subnet-mask 255.255.255.0; # Masque de sous-réseau pour le sous-réseau.
        range 192.168.0.10 192.168.0.100; # Plage d'ad IP que va fournir le serveur DHCP.
        option domain-name "woodytoys.lab"; # Le nom de domaine que les clients utiliseront.
}
```

**Dans le fichier /etc/dhcp/dhcpd.conf**

Pour démarrer le service : 
**`dhcpd -cf /etc/dhcp/dhcpd.conf`**
ou alors utiliser systemV pour la gestion des services 
**`service isc-dhcp-server start/stop/status`**

Pour vérifier si le serveur DHCP fonctionne bien :
* `ps -A` sur le serveur pour vérifier la présence du processus dhcpd

**Pour vérifier l'adresse IP `ifconfig eth0`**  

Relancez une demande de bail DHCP sur le poste du directeur avec les commandes :  
* `dhclient -r` (release du bail DHCP déjà reçu)
* **`dhclient` (demande d'un nouveau bail DHCP)**

## 4. Résolveur DNS

* Configurer le serveur DNS dans le fichier `etc/bind/named.conf`  
```
options {
        directory "/var/cache/bind";

        allow-recursion {
                192.168.0.0/24;
                127.0.0.1/32;
        };

        // Configure the IPs to listen on here.
        listen-on port 53 { any; };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };

};

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "/etc/bind/db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "/etc/bind/db.127";
        allow-update { none; };
        notify no;
};

logging {
        channel "misc" {
            file "/var/log/named/misc.log" versions 4 size 4m;
            print-time YES;
            print-severity YES;
            print-category YES;
        };
        channel "query" {
            file "/var/log/named/query.log" versions 4 size 4m;
            print-time YES;
            print-severity NO;
            print-category NO;
        };
        category default {
            "misc";
        };
        category queries {
            "query";
        };
};
```
* **Lancer le service `named -g`** ou le systemV `service named start`(systemV ne fonctionne pour le DNS perso)
* Tester à partir d'un poste client : `dig @<IP bind> www.google.com` par ex : `dig @192.168.0.1 www.google.com`
* Ajouter le résolveur dans le dhcpd `/etc/dhcp/dhcpd.conf` et ajouter `option domain-name-servers 192.168.0.1` (qui est l'adresse du résolveur DNS)

## Fonctionnement de BIND

* 1. Interrogation des Serveurs Racines
* 2. Réponse des Serveurs Racines 
* 3. Interrogation des Serveurs de Domaine de Premier Niveau (TLD)
* 4. Réponse des Serveurs de Domaine de Premier Niveau (TLD)
* 5. Interrogation des Serveurs Autoritaires du Domaine
* 6. Réponse des Serveurs Autoritaires du Domaine

### Informations Utilisées par BIND :
Pour effectuer ces opérations, BIND utilise plusieurs informations :

* Liste des Serveurs Racines : Une liste préconfigurée d'adresses IP des serveurs racines.
* Cache DNS : BIND maintient un cache local des réponses DNS précédemment obtenues. Cela permet de réduire le temps de résolution en évitant de refaire des requêtes pour des informations récemment consultées.
* Enregistrements NS (Name Server) : Ces enregistrements indiquent quels serveurs DNS sont autoritaires pour un domaine donné.
* Enregistrements A (Address) : Ces enregistrements contiennent les adresses IP associées aux noms de domaine.

# TP7 : Configuration d'une zone DNS dans un réseau GNS3

## Mise en place du SOA et de la zone forward

### Configurer le bind du SOA
`/etc/bind/named.conf`  
* Ajouter dans options : `allow-query { 192.168.0.0/24; };` qui est la plage d'adresses IP du réseau interne.
* Et 
```
allow-recursion { none; };
recursion no;
```
* Créer le fichier db.woodytoys.lab et ajouter 
```
$TTL 86400
@    IN    SOA    soa.woodytoys.lab.    admin.woodytoys.lab. (
            2001062501 ; serial
            21600      ; refresh after 6 hours
            3600       ; retry after 1 hour
            604800     ; expire after 1 week
            86400 )    ; minimum TTL of 1 day

@       IN      NS      soa.woodytoys.lab.

soa     IN      A       192.168.0.2
resolv  IN      A       192.168.0.1
dhcp    IN      A       192.168.0.3
www     IN      A       192.168.0.4
mail    IN      A       192.168.0.5
```
* Ajouter dans le fichier `named.conf` 
```
zone "woodytoys.lab" IN {
    type master;
    file "/etc/bind/db.woodytoys.lab";
};
```
* Vérifier la validité des configs avec les utilitaires `named-checkconf` et `named-checkzone woodytoys.lab db.woodytoys.lab`
* Ajouter au résolveur qu'il doit forwarder les requêtes concernant cette zone au serveur SOA : 
```
zone "woodytoys.lab" IN {
	    type forward;
	    forwarders { 192.168.0.2; };
	    forward only;
	};
```
* Démarrer le serveur : `named -c /etc/bind/named.conf -g &`
* Vérifier avec un `dig @192.168.0.2 www.woodytoys.lab` ou `nslookup www.woodytoys.lab 192.168.0.2`

* Tester que ça fonctionne : `ping www.woodytoys.lab`
* Si ça ne va pas, modifier dans le fichier named.conf du résolveur dans la section option : 
```
dnssec-validation no; 
dnssec-enable no;
```
**Attention : Désactiver DNSSec est une mauvaise idée en production! Au second semestre, vous devrez l'activer et le configurer dans vos réseaux.**

## Mise en place de la zone reverse

### Créer le fichier de zone concernant la zone reverse 0.168.192.in-addr.arpa
* Créer un fichier db.0.168.192
```
$TTL 86400

@       IN      SOA     soa.woodytoys.lab.      admin.woodytoys.lab. (
                        2023112301      ; Serial
                        86400           ; Refresh
                        7200            ; Retry
                        3600000         ; Expire
                        86400  )        ; Minimum TTL

@       IN      NS      soa.woodytoys.lab

soa.woodytoys.lab       IN      A       192.168.0.2

1       IN      PTR     resolver.woodytoys.lab.
2       IN      PTR     soa.woodytoys.lab.
3       IN      PTR     dhcp.woodytoys.lab.
4       IN      PTR     www.woodytoys.lab.
5       IN      PTR     mail.woodytoys.lab.

```

* Dans le fichier named.conf (/etc/bind/named.conf)
```
zone "0.168.192.in-addr.arpa" IN {
        type master;
        file "/etc/bind/db.0.168.192";
};
``` 
* Ajouter au résolveur qu'il doit forwarder les requêtes concernant cette zone au serveur SOA : 
```
zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders { 192.168.0.2; };
        forward only;
};
```
* Vérifier la validité des configs avec les utilitaires `named-checkconf` et `named-checkzone woodytoys.lab db.0.168.192`
* Démarrer le serveur : `named -c /etc/bind/named.conf -g &`
* Vérifier avec un `dig -x 192.168.0.2` ou `nslookup 192.168.0.2`

# TP8 : Découverte d'HTTP et d'Apache

## 2. Observation d'HTTP

### Capturez une trace HTTP avec Wireshark :
**La requête et la réponse**  
* Le serveur utilise le port 80 (HTTP) et 443 (HTTPS).  

**La méthode de l'en-tête**  

* La méthode (GET, POST, etc.) est généralement spécifiée dans la première ligne de l'en-tête.  

**L'en-tête de la requête, en identifiant et expliquant un maximum de champs**  

* La ligne de requête contient la méthode, l'URI et la version du protocole.   
* Host: L'hôte auquel la requête est destinée.
* User-Agent: Informations sur le navigateur ou le client effectuant la requête.
* Accept: Les types de médias acceptés par le client.
* Referer: L'URL de la page précédente qui a conduit à cette requête (souvent présent dans les requêtes de navigateur).
* Cookie: Les cookies envoyés par le client.

**Le statut de la réponse**  
 * Par exemple : `HTTP/1.1 304 Not Modified`  

**L'en-tête de la réponse, en identifiant et expliquant un maximum de champs**  
* Server: Le serveur web utilisé par le serveur.
* Content-Type: Le type de contenu de la réponse (par exemple, text/html, application/json).
* Content-Length: La longueur du contenu en octets.
* Set-Cookie: Les cookies que le serveur souhaite définir sur le client.
* Location: Pour les réponses de redirection, indique l'URL vers laquelle le client doit rediriger.  

**Le contenu éventuel de la requête et de la réponse**  
* Il faut examiner le payload des paquets pour voir le contenu de la requête et de la réponse. Cela dépend du type de requête (GET, POST, etc.) et la nature de la réponse (HTML, JSON, etc.)  

### 2. Telnet
* `telnet httpforever.com 80`

### 3. Telnet page d'index du site
* `telnet neverssl.com 80`
``` 
GET / HTTP/1.1
Host: neverssl.com 
```

## 3. Découverte d'Apache

### Préparatifs

* Charger des modules dans le dossier /etc/apache2/mods-enabled : `a2enmod "nom_module"`

### Démarrage et test du serveur Apache

* Pour démarrer Apache : `apache2ctl start`
* Pour vérifier si c'est démarré : `netstat -nltp` et `ps -A`
* Vérifier si on peut afficher un site depuis un PC client : `links http://www.woodytoys.lab/index.html`
* Regarder en même temps sur Wireshark
* La page par défaut d'Apache apparait

### Le serveur Apache

* L'historique des requêtes web sont répertorié dans `/var/log/apache2/access.log`  
* Afficher les processus sur notre machine : `top` ou `ps aux | grep apache2`
* Quels sont les parents de ces processus : `ps aux | grep apache2 | awk '{print $2}'` (ID du processus)
* A quels utilisateurs appartiennent-ils : `ps aux | grep apache2 | awk '{print $1, $2}'` (Nom d'utilisateur et ID du processus)
* Quels sont les privilèges de ces utilisateurs : `id "nom d'utilisateur"`

***

* Pour connaître la version d'Apache : `telnet localhost 80` et sera affiché `server: Apache/2.4.41 (Ubuntu)` par exemple

# TP9 : Configuration Apache

## 2. Configuration Apache minimaliste

### 2. Syntaxe des fichiers de configuration

Pour avoir un résumé de la configuration : `apache2ctl -h`

### 3. Découverte des directives principales et test de la configuration
**Démarrer apache : `apache2ctl start`**

### 4. Exercice de configuration
* Faire en sorte que si aucun fichier n'est spécifié dans l'URL, le serveur renvoie le fichier index.html par défaut.  Cela permettra au client d'obtenir une page web lorsqu'il navigue directement sur http://www.woodytoys.lab.   (astuce : Si la directive est refusée, vous devrez problement charger le module dir : "a2enmod dir").  

Dans le fichier /etc/apache2/apache2.conf :
```# Utiliser le fichier index.html par defaut si aucun fichier n'est specifie dans l'URL
<Directory /var/www/html>
        DirectoryIndex index.html
</Directory>

# Activer le module dir si necessaire
# a2enmod dir
```

* Modifier le répertoire de stockage des documents web ("DocumentRoot") pour que le nouveau répertoire soit /home/user/html.  Pour tester : N'oubliez pas de créer le répertoire en question et d'y ajouter un fichier html!  

Dans le fichier /etc/apache2/sites-available/000-default.conf :  
(à l'emplacement DocumentRoot) Changer le chemin du répertoire.  
`DocumentRoot /home/user/html`  

Créer le dossier user et html : `mkdir -p user/html/`  
Créer le fichier index : `touch index.html`  
redémarrer le service : `apache2ctl restart`
(ne marche pas chez moi (peut-être voir les perms de fichiers/dossiers))

* Spécifiez une adresse email pour l’administrateur (par ex. la vôtre)  
Dans le fichier /etc/apache2/sites-available/000-default.conf  
`ServerAdmin thibaultdelime@gmail.com`

* Indiquer que les fichiers envoyés par défaut pour chaque répertoire sont les fichiers test.html au lieu de index.html  
Dans le fichier /etc/apache2/sites-available/000-default.conf  
```
# Spécifie le fichier par défaut à envoyer
Dans le fichier /etc/apache2/sites-available/000-default.conf    
    DirectoryIndex test.html
```
* Le serveur ne doit accepter de requêtes que de la part du dircteur :  
Dans le fichier /etc/apache2/sites-available/000-default.conf  
```
<Directory "/home/user/html">
        Require host nom-du-directeur
</Directory>
```

* Le serveur écoute sur les ports 80 et 8080  
Dans le fichier /etc/apache2/sites-available/000-default.conf  
Dupliquer la conf et mettre `<VirtualHost *:8080> .. </VirtualHost>`

## 3. Configuration Apache hiérarchique

* Dans quel fichier est défini le port sur lequel Apache doit écouter ?  
Etant donnée que dans le fichier /etc/apache2/apache2.conf il y a :
```
# Include list of ports to listen on
Include ports.conf
```  
Le fichier est `ports.conf`  

* Comment savoir quels modules sont activés?   
Dans le dossier `mods-enabled`  

* Qui est l'utilisateur unix utilisé par Apache, et à quel endroit est-il configuré? 
`/etc/apache2/apache2.conf` et dans `User www-data` par exemple  

* A quel endroit spécifie-t'on le port à utiliser en cas d'activation de SSL ?  
dans le `/etc/apache2/sites-available/default-ssl.conf`  

## Virtual Hosts

### 1. Allez modifier le fichier de zone dans le SOA pour ajouter un RR CNAME permettant de faire pointer le nom blog.woodytoys.lab vers www.woodytoys.lab.  Cela permettra au client de trouver l'adresse IP du site blog.woodytoys.lab. 

* Modifier dans le SOA le fichier db.woodytoys.lab et ajouter en RR CNAME le Blog `blog    IN    A    192.168.0.4`

### 2. Créez un répertoire pour chaque site (www et blog) 

* Créer un dossier dans `/var/log/apache2/www` et `/var/log/apache2/blog`
* Créer dans `/var/www/html/www` et `var/www/html/blog` un fichier index.html affichant "Bienvenue sur www et Bienvenue sur le blog"

### 3. Créez deux copiues du fichier 000-default.conf, appelées www-woodytoys-lab.conf et blog-woodytoys-lab.conf (`/etc/apache2/sites-available`)
**Adaptez ces deux fichiers :**
* Au niveau de la directive ServerName, qui servira à Apache pour associer chaque requête au virtual host correspondant

* Au niveau du répertoire contenant les documents HTML du site
* Au niveau du répertoire de log.

```
<VirtualHost *:80>
    ServerName blog.woodytoys.lab
    ServerAdmin thibaultdelime@gmail.com
    DocumentRoot /var/www/html/blog

    ErrorLog /var/log/apache2/blog/error.log
    CustomLog /var/log/apache2/blog/access.log combined
</VirtualHost>
```

### 4. Activez les deux virtual host avec la commande a2ensite. 
* `a2ensite www-woodytoys-lab`
* `a2ensite blog-woodytoys-lab`

### 5. Vérifier la configuration
`apache2ctl -S` ou `apache2ctl configtest`

### 6. Redémarrez le serveur Apache, et testez les deux sites depuis le client
* `service apache2 restart` (redémarrer tous les services (Resolver & SOA)
* `links http://blog.woodytoys.lab`

# TP10 : Configuration d'un serveur mail en SMTP

## 2. Questions théoriques

### 1. Supposons que Alice envoie un email depuis son compte alice@yahoo.com à Bob, qui utilise bob@yahoo.com.  Quels protocoles sont impliqués dans la transmission de cet email? 
* Protocoles impliqués : SMTP (Simple Mail Transfer Protocol) pour l'envoi de l'email.

### 2. Même question lorsqu’Alice envoie un email à son ami Trudy, trudy@gmail.com
* Protocoles impliqués : SMTP (Simple Mail Transfer Protocol) pour l'envoi de l'email.

### 3. Trois protocoles sont utilisés pour la transmission du courrier électronique : SMTP, POP et IMAP.  Quel(s) numéro(s) de port utilise chacun d'eux? Sur UDP ou sur TCP?
* SMTP (Simple Mail Transfer Protocol) : Port 25 (TCP) pour la transmission des emails sortants.
* POP3 (Post Office Protocol version 3) : Port 110 (TCP) pour la récupération des emails du serveur de messagerie.
* IMAP (Internet Message Access Protocol) : Port 143 (TCP) pour la gestion et la récupération des emails sur le serveur.

### 4. En utilisant votre client mail favori, envoyez-vous un email contenant une simple ligne.  Après réception, affichez-en la source, et essayez d’expliquer les lignes d’en-tête qui y figurent, en repérant celles qui ont été ajoutées par les serveurs intermédiaires.  Ensuite, refaites l’analyse en envoyant cette fois un email contenant une pièce jointe. 
* En envoyant un email simple, vous pouvez examiner l'en-tête (header) qui contient des informations telles que les adresses des expéditeurs et des destinataires, la date, le sujet, etc. Les serveurs intermédiaires ajoutent généralement des lignes d'en-tête pour suivre la trajectoire de l'email. En envoyant une pièce jointe, des en-têtes supplémentaires liés à la pièce jointe seront présents.

### 5. La plupart des agents mail permettent d’envoyer des emails à des destinataires en mode «carbon copy» et «blind carbon copy».  Que sont ces deux types d’envoi, et comment sont-ils supportés par les serveurs SMTP? 
**Carbon Copy (CC) et Blind Carbon Copy (BCC) :**  
* CC (Copie Carbone) : Lorsque vous envoyez un email en mode CC, les destinataires peuvent voir les adresses des autres personnes qui ont reçu la même copie de l'email.
* BCC (Blind Carbon Copy) : Lorsque vous envoyez un email en mode BCC, les destinataires ne peuvent pas voir les adresses des autres personnes qui ont reçu la même copie de l'email.
* Les serveurs SMTP ne sont généralement pas directement impliqués dans la gestion du CC ou BCC. Ces informations sont spécifiées par le client mail de l'expéditeur lors de l'envoi de l'email. Le serveur SMTP se charge simplement de transmettre l'email selon les informations fournies.

## 3. Configuration Postfix

### 1. Fichiers de configuration
Dans le fichier `/etc/postfix/main.cf`

### 2. Démarrage du serveur
Pour démarrer le serveur : `postfix start`
Les processus lancé par la commande postfix start : 
```
  1211 ?        00:00:00 master
  1212 ?        00:00:00 pickup
  1213 ?        00:00:00 qmgr
  1214 ?        00:00:00 postlogd
```

* Les ports utilisés par postfix :  
```
Port SMTP (envoi d'emails) : Port 25 (TCP)
Port SMTP chiffré (TLS/SSL) : Port 465 (TCP)
Port SMTP alternative (TLS) : Port 587 (TCP)
```

### 3. Test du serveur
* Ouvrir une session telnet avec le serveuyr SMTP  
`telnet mail.woodytoys.lab 25`  

* Commencer la conversation SMPT en envoyant la commande HELO :  
`HELO mail.woodytoys.lab`  

* Indiquer l'expéditeur en utilisant la commande MAIL FROM :  
`MAIL FROM: <toto@mail.woodytoys.lab>`  

* Spécifier le destinataire avec RCPT TO :  
`RCPT TO: <tutu@mail.woodytoys.lab>`  

* Entrez dans le mode de saisie du corps du message avec la commande DATA :  
`DATA`

* Saisisser le corps du message (par exemple, "Bonjour Tutu, Comment vas-tu?") suivi d'une ligne contenant un seul point (.) pour indiquer la fin du message :  
```
Bonjour Tutu,
Comment vas-tu?
.
```

* Terminez la session en tapant "QUIT" :
`QUIT`

***
***

* Pour vérifier si l'email est bien arrivé :  
`/var/mail`  

**Pour vérifier en se connectant à l'utilisateur qui réceptionne le mail :**  
* Se connecter en tant que tutu :  
`su - tutu`  

* Exécutez la commande mail pour consulter la boîte aux lettres :  
`mail`  

* Une liste des emails apparait. Utiliser les touches fléchées pour naviguer dans la liste et sélectionner l'email envoyé en utilisant telnet. Appuyer sur ENTRE pour l'ouvrir  

* Pour envoyer un email en utilisant la commande mail en indiquant le destinataire en paramètre, vous pouvez utiliser la syntaxe suivante :  
`mail toto@woodytoys.lab`

