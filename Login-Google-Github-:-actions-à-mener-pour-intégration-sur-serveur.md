1. Dans le fichier .env :

GOOGLE_CLIENT_ID=********

GOOGLE_CLIENT_SECRET=********

GOOGLE_REDIRECT=/callback?name=google


GITHUB_CLIENT_ID=********

GITHUB_CLIENT_SECRET=*********

GITHUB_REDIRECT=/callback?name=github

---------------------------------------------------------
2. Modifier les addresses de callback dans github et google : 

https://console.developers.google.com/apis/credentials?project=caravel-295412 

https://github.com/settings/applications/1413527

-----------------------------------------------------------
3. Ajout du certficat cacert.pem dans C:\Program Files (x86)\EasyPHP-Devserver-17\eds-binaries\php\php7410vc15x86x200322145618\extras\ssl
(pas utile sur le serveur dans notre cas)
-----------------------------------------------------------