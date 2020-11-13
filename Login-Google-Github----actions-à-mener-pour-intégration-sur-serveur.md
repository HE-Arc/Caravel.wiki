1. Dans le fichier .env :

GOOGLE_CLIENT_ID=817537211033-pi94pucbqlt615fc8h12ab33q291jes5.apps.googleusercontent.com

GOOGLE_CLIENT_SECRET=FD5LEkkR1MOmAj3f4IESiXz7 (à regénérer)

GOOGLE_REDIRECT=/callback?name=google


GITHUB_CLIENT_ID=67fe23a8ca471359b43b

GITHUB_CLIENT_SECRET=ca3171c596964ca6c6313d4738a66d09f837315f (à regénérer)

GITHUB_REDIRECT=/callback?name=github

---------------------------------------------------------
2. Modifier les addresses de callback dans github et google : 

https://console.developers.google.com/apis/credentials?project=caravel-295412 

https://github.com/settings/applications/1413527

-----------------------------------------------------------
3. Ajout du certficat cacert.pem dans C:\Program Files (x86)\EasyPHP-Devserver-17\eds-binaries\php\php7410vc15x86x200322145618\extras\ssl
-----------------------------------------------------------