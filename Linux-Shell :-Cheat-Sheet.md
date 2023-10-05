# Linux Shell : Cheat Sheet
  
## Manipulation de fichiers
* **ls** [REPERTOIRE] : affiche la liste des fichiers dans un répertoire 
> * **-a** : affiche les fichiers cachés (.)
> * **-l** : affiches le propriétaire des fichiers
* **touch** FICHIER : créer un fichier
* **mkdir** REPERTOIRE : créer un répertoire
* **mv** SOURCE DESTINATION : déplace un fichier
* **rm** FICHIER/REPERTOIRE : supprime un fichier
> * **-d** : supprime un répertoire vide
> * **-r** : supprime tous les fichiers d’un répertoire
* **grep** PATTERN FICHIER : affiche les lignes comprenant un certain pattern d’un fichier
* **cd** REPERTOIRE : change le répertoire actuel
* **pwd** : affiche le répertoire actuel
* **cp** SOURCE DESTINATION : copie un fichier ou un répertoire
> * **-r** : copie aussi le contenu d’un répertoire
* **echo** MESSAGE : affiche un texte
* **cat** FICHIER : affiche le contenu d'un fichier
* **vi** FICHIER : ouvre un fichier sous l’utilitaire d’écriture VIM
> * **[I]** : éditer le fichiers
> * **[ESC]** : revenir au menu
> * **[W]** : sauvegarder le fichier
> * **[Q]** : quitter l’éditeur
* **tail** FICHIER : affiche la dernière ligne d’un fichier
> * **-n** N : affiche les n dernières lignes d’un fichier 
* **head** FICHIER : affiche la première ligne d’un fichier
> * **-n** N : affiche les n premières lignes d’un fichier 
* **man** COMMANDE : affiche l'aide de la commande
  
## Utilisateur
* **adduser** UTILISATEUR : ajoute un utilisateur au système
* **addgroup** GROUPE : ajoute un groupe au système
* **chown** UTILISATEUR FICHIER : change l’utilisateur propriétaire d’un fichier
* **chgrp** GROUPE FICHIER : change le groupe propriétaire d’un fichier
* **umask** MASQUE : change le masque d’autorisation par défaut à la création des fichiers
* **chmod** MODE FICHIER : change le masque d'autorisation d'un fichier
> * **MASQUE** : utilisateur (**u**) / groupe (**g**) / autre (**o**) ⇒ lecture (**+4**) / écriture (**+2**) / exécution (**+1**)
* **who** : affiche les utilisateurs du systèmes
* **whoami** : affiche l’utilisateur actuel du système
  
## Opérateurs
> * COMMANDE **>** FICHIER : écrit le résultat de la commande dans un fichier (écrase le contenu du fichier)
> * COMMANDE **>>** FICHIER : écrit le résultat de la commande dans un fichier (ajoute au contenu du fichier)
> * COMMANDE **<** FICHIER : utilise le contenu d’un fichier comme paramètre de la commande
> * COMMANDE1 **|** COMMANDE2 : applique le résultat de la 1re commande comme paramètre à la 2e commande
> * COMMANDE1 **&&** COMMANDE2 : exécute la 2e commande si la 1re ne produit pas d’erreurs
  
## Processus
* **ps** : affiche les processus actifs sur le système
> * **-e** : affiche les processus en utilisant la syntaxe standard
> * **-ejH** : affiche un arbre des processus actifs sur le système
* **kill** PROCESSUS_ID : arrête un processus
> * **-s** [SIGNAL] : envoie un certain signal (une action) au processus
> * **-l** : affiche la liste des signaux possibles
  
## Installation de programmes
* **sudo** COMMANDE : exécute une commande en tant qu’administrateur
* **apt** : 
> * **install** PACKAGE : installe un package
> * **update** PACKAGE : met à jour un package
> * **list** : affiche une liste de tous les packages installés sur le système et de leur version
  
## Utilitaires réseau
* **ifconfig** : affiche les informations réseaux du système
* **ip addr** : affiche les adresses ip des interfaces du système
* **ping** IP_ADRESSE : envoie une requête à une interface
> * **-i** INTERVALLE : sépare chaque paquet par un intervalle de temps
* **arp** : affiche la table ARP du système (ensemble des adresses MAC contenu dans la machine)
* **route** : affiche la table de routage disponible du système
* **traceroute** HOST: affiche la liste des réseaux nécessaire au ping entre le système et l’interface ciblé
* **netstat** : affiche les connections réseaux, la table de routage, les statistiques interfaces et d’autres statistiques
  
## Connexion à distance et transferts de fichiers
* **telnet** HOST : établit une connexion TELNET avec une interface distante
* **ssh** HOST : établit une connexion SSH avec une interface distante ; une connexion plus sécurisée et cryptée lorsque elle est utilisée dans un réseau non-sécurisé.
* **scp** [[UTILISATEUR@IP_SOURCE](mailto:UTILISATEUR@IP_SOURCE)] SOURCE [[UTILISATEUR@IP_DESTINATION](mailto:UTILISATEUR@IP_DESTINATION)] DESTINATION : copie un fichier sur des machines distantes (transfert de fichiers)
* **sftp** [[UTILISATEUR@IP_SOURCE](mailto:UTILISATEUR@IP_SOURCE)] SOURCE [[UTILISATEUR@IP_DESTINATION](mailto:UTILISATEUR@IP_DESTINATION)] DESTINATION : copie un fichier sur des machines distantes (transfert de fichiers) via un programme interactif
  
## Fichiers de configuration
* **/etc** : configuration du système (répertoire)
* **/etc/networks** : réseaux connus
* **/etc/hosts** : adresses DNS (les noms d’hôtes connus par le système)
* **/etc/host.conf** : options de configuration de la librairie standard de C sur le système
* **/etc/resolv.conf** : options de configuration de la gestion DNS du système
* **/etc/services** : liste des services, de leur port, du protocole utilisé et d’informations supplémentaires
* **/etc/sysconfig** : scripts et fichiers de configuration du système (répertoire)
* **/etc/default** : configuration par défaut du système
* **/etc/default/useradd** : configuration par défaut des utilisateurs à leur création
* **/etc/passwd** : attributs des utilisateurs                 
* **/etc/shadow** : attributs confidentiels des utilisateurs (mots de passe)
* **/etc/group** : attributs des groupes d’utilisateurs  
* **/etc/fstab** : informations statiques du système (système des fichiers, points de montage, options de montage)
* **/etc/rsyslog.conf** : règles des journaux de requête et des permissions au sein du système
* **/etc/sudoers** : permissions accordées à la commande « sudo »
  
## Logs
* **/var/log** : journaux de requêtes (log) du système
* **/var/log/messages** : messages globaux du système
  
## Gestion de services
* **systemctl** COMMANDE : exécute une commande en contrôlant le système systemd et gère le gestionnaire de services
* **systemctl list-unit-files** : liste l’ensemble des fichiers du système
> * **--type** TYPE : liste uniquement les fichiers d’uncertain type
* **systemctl start** SERVICE : démarre une unité ou un service au sein du système
* **xxx.target** : fichier qui comprend un groupe de plusieurs unités ou services ; permet de cibler des groupes entier d’unité d’un coup