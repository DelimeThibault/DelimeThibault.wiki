# Troubleshooting DNS

**Delime Thibault 2TL1**  
**5 Janvier 2024**  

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
   ![Capture DHCP](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/efa3198f-9942-4030-94f3-1f7faf08ca0f)

   - La commande `ifconfig` confirme que le PC a bien reçu l'adresse IP 192.168.0.11.
   ![Capture Ifconfig](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/4e83908e-0b32-405f-818d-36dd9b7e59d8)


2. **Connection avec Internet et l'Intranet**:
   - Nous pouvons voir que la commande ping vers le nom de domaine de Google fonctionne correctement.
   - Par contre, le ping vers le site de l'Intranet ne fonctionne pas.
   ![Capture Ping](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/56762734-79f2-496b-a346-d4fc12338ee9)


3. **Vérification du DNS**:
   - La commande `dig @192.168.0.1 www.formation.lab` nous informe que le DNS reçoit bien la requête mais ne renvoie rien. Ce qui veut dire que le serveur ne connaît pas le site demandé.
   ![Capture Dig](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/33ef4337-c1ca-4488-8935-1f6eb8658576)


4. **Vérification de la configuration du fichier resolver**:
   - Nous pouvons voir dans le resolver à l'emplacement `/etc/bind/named.conf` que la zone `formation.lab` n'est pas référencée. Ce qui explique pourquoi le resolver ne connaît pas le site "www.formation.lab"
   ![Capture Resolver](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/6c5343a1-d350-4bb4-acb2-62aae3a4671d)

### Description du problème 

* Où se trouve l'erreur ?  
Dans le fichier de configuration `named.conf`.

* Quel est le lien entre les symptômes et cette erreur ?  
L'analyse des symptômes révèle que le fichier `named.conf` ne référence pas la zone `formation.lab`.

En utilisant la commande `dig @192.168.0.1 www.formation.lab`, nous pouvons voir que le DNS ne connaît pas le site et donc ne nous renvoie rien. Il faut donc lui donner cette information afin qu'il puisse la transmettre.

### Proposition de solution

* Que faire pour régler le problème ?  
Il faut modifier le fichier `/etc/bind/named.conf` dans le resolver et y ajouter la zone.
   ![Capture Ajout Zone](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/f30e2c54-1159-43ed-a27c-984a26e902b0)

* Comment valider que le problème est effectivement résolu ?  
Il faut simplement faire la commande qui ne fonctionnait pas avant `ping www.formation.lab`.
   ![Capture Ping Résolu](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/d30e112c-e20f-4e3c-963b-a9877cb07228)

Nous pouvons voir que une fois que la zone est ajoutée et que le resolver est redémarré, le ping vers `www.formation.lab` fonctionne.

Nous pouvons également voir que l'échange Wireshark s'est déroulé correctement. En effet, la redirection vers le service web se déroule correctement.  
On peut voir que la trame 3, l'IP 192.168.0.4 est bien l'IP correspondante au nom de domaine `www.formation.lab`.
Donc, le référencement vers le site est maintenant correct.
   ![Capture Wireshark](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/23147db0-e7b3-4fe7-910f-51c3e801a25d)


## Situation 3

**Symptôme** : Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

### Collecte des symptômes

1. **Test du ping vers le site intranet**: 
   - La capture Wireshark entre le resolver et le SOA nous indique qu'il n'y a pas d'adresse IP au nom de domaine renseigné :
   ![Capture Wireshark](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/f76c5e98-431e-4e74-ac0d-2ef96206e808)

   - Mais nous pouvons voir que le resolver a bien été appelé et qu'il a correctement transmis la demande au SOA, ce qui indique que c'est probablement le SOA qui est mal configuré.

3. **Vérification fichier SOA**:
   - Nous pouvons voir grâce à la commande `named-checkzone` que le fichier `formation.lab` n'est pas correctement configuré.
   ![Capture Checkzone](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/5693fb83-10a1-4574-81a7-3f81633bd822)

## Description du problème

* Où se trouve l'erreur ?  
L'erreur se trouve dans le SOA à l'endroit `/etc/bind/formation.lab`

* Quel est le lien entre les symptômes et cette erreur ?
L'erreur est causée par la mauvaise configuration du fichier `formation.lab`.  
En effet, l'erreur est "NS 'soa.formation.lab.formation.lab' has no address records (A or AAAA)".  
Cela signifie que le serveur de noms (NS) déclaré pour la zone `formation.lab` avec le nom 'soa.formation.lab' n'a pas d'enregistrement d'adresse (A ou AAAA) associé.

### Proposition de solution

* Que faire pour régler le problème ?  
Pour résoudre ce problème, il suffit d'ajouter un `.` à la ligne 4 après `soa.formation.lab` => `soa.formation.lab.` ainsi qu'à la ligne 12.  
Cette modification garantit que BIND interprète correctement le nom du serveur de noms comme un nom de domaine absolu et non pas relatif.
   ![Capture Correction SOA](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/314340da-39d6-457f-ae73-3b77919ea097)

* Comment valider que le problème est effectivement résolu ?  
Une fois le fichier modifié, on peut exécuter à nouveau `named-checkzone` pour vérifier la syntaxe du fichier de zone. Un message devrait nous indiquer que la zone est correcte.

Nous pouvons pour finir faire un ping vers le site intranet depuis le poste "Client-1" pour confirmer que le problème est résolu. Les captures Wireshark montre une communication réussie entre le resolver et le SOA, ainsi qu'une résolution DNS correcte.
   ![Capture Ping Résolu](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/19c96ce4-febb-4a66-a6a0-d12e700fad18)
   ![Capture Wireshark Résolu](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/ab87a64a-fb37-4948-a88f-39a5ef05d93f)
