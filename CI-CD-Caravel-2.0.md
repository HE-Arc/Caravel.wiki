# 
abstract

## Configuration du serveur
Le déploiement automatique ne va s'occuper que de mettre les données de l'application à jour, elle ne s'occupera pas de la configuration totale du serveur qui nécessite plusieurs composants indépendants (npm, nginx, composer, php, mariadb, etc...). Il faut donc s'atteler à créer une configuration minimale du serveur pour accueillir notre notre backend ainsi que ntore frontend. 


```bash
#Server database mariadb
sudo apt install mariadb-server

# NPM pour VueJs
sudo apt install npm 


# PHP et de ses dépendances
sudo apt install php7.4 libapache2-mod-php7.4 php7.4-curl php-pear php7.4-gd php7.4-dev php7.4-zip php7.4-mbstring php7.4-mysql php7.4-xml curl php7.4-ldap -y

# Composer pour les dépendances php
sudo apt install composer
```

### Configuration de la DB Mariadb
```sql 
CREATE DATABASE Caravel;

grant all privileges on Caravel.* TO 'Caravel'@'localhost' identified by 'PLACERHOLDER_PASSWORD';

flush privileges;
```

### configuration de Nginx 

