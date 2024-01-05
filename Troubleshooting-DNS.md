# Troubleshooting DNS

## Situation 1

**Symptôme** : L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  

### Collecte des symptômes

1. **Adresse IP attribuée avec succès**:
   - Le processus DORA (Discover, Offer, Request, Acknowledge) pour le service DHCP semble s'être déroulé correctement.
   ![Capture DHCP](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/4fe10136-0dbe-4cfc-8dfa-3fdda4e0cfc7)
   
   - La commande `ifconfig` confirme que le PC a bien reçu l'adresse IP 192.168.0.13.
   ![Capture Ifconfig](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/f3d5aec0-9268-4782-a1ae-11e5a5bd70fa)

2. **Services DNS opérationnels**:
   - Les services DNS, y compris SOA et le résolveur, sont opérationnels.

3. **Test de connectivité DNS**:
   - L'utilisation de la commande `ping 8.8.8.8` confirme une connectivité réseau, indiquant que le problème ne semble pas être lié à la connectivité générale.
   - Cependant, le test avec `ping www.google.com` échoue, suggérant un problème potentiel avec la résolution DNS.
   ![Capture Ping](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/756d2d7d-1724-41ac-a628-2ade987c4273)

4. **Test DNS spécifique avec `dig`**:
   - La commande `dig @192.168.0.1 www.google.com` réussit, confirmant que la configuration DNS du serveur est correcte.
   ![Capture Dig](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/709442e9-30ec-41ba-a925-a074541d05f5)
   
   - Cela indique que le problème pourrait résider dans la redirection de la requête DNS plutôt que dans la configuration du DNS lui-même.

5. **Analyse de l'échange DORA**:
   - L'examen de la capture Wireshark montre que l'échange DORA ne contient aucune information concernant un serveur DNS.
   ![Capture Wireshark](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/4ef2d326-40d3-41dd-8c94-6a8eb463f650)  

### Description du problème

* Où se trouve l'erreur ?  
L'erreur semble se situer au niveau de la configuration du serveur DHCP

* Quel est le lien entre les symptômes et cette erreur ?  
L'analyse des symptômes révèle que le processus DORA du service DHCP se déroule correctement, confirmant l'attribution d'une adresse IP au client. Cependant, le test de connectivité DNS avec `ping www.google.com` échoue, indiquant une possible erreur dans la résolution DNS.

En utilisant la commande `dig @192.168.0.1 www.google.com`, on confirme que le serveur DNS est correctement configuré, mais en analysant la capture Wireshark de l'échange DORA, on constate l'absence d'informations concernant un serveur DNS. Cela suggère que le serveur DHCP ne transmet pas correctement les informations DNS pendant l'échange, ce qui est à l'origine du dysfonctionnement de la résolution DNS.

### Proposition de solution

* Que faire pour régler le problème ?  
Il faut modifier la configuration du fichier `/etc/dhcp/dhcpd.conf` et ajouter : `option domain-name-servers 192.168.0.1;`.

* Comment valider que le problème est effectivement résolu ?  
Nous pouvons voir sur le screenshot que le problème est résolu. En effet, seule la commande `ping www.google.com`, qui faisait appel au resolver DNS, ne fonctionnait pas. 
![Capture Ping Résolu](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/382930ec-2009-4950-8a31-6a1f0c78c954)  

Et maintenant, grâce à une nouvelle demande d'adresse IP, nous pouvons voir que l'adresse du resolver a été communiquée au PC-Client.
![Capture IP mise à jour](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/dbf92dec-ebba-4ab7-8ae7-5a538edcd196)



## Situation 2

**Symptôme** : L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

### Collecte des symptômes

1. **Adresse IP attribuée avec succès**:
   - Le processus DORA (Discover, Offer, Request, Acknowledge) pour le service DHCP semble s'être déroulé correctement.
   
   
   - La commande `ifconfig` confirme que le PC a bien reçu l'adresse IP 192.168.0.13.



