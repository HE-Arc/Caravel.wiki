La construction des notifications au niveau de Laravel sera basée sur la documentation suivante : 

* [Laravel notifications](https://laravel.com/docs/8.x/notifications)

## Canal de distribution
Les différents canaux de distribution seront : 

* PWA / interne 
* Email

## Déclenchement des notifications 
La liste exhaustive des actions qui peuvent déclencher une notification

* Ajout d'une tâche
* Modification d'une tâche
* Suppression d'une tâche 
* Ajout d'une question dans une tâche
* Ajout d'un commentaire si abonné ou si auteur
  * (par défaut si un utilisateur répond à une question ou s'il est auteur, il devient automatiquement abonné)
* Demande d'ajout au groupe
* Accepté dans un groupe
* Refusé d'un groupe

(De manière sous jacente il faut que l'utilisateur ne se soit pas désabonné de l'élément en question pour recevoir la notification)

Les différentes notifications seront paramétrable depuis le compte de l'utilisateur 

![image](https://user-images.githubusercontent.com/6802086/113505354-86fa6580-953e-11eb-8eaf-ce3290dca0f9.png)



# Référence pour l'implémentation 
* https://medium.com/@n11sh1/how-to-build-pwa-w-vue-cli-3-service-workers-add-to-home-screen-push-notifications-b519c49e142d
* https://gist.github.com/echr/a1195e083e6ff4f980698fa06ebfefc3

Utilisation de [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)

