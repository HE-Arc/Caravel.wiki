# Caravel, l'app pour les élèves qui rament

Helper pour les élèves de la HE-arc
* Enregistrement des TE, projets, séries d'exercice
* Breakdown de la charge de travail par classe en vue semaine par semaine, avec dates de rendu
* Consultable par classe, possible de s'abonner à une classe, co-optage pour l'ajout des users à la classe
* Feature ++ : Consultable par les professeurs pour trouver la meilleur date de TE :-)

Liste des priorités : 

1. Gestion tâche et te 
2. Gestion des projets
3. Vue en semaine
4. Gestion utilisateur
5. Gestion des commentaires
6. Vue Upcoming
7. Gestion des notifications 


## Base de données
![image](https://user-images.githubusercontent.com/6802086/95925471-2291f100-0dba-11eb-87fe-b738b06da3de.png)
_Schéma relationnel Caravel_
Légende
* Les relations orangées correspondent à des modèles Caravel
* Les relations bleues correspondent aux lookup table pour les relations NxN

[autoincrement on two primary key](https://stackoverflow.com/questions/29431920/auto-increment-on-composite-primary-key) \
[Two primary key with Laravel](https://stackoverflow.com/questions/36332005/laravel-model-with-two-primary-keys-update)

## Schéma des routes 
![image](https://user-images.githubusercontent.com/6802086/95662647-bb193e80-0b38-11eb-8d88-8b89cd174612.png)

## Use case

[[image/UseCasev1.PNG]]
[[UseCaseCaravel.asta]]