# Base de données PostgreSQL

Le service PostgreSQL n'est pas contenairisé en raison de la persistance des données. Il est installé en direct sur le serveur

Ajout du repository PostgreSQL pour accéder à chaque version :

`root#> nano /etc/apt/sources.list.d/pgdg.list    
root#> deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main    
root#> wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -    
root#> apt-get update`  

Installation de la dernière 9 (9.6). La version 10 n'est pas encore testée avec l'application :
`root#> apt install postgresql-9.6`  

Changement des mots de passe utilisateur PostgreSQL
`root#> su - postgres` 
`root#> su - postgres` 

