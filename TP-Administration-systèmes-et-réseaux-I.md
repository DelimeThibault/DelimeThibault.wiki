# TP2 Découverte de Wireshark

## 5. Filtres

* Point 4: Affichez les message DNS véhiculés dans des datagrammes UDP.
	```udp.port == 53```.


* Point 1: Affichez les trames envoyées par votre machine, sur base de sa ou ses adresses IP.
	```ip.src == [adresse_IP]```.

* Point 2 : Affichez les segments TCP dont le port destination est le port 80/http.
        ```tcp.dstport == 80```.

* Point 3 : Lancez un ping, puis affichez tous les paquets correspondant aux ICMP Echo Request.
        ```icmp.type == 8```.  
Ce filtre se concentre sur les paquets ICMP de type 8, qui correspondent aux ICMP Echo Request.
	
* Ethernet II est dans la couche **Liaison de données** qui est la **deuxième couche** du modèle OSI.

# TP3 Découverte de TCP






