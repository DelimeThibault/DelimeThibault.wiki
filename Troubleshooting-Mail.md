# Troubleshooting Mail

**Delime Thibault 2TL1**  
**6 Janvier 2024**

## Situation 1

### Collecte des symptômes

Les services ont été lancés avec succès.

Je teste si la connexion entre un PC (ici Client-1) vers mail.formation.lab se fait grâce à un `ping`
![Capture Ping](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/e9c3bc8c-4d25-416a-8850-9223899326d0)  
Nous pouvons voir ici que le ping fonctionne correctement.

Je vais donc tester la connexion avec Mutt.
La connexion se déroule sans problème, mais lorsque je souhaite envoyer un mail, ce message d'erreur apparaît :  
`SMTP session failed: 554 5.7.1 <toto@formation.lab>: Recipient address rejected:`  
C'est donc probablement un problème avec le protocole SMTP qui se charge de l'envoi des mails.

Et dans Wireshark, nous pouvons voir que le message d'erreur est celui-ci
![Capture Wireshark](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/787ed3e0-7397-41b1-91cc-bd25d462dfde)

## Description du problème

* Où se trouve l'erreur ?
L'erreur se produit lorsque j'envoie un mail. Wireshark nous dit que le code de l'erreur est `Transaction failed (554)`.
Le problème doit donc provenir d'une mauvaise configuration par rapport à l'envoi d'un mail. Car la connexion et la réception d'un mail se déroulent correctement.

## Proposition de solution

Le client sait se connecter, lire ses mails, mais ne sait pas en envoyer. Donc je vais regarder dans la configuration dans le serveur Mail.
La configuration qui nous intéresse se trouve dans le fichier `/etc/postfix/main.cf`.
Dans celui-ci, nous pouvons constater que l'adresse du `mynetworks` n'est pas correcte. En effet, l'adresse est `182.168.0.0/24` alors que l'adresse correcte devrait être `192.168.0.0/24`.
![Capture Configuration Postfix](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/cac537ef-d1c8-4765-b1b3-bf294e692b83)

Il faut ensuite redémarrer le serveur : `postfix reload`
Et tester à nouveau un envoi.
Nous pouvons voir que l'envoi s'est correctement déroulé.
![Capture Envoi Réussi](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/adaf07b8-e1c5-4bb0-94e0-c6b110319bbf)

Et dans Wireshark, nous pouvons voir que l'envoi et la réception sont passés (`Response 250 OK` qui correspond à une réponse positive par rapport à l'envoi)
![Capture Wireshark Envoyé](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/fd7be537-3a09-4998-af12-677776324956)

Et Toto a bien reçu le mail  
![Capture Mail Reçu](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/5bb0d0f4-e287-4643-9b78-843f21f0bc57)

## Situation 2

### Collecte de symptômes 

Le ping vers `mail.formation.lab` fonctionne correctement.
![Capture Ping](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/4bdd7c77-39d8-490a-a846-80961f4ebb58)

Mais il est impossible de se connecter à Mutt.
`[SERVERBUG] Internal error occurred. Refer to server log for more information.`

Wireshark confirme cette erreur. Nous pouvons voir `Response Status : NO`.
Comme nous dit l'erreur dans Mutt et dans Wireshark, il faut aller voir dans les logs pour avoir plus d'information.

Les logs de dovecot se trouvent dans `/var/log/dovecot.log` 
Voici les logs qui nous intéressent le plus.
![Capture Dovecot Logs](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/db00efc0-b956-4d5d-8079-1f6a020eec58)

### Description du problème 

Les logs nous montrent que le problème est que l'accès au dossier mail (la boîte de réception) n'est pas accessible en raison d'une permission refusée à l'endroit `/etc/mail`. Hors, la boîte de réception ne doit pas se trouver dans le `/etc/` mais bien dans le dossier `/var/mail`

### Proposition de solution 

Il faut donc changer l'emplacement de la repository afin qu'elle passe de `/etc/mail` à `/var/mail`.
C'est Dovecot qui gère la connexion au mail (protocole POP3 et IMAP). Cette manipulation se fait dans le fichier `/etc/dovecot/dovecot.conf` qui est le fichier de configuration de Dovecot. 
![Capture Dovecot Configuration](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/23ebb3d3-c18e-428b-92db-8f6cdfab4085)

Nous pouvons constater que à la ligne 10 `mail_location` le chemin est `/etc/mail/...` 
Il faut donc le remplacer par `/var`
![Capture Configuration Change](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/75bb49ca-4db6-458a-b703-c1b57f9a0a70)

Vu que nous avons modifié le service Dovecot, il faut le redémarrer. 
Et nous pouvons voir que lors de la connexion, aucun message d'erreur n'apparaît et l'entièreté du processus se déroule correctement.
![Capture Dovecot Restart](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/2d3f4bcc-2240-484a-976a-98aab5db3d0b)

Et pour finir, lorsque je teste d'envoyer un mail, l'envoi se passe également comme prévu. (trame 43, 47, 49..)
![Capture Mail Send](https://github.com/DelimeThibault/DelimeThibault/assets/73597301/001d2060-7043-49ba-ab7b-417d2b87bb97)















