HUYBRECHTS Louis 2TL1  
Pour les différentes situations, j'assume que les serveurs DNS ainsi que le serveur DHCP sont lancés et que dovecot et pstfix sont activés sur le serveur mail.
  
# Situation 1
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.  

## Collecte des symptômes
Tout d'abord, sur le poste "client-1", je me connecte en tant qu'utilisateur toto avec la commande **su**, qui sert à changer d'utilisateur. Avec **mutt**, un utilitaire facilitant la création et l'envoi de mail, j'écris un mail à l'utilisateur tutu et j'essaye de lui envoyer. Comme prévu, l'envoie échoue et clame l'échec de la session SMTP, que l'adresse du destinataire est rejetée et que l'accès est bloqué.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/mutt_fail.png)  
  
Je fais la même chose sur le poste "client-2", cette fois-ci pour l'utilisateur tutu. La même chose ce produit, à l'envoi du mail ayant comme destinataire toto est rejeté avec la même erreur. Le protocole SMTP est arrêté.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/mutt_fail2.png)  
  
Afin de vérifier que le service fonctionne bien, à l'aide de la command **ping** qui permet de vérifier la bonne connexion avec un service et/ou une machine, je tente de rentrer en contact avec le nom DNS mail.formation.lab avec les deux postes clients. Ca fonctionne dans chaque cas.
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/ping_mail1.png)  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/ping_mail2.png)  
  
Je vérifie alors les processus qui sont en train de fonctionner avec la commande **ps -A**. Or on voit bien que le protocole SMTP postfix, qui sert à l'envoi de mail et normalement présent au port 587, est absent.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/psA_fail.png)

## Description du problème
Le problème vient bien ici d'un soucis de configuration du service SMTP/postfix sur le serveur mail.formation.lab car la connexion peut se faire avec le serveur er les clients sont capables de lancer l'utilitaire mutt. En effet, en regardant le fichier de configuration du service postfix (etc/postfix/main.cf), on observe une erreur dans l'adresse ip du résolveur.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/postfix_maincf_fail.png)  

## Proposition de solution  
Je corrige dans le fichier de configuration du service postfix du serveur mail (etc/postfix/main.cf) l'adresse du résolveur (de 182.168.0.1 à 192.168.0.1) puis je redémarre le service postfix avec la commande **postfix reload**. Ensuite j'envoie, avec succés, un mail avec le poste "client-1" et l'utilisateur toto à l'utilisateur tutu.  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/postfix_maincf_correction.png)  
![](https://github.com/Nini1551/HE202219_2T/blob/main/troubleshooting/mail/situation1/mutt_send.png)  

# Situation 2

## Collecte des symptômes
Les employés se plaignent de ne pas savoir consulter leurs mails via mutt.

## Description du problème

## Proposition de solution