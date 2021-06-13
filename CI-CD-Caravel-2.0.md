# Configuration du serveur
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

### Configuration de Nginx 
Dans un premier temps, il avait été choisit de séparer le backend et le frontend via deux sous domaine différent à savoir `http://srvz-ing-tb01.ing.he-arc.ch/` pour la partie frontend et `http://api.srvz-ing-tb01.ing.he-arc.ch/` mais après plusieurs test il semble que cela ne soit pas possible en tout cas en l'état, car le sous domaine api n'est pas redirigé sur notre serveur, il faudrait donc ajouter une entrée DNS supplémentaire. Afin de ne pas perdre trop de temps sur la partie configuration, il a été choisi en définitive de faire passer l'api sur une route spécifique c'est-à-dire `http://srvz-ing-tb01.ing.he-arc.ch/api`. La configuration suivante du nginx reflète ce dernier choix.

Nginx configuration
```
# Caravel conf

server {
  listen 80;
  index index.php index.html;
  root /var/www/caravel/backend/public;
  server_name srvz-ing-tb01.ing.he-arc.ch www.srvz-ing-tb01.ing.he-arc.ch;

  location / {
      root /var/www/caravel/frontend/dist;
      try_files $uri /index.html;
  }

  location /api {
      #rewrite ^/api/(.*)$ /$1 break;
      try_files $uri $uri/ /index.php?$query_string;
  }

  location ~ \.php$ {
      fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
      fastcgi_index index.php;
      fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
      include fastcgi_params;
  }
}
```

## Configuration du runners GitHub
Afin de lancer les actions sur notre serveur simplement, un runner github va être installé sur le serveur, ainsi des actions pourront directement être lancées depuis les actions github sur notre serveur de déploiement.

### Procédure 

#### Téléchargement

```bash
# Create a folder
mkdir actions-runner && cd actions-runner# Download the latest runner package
curl -o actions-runner-linux-x64-2.278.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.278.0/actions-runner-linux-x64-2.278.0.tar.gz# Extract the installer
tar xzf ./actions-runner-linux-x64-2.278.0.tar.gz
```

#### Installation 
```bash
# Create the runner and start the configuration experience
./config.sh --url https://github.com/HE-Arc/Caravel --token ABT4VJWJNIXYQ44B4OABZBLAYXFTY# Last step, run it!
# Create a service
sudo ./svc.sh install
# start service
sudo ./svc.sh start
```





