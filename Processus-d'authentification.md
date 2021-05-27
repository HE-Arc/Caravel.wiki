## Authentification
Cette partie concerne le processus d'authentification de l'utilisateur au sein de caravel

### Passport vs Sanctum 
TODO

### LdapRecord vs Adldap2 
TODO

### LdapRecord
Step 
* Enable ldap in php.ini

#### Pour l'environnement de dev 
* LDAP de test https://github.com/rroemhild/docker-test-openldap
  * docker run -d --rm -p 10389:10389 -p 10636:10636 rroemhild/test-openldap

Documentation 
* https://www.twilio.com/blog/build-restful-api-php-laravel-sanctum
* https://ldaprecord.com/docs/laravel/v2/auth/database/configuration/#introduction