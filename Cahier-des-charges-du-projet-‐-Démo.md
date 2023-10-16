# Cahier des charges : Plateforme de Gestion de sites web (15/10/23)

## Contexte
La cliente, Mme DURANT Géraldine est développeuse fullstack depuis plus de 10 ans.  
Au sein de sa fonction, elle gère le développement, la mise en production et la maintenance de sites web pour de petites et très petites entreprises. Or elle n'arrive plus à gérer efficacement cette dernière par manque de temps et de centralisation des hébergeurs de ses différents sites web. Pour ce, la cliente a imaginé une solution qu'il faudrait développer. Par manque de temps, elle préfère passer par de la sous-traitance via le prestataire, HUYBRECHTS Louis, afin de développer son idée.

## Objectifs
Le produit doit constituer en une plateforme mise à la disposition constante de la cliente. Celle-ci doit pouvoir gérer l'intégralité des sites sur lesquelles elle travaille; disposer de moyen de debug en cas d'erreur et être notifiée si une erreur affecte un de ses sites.  
La demande n'englobe que le développement de la plateforme et pas sa maintenance qui sera directement gérée par la cliente.
Le produit fini doit être fournit au client et déployé pour, au plus tard, la seconde moitié de décembre 2023

## Profil de l'utilisatrice
Le site ne sera utilisé que par la cliente, DURANT Géraldine, développeuse fullstack expérimentée.

## Fonctionnalités
### Dashboard
* La page d'accueil de la plateforme consiste en une dashboard listant l'entièreté des sites sur lesquelles la cliente travaille ainsi qu'un indicateur de leur état. Les différents états seront joignable/fonctionnel, à peine suffisamment performant et en panne. 
* La liste du dashboard est gérable: la cliente doit pouvoir rajouter et retirer les sites comme elle le souhaite. 
* Si un site est non-fonctionnel, le dashboard fournit des indices sur ce qui pose problèmes comme des indicateurs de performances (par exemple, temps de chargement de la page) et de moyens de voir si l'erreur vient du code, des serveurs ou de la connectivité ip via le numéro de l'erreur renvoyée. 

### Interface Debug
* Conjointement à la dashboard, la plateforme présente une interface en ligne de commandes directement lié au site sélectionné afin de pouvoir y investiguer rapidement et efficacement.
* L'interface doit être adapté à l'entièreté des sites maintenus par la cliente malgré leur types différents comprenant des sites statiques, des CMS ou des sites dynamiques sur mesure.
* L'interface doit pouvoir permettre de gérer tous les tests bien qu'ils soient différents pour chacun des sites.
* L'interface fournit via des commandes des informations sur l'état de chaque site et des aides à la maintenance tels que les tests à appliquer, les données à conserver sur les historiques des performances et des disponibilités

### Notifications
* En cas d'erreur sur un des sites, l'utilisateur doit être notifié d'un mail du type de l'erreur et du site concerné directement sur son poste de travail principal.
* En cas de panne d'un site, l'utilisateur doit être notifié du type de l'erreur et du site concerné via un SMS directement sur son téléphone portable.

## Contraintes 
Pour faciliter le travail de maintenance de la plateforme par la cliente, le développement backend doit se faire en langages qu'elle connait et maitrise. Le backend est écrit en Python et le développement frontend toujours en Python via le framework Django.  
  
L'interface de debug doit être sous-forme de ligne de codes, toujours par préférence de la cliente.

## Exigences non-fonctionnelles
* La dashboard affiche ou non certaines informations des sites internet en fonction des préférences de l'utilisateur via un menu de paramétrages.
* L'interface de debug en ligne de commandes est paramétrables en fonction des préférences de l'utilisateur (couleur du fond et du texte, taille de la police, ...)
* Les notifications sont activées ou non en dehors des horaires de travail (la nuit et/ou les week-ends) en fonction des préférences de l'utilisateur via un menu de paramétrages.

## Budget
Pour la facturation, elle est au prix horaire de 38€ HTVA. 
Le nombre d'heures de travail estimées est calculé ainsi :  
* Planification : 35h
* Conception : 65h
* Développement : 30h
* Test & Déploiement : 45h
Pour un total estimé de 175h et 6650€ HTVA.  
Ces estimations ne sont pas définitives et ne sont là que pour donner une idée.

## Gestion du projet
Le projet sera mis en place via l'approche Agile et plus particulièrement la méthode SCRUM.  
Un premier MVP sera présenté à la fin de la phase 1 englobant une première direction artistique, la dashboard et l'interface de debug par défaut. La dashboard MVP présentera seulement cinq sites à définir parmi ceux proposés par la cliente et seulement leur état (fonctionnel ou non). L'interface de debug sera
 
Le projet étant réparti sur 8 semaines, nous proposons la répartition suivante : 
* **Phase 1** : Identification des besoins du client (semaine 1)
* **Phase 2** : Analyse et Conception de la plateforme (semaine 2 et 3)  
* **Phase 3** : Développement de la plateforme (semaine 4)
* **Phase 4** : Test de l'outil et déploiement à la cliente (semaine 5 et 6)
  
Pour les réunions avec la cliente, nous proposons la répartition suivante : 
* **Phase 1** : Une première de 2-3h le premier jour puis des séances de questions-réponses de 30min-1h tous les jours / les deux jours.
* **Phase 2** : Deux réunions d'1h-1h30 par semaine
* **Phase 3** : Deux réunion de 30min-1h (une au milieu du développement et une à la fin)
* **Phase 4** : Deux réunions d'1h par semaine
  
Nous proposons des comptes-rendus quotidiens de l'avancée synthétique ou technique de l'évolution du projet en fonction des préférences de la cliente.