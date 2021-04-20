![image](https://user-images.githubusercontent.com/6802086/115396328-224d3500-a1e5-11eb-8f75-4c05a7369787.png)

[Cliquez ici pour agrandir l'image](https://user-images.githubusercontent.com/6802086/115396328-224d3500-a1e5-11eb-8f75-4c05a7369787.png)

ElementType permet de définir le type d'objet à atteindre :
* Groupe
* Sujet
* Tâche
* Commentaire
* Question

l'ElementType est utilisé afin de gérer la généralisation les relations à tout type d'objets (listés plus haut). Typiquement pour gérer les abonnements aux différents objets (question, tâche, etc...) sans pour autant créer une table intermédiaire pour chaque type d'objet.

Pour le cas des notifications, il faut donc préciser le type de notifications possibles (NotificationType), cette liste est disponible sur la page
* [Système de notification](Système-de-notifications)

# Gestion des notifications

## Complexité scope de notification
Dans une premier temps les notifications seront réalisées de manière globale, l'utilisateur reçoit les notifications liées aux groupes dont il est membre.

Après discussion il a été proposé de scoper les notifications dans une relation parent-enfant, cette relation étant déjà présente entre les différentes entités. L'idée est, par exemple, de pouvoir marquer une tâche ayant des notifications non lues si un de ses enfants liés a été modifié ou si un enfant lui a été ajouté.

L'état actuel de la base de donnée permet de remonter des infos liés à un groupe (ou autre parent) car on a toujours au groupe via la successions des relations parents-enfants. Cependant il faut prendre en compte que le nombre de parents à remonter pour trouver le un type de parent (ici groupe id) est dépendant du type de donnée (tâche -> sujet -> groupe, commentaire -> question -> tâche -> sujet -> groupe) pour cette raison la requête SQL engendrée risque d'être lourde mais pas forcément complexe. Le tri ne peut se faire au niveau de Laravel car cela ferait remonter trop de données à trier. 

## Gestion des paramètres par défaut

### subscribed 
* Par défaut si aucune entrée n'est défini pour les sujets, les utilisateurs sont automatiquement abonnés
* 

## Problématique en suspens
* Gestion des clés primaires composites 


