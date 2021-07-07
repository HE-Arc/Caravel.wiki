Les résultats font suite à l'issue #197 : https://github.com/HE-Arc/Caravel/issues/197

Il y a eu au total 6 personnes interrogées dans le cadre de ce user test, les résultats des différents retours données par les utilisateurs sont décrits dans le paragraphe qui suit, il s'agit essentiellement de données brutes.

## Retours 
### Personne 1 
Test réalisé de manière informel

### Personne 2
* Création d'une tâche -> sujet : lorsqu'on tape les premières lettres du sujet, le sujet n'est pas sélectionnable par un "Enter" ou un "tab" l'élément créer "XXX" apparait en premier
* Création d'une tâche -> sujet : il n'est pas évident de voir qu'il est possible de créer un sujet directement depuis la tâche
* Création d'une tâche -> privé : "Cette tâche est privée" n'est pas assez clair
* Filtre des tâches : les tâches filtrées apparaissent d'un coup, on ne saisit pas clairement si le chargement a été effectué
* Commentaire -> fil de réponse : affichage peu clair, tab trop petit. 
* Question -> résolution : le bouton est peu clair
* Ajout de groupe : sur la page d'ajout de groupe, seul le mot "Recherche" apparait, ce qui n'induit pas efficacement le fait qu'il s'agit d'une recherche qui permet de créer aussi un groupe

### Personne 3
* Création d'une tâche : n'a pas trouvé directement le bouton d'ajout, s'attendait à ce que l'ajout depuis le calendrier soit possible
* Le bouton de réaction n'est pas assez clair.
* Les boutons d'actions dans les questions/commentaires sont petits
* Les champs obligatoires ne sont pas évidents

### Personne 4
* Le bouton "ajouter" à coté du filtre de recherche induit que le texte tapé dans la recherche sera utilisé en cliquant sur ajouter : ce n'est pas le cas , c'est perturbant
* Création d'une tâche -> sujet : ajout depuis la tâche n'est pas évident
* Création d'une tâche -> privé : "Cette tâche est privée" n'est pas assez clair
* Le bouton de réaction n'est pas assez clair.
* Dans le recherche de groupe, celle-ci apparait vide au début si on met du texte et qu'on l'enlève des groupes apparaissent
* Quitter le groupe n'est pas intuitif

### Personne 5
* Champs obligatoires pas évident dans les formulaires
* Création d'une tâche -> sujet : ajout depuis la tâche n'est pas évident
* La modal de confirmation ne se déclenche pas sur la touche "Enter"

### Personne 6 
RAS

## Bugs remontés
* La description est optionnelle
* Vérifier que le groupe est en softdelete
* La page 404 devrait faire un replace et non un push
  * Actuellement ne permet pas le retour sur la page précédente
* Lorsqu'il y a une erreur dans le groupe (titre trop court) le stepper ne s'affiche pas en rouge, il est alors difficile de voir qu'il y a une erreur
* Les notifications en prennent trop de temps à s'envoyer, le traitement de la requête prend alors du temps 
* Les uploads d'avatar (user ou group) ne marchent pas correctement
* Un groupe privé ne peut pas être créée
* Le liens dans le helper du markdown fait rafraichir la page ce qui cause une perte des données sur la page courante (formulaire)
* Lorsque les tâches sont filtrées et que l'on clique sur une tâche, le retour sur la liste des tâches réinitialise le filtre cependant les tâches sont toujours filtrées 
* Problème de connexion, lorsqu'on souhaite se connecter il arrive parfois qu'on soit rediriger en boucle sur la page de login alors que la connexion semble s'être effectuée sans souci.
* Il est possible de faire de l'injection XSS à travers la preview du plugin markdown 

