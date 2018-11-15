# Base de données PostgreSQL

Le service PostgreSQL n'est pas contenairisé en raison de la persistance des données. Il est installé en direct sur le serveur

Ajout du repository PostgreSQL pour accéder à chaque version :

`:> nano /etc/apt/sources.list.d/pgdg.list`  
`:> deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main`  
`:> wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`  
`:> apt-get update`  

Installation de la dernière 9 (9.6). La version 10 n'est pas encore testée avec l'application :
`:> apt install postgresql-9.6`  

