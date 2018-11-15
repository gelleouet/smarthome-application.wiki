# Base de données PostgreSQL

Le service PostgreSQL n'est pas contenairisé en raison de la persistance des données. Il est installé en direct sur le serveur

Ajout du repository PostgreSQL pour accéder à chaque version :

`root#> nano /etc/apt/sources.list.d/pgdg.list`     
`root#> deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main`    
`root#> wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`    
`root#> apt-get update`  

Installation de la dernière 9 (9.6). La version 10 n'est pas encore testée avec l'application :
`root#> apt install postgresql-9.6`  

Configuration PostgreSQL :
`root#> nano /etc/postgresql/9.6/main/conf.d/postgresql_user.conf`
> listen_addresses = '*'
> autovacuum = on

> shared_buffers = 1024MB
> work_mem = 512MB
  

Changement des mots de passe utilisateur PostgreSQL
`root#> su - postgres` 
`postgres#> ALTER USER postgres WITH PASSWORD 'type-your-password';` 
`postgres#> CREATE USER smarthome` 

