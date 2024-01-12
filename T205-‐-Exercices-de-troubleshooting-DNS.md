# Situation 1
L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  
## Collecte des symptômes

Tout d'abord, depuis le poste "Client-1", j'ai essayé de rentrer en contact avec Internet via l'adresse url www.google.com avec la commande **ping** qui vérifie la connectivité entre 2 machines. Ca n'a pas fonctionné, l'outil invoque le message "Temporary failure in name resolution" qui indique un problème au resolveur.  
  
    
Toujours avec la commande ping, je décide d'utiliser maintenant comme paramètre, non pas une adresse url DNS mais l'adresse IP du serveur DNS de Google. Là, la connexion fonctionne bien.  
  
  
Avec la commande **dig**, qui vérifie si un résolveur DNS arrive bien à retrouver une adresse url, j'essaye de contacter l'adresse url www.google.com via notre résolveur à l'adresse 192.168.0.1.  
  
  
Ainsi, on observe que, depuis le client, on arrive à entrer en contact avec Internet via une adresse IP mais pas un nom DNS. De plus, via la commande dig, on a observé que, en passant par l'adresse ip du résolveur (192.168.0.1), le résolveur arrive à contacter le serveur DNS de google via l'adresse url www.google.com.

## Description du problème 

Le problème vient donc bien de la reconnaissance du résolveur par le DHCP. Le résolveur fonctionne puisque, en passant par la commande dig, on a pu entrer en contact avec le serveur DNS de www.google.com mais le client n'arrive pas à communiquer avec le résolveur puisque la commande ping n'y fonctionne pas avec une adresse url DNS.  
  
En vérifiant dans le fichier de configuration du serveur DHCP (etc/dhcp/dhcpd.conf), on observe l'absence de lien avec le résolveur. En fournissant une adresse ip à un client, le serveur DHCP ne fournit pas l'adresse du résolveur. Il est ainsi impossible au client de contacter le résolveur.  
  
  
## Proposition de solution

Il suffit donc d'indiquer au serveur DHCP (toujours dans le fichier etc/dhcp/dhcpd.conf) l'adresse du résolveur avec la ligne 'option domain-name-servers 192.168.0.1'.  
  
  
Ensuite, pour vérifier la résolution, on retourne sur le client. Après avoir fait une nouvelle demande au serveur DHCP (_dhclient -r_ pour effacer son adresse ip et _dhclient_ pour en redemander une au serveur DHCP), on demande au client de contacter l'url www.google.com. Maintenant, le client a un accés à Internet via des requêtes DNS.  
  

# Situation 2
L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise. Je reçois bien une réponse qui ne comprend aucune erreur.

# Situation 3
Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.
