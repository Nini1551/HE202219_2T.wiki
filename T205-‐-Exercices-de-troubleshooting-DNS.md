HUYBRECHTS Louis, 2TL1  
Pour les différentes situations, j'assume que les serveurs DNS et le serveur DHCP sont lancés.

# Situation 1

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  

## Collecte des symptômes

Tout d'abord, depuis le poste "Client-1", j'ai essayé de rentrer en contact avec Internet via l'adresse url www.google.com avec la commande **ping** qui vérifie la connectivité entre 2 machines. Ca n'a pas fonctionné, l'outil invoque le message "Temporary failure in name resolution" qui indique un problème au resolveur.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/01ping_8_8_8_8.png)  
    
Toujours avec la commande ping, je décide d'utiliser maintenant comme paramètre, non pas une adresse url DNS mais l'adresse IP du serveur DNS de Google. Là, la connexion fonctionne bien.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/01ping_wwwgooglecom.png)    
  
Avec la commande **dig**, qui vérifie si un résolveur DNS arrive bien à retrouver une adresse url, j'essaye de contacter l'adresse url www.google.com via notre résolveur à l'adresse 192.168.0.1.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/dig_google.png)    
  
Ainsi, j'observe que, depuis le client, j'arrive à entrer en contact avec Internet via une adresse IP mais pas un nom DNS. De plus, via la commande dig, j'ai observé que, en passant par l'adresse ip du résolveur (192.168.0.1), le résolveur arrive à contacter le serveur DNS de google via l'adresse url www.google.com.

De plus, en utilisant **Wireshark**, un logiciel permettant de tracer et analyser toute requête sur le réseau, j'aperçois dans les informations partagée au client par le serveur DHCP l'absence d'un service DNS.
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/wireshark.png) 

## Description du problème 

Le problème vient donc bien de la reconnaissance du résolveur par le DHCP. Le résolveur fonctionne puisque, en passant par la commande dig, on a pu entrer en contact avec le serveur DNS de www.google.com mais le client n'arrive pas à communiquer avec le résolveur puisque la commande ping n'y fonctionne pas avec une adresse url DNS.  
  
En vérifiant dans le fichier de configuration du serveur DHCP (etc/dhcp/dhcpd.conf), j'observe l'absence de lien avec le résolveur. En fournissant une adresse ip à un client, le serveur DHCP ne fournit pas l'adresse du résolveur. Il est ainsi impossible au client de contacter le résolveur.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/dhcpdconf.png)  
  
## Proposition de solution

Il suffit donc d'indiquer au serveur DHCP (toujours dans le fichier etc/dhcp/dhcpd.conf) l'adresse du résolveur avec la ligne 'option domain-name-servers 192.168.0.1'.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/dhcpdconf_resolu.png)    
  
Ensuite, pour vérifier la résolution, on retourne sur le client. Après avoir fait une nouvelle demande au serveur DHCP (_dhclient -r_ pour effacer son adresse ip et _dhclient_ pour en redemander une au serveur DHCP), on demande au client de contacter l'url www.google.com. Maintenant, le client a un accés à Internet via des requêtes DNS.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation1/ping_resolution.png)    

# Situation 2

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise. Je reçois bien une réponse qui ne comprend aucune erreur.

## Collecte des symptômes
Tout d'abord, depuis le poste "Client-1", je teste la connexion à Internet via la commande **ping** vers l'url www.google.com : elle se fait sans problèmes.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/ping_google.png)  
  
Ca fait, je veux contacter le serveur DNS de l'intranet. Tout d'abord je le fais, toujours avec l'outil **ping**, via l'adresse ip du named serveur DNS soa (192.168.0.2), la connexion parvient toujours.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/ping192_168_0_2.png)  
  
Je dois donc contacter le serveur soa via l'adresse DNS. Pour ce, je vais voir la configuration du domaine sur le serveur même (etc/bind/formation.lab) où je trouve l'adresse DNS "soa.formation.lab".  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/formationlab.png)  
  
Or, quand j'essaye l'outil ping via cette adresse sur le poste du client, ce service n'est pas reconnu.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/ping_soaformationlab.png)  
  
Pour plus d'informations, j'utilise la commande **nslookup** qui permet de récupérer les adresses ip d'un domaine via son nom DNS. Quand je fais la commande avec le nom de domaine _formation.lab_ et le nom du named serveur _soa.formation.lab_, le résolveur ne les trouve pas via l'erreur NXDOMAIN. Cette erreur signifie que le domaine n'existerait pas.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/nslookup.png)  
  
## Description du problème

Le problème vient ici du named serveur DNS (soa) du domaine internet formation.lab et plus particulièrement, il n'est pas reconnu par le résolveur DNS. En effet, je le démontre par le fait qu'on puisse connecter Internet mais aussi le serveur soa via son adresse ip depuis le client.

En observant la configuration du résolveur (etc/bind/named.conf), on voit l'absence total de lien avec les zones du domaine formation.lab. Sans ce lien, le résolveur est incapable de contacter l'intranet.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/resolver_namedconf1.png)  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/resolver_namedconf2.png)  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/resolver_namedconf3.png)  
  
## Proposition de solution
La solution est donc simplement de rajouter la zone formation.lab dans le fichier de configuration du résolveur (etc/bind/named.conf) qui reprend, entre autre, l'adresse ip du named serveur DNS soa. Je propose aussi de rajouter la zone inverse, qui permettra de récupérer les noms DNS via les adresses ip du domaine formation.lab.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/zone_formation.png)  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/reverse.png)  
  
Je redémarre ensuite le résolveur avec la commande **named -g**. Enfin, sur le poste du client, contacter le serveur soa.formation.lab fonctionne bien. L'erreur venait donc bien du résolveur sur lequel le named serveur n'était pas configuré.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation2/ping_formationlab_solution.png)  

# Situation 3
L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

## Collecte des symptômes
Tout d'abord, depuis le poste "Client-1", je teste la connexion à Internet via la commande **ping** vers l'url www.google.com : elle se fait sans problèmes.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/ping_google.png)  
  
Ca fait, je veux contacter le serveur DNS de l'intranet. Tout d'abord je le fais, toujours avec l'outil **ping**, via l'adresse ip du named serveur DNS soa (192.168.0.2), la connexion parvient toujours.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/ping192_168_0_2.png)  
  
Je dois donc contacter le serveur soa via l'adresse DNS. Pour ce, je vais voir la configuration du domaine sur le serveur même (etc/bind/formation.lab) où je trouve l'adresse DNS "soa.formation.lab" et du serveur web "www.formation.lab".  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/formationlab.png)  
  
Or, quand j'essaye l'outil ping via cette adresse sur le poste du client, ce service n'est pas reconnu.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/ping_formationlab.png)  
  
Pour plus d'informations, j'utilise la commande **nslookup** qui permet de récupérer les adresses ip d'un domaine via son nom DNS. Quand je fais la commande avec le nom de domaine _formation.lab_ et le nom du named serveur _soa.formation.lab_, le résolveur ne les trouve pas via l'erreur SERVFAIL. Cette erreur signifie que le domaine existe bien mais n'amène pas une réponse valide.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/nslookup.png)  

## Description du problème

Ici, le problème vient d'une erreur du named serveur DNS soa.formation.lab. En effet, l'erreur SERVFAIL signifie que les domaines formation.lab et www.formation.lab existant bien mais que le serveur ne renvoie pas une réponse valide. Pour vérifier cela, je vérifie la zone formation.lab (etc/bind/formation.lab) avec la commande **named-checkzone** sur le named serveur. Il y a en effet des erreurs dans la rédaction de la zone.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/namedcheckzone.png)  

## Proposition de solution

Il faut donc corriger la zone formation.lab (etc/bind/formation.lab). L'erreur était simplement les noms DNS qui n'étaient pas complet : en effet, il manquait le point final aux noms _soa.formation.lab_ ainsi que le nom complet _mail.formation.lab.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/formationlab_correction.png)  
  
Enfin, il suffit de redémarrer le named serveur avec la commande **named -g** pour pouvoir tester de contacter le serveur web _www.formation.lab_ depuis le client. Dorénavant, ça fonctionne.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/DNS/situation3/ping_formationlab_correction.png)
