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
Les deux projets seront sur le même serveur, à l'aide de nginx on va simplement rediriger les entrée qui viennent de XXX.XX sur le frontend et les entrées qui arrivent sur api.XXX.XX sur le backend.

frontend
```
# VueJs conf

server {
  listen 80;
  index index.html;
  server_name srvz-ing-tb01.ing.he-arc.ch www.srvz-ing-tb01.ing.he-arc.ch;

  location / {
      root /var/www/caravel/frontend/dist;
      try_files $uri /index.html;
  }
}
```

backend
```
  GNU nano 4.8                            backend.conf
# backend conf

server {
    listen 80;
    root /var/www/caravel/backend/public;
    index  index.php index.html index.htm;
    server_name  api.srvz-ing-tb01.ing.he-arc.ch www.api.srvz-ing-tb01.ing.he-arc.ch;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosiff";

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```



