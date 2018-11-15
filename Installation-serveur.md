# Base de données PostgreSQL

Le service PostgreSQL n'est pas contenairisé en raison de la persistance des données. Il est installé en direct sur le serveur

Ajout du repository PostgreSQL pour accéder à chaque version :

`root#> nano /etc/apt/sources.list.d/pgdg.list`     
> deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main  

`root#> wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`    
`root#> apt-get update`  

Installation de la dernière 9 (9.6). La version 10 n'est pas encore testée avec l'application :  
`root#> apt install postgresql-9.6`  

Configuration PostgreSQL (pour une instance partagée (applicatif + bdd) avec 4Go RAM) :  
`root#> su - postgres`  
`postgres#> nano /etc/postgresql/9.6/main/conf.d/postgresql_user.conf`
> listen_addresses = '*'   
> autovacuum = on   
>   
> shared_buffers = 1024MB   
> work_mem = 512MB   
  

Gestion des accès / Sécurité :  
`postgres#> nano /etc/postgresql/9.6/main/pg_hba.conf` 
> host    all             postgres       127.0.0.1/32          md5  
> host    all             postgres       your_ip_public/32     md5  
> host    smarthome       smarthome      127.0.0.1/32          md5  

`postgres#> ALTER USER postgres WITH PASSWORD 'type-password';`  
`postgres#> CREATE ROLE smarthome LOGIN NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;`  
`postgres#> ALTER USER smarthome WITH PASSWORD 'type-password';`  

Redémarrage complet service pour tenir compte des modifs (en root !) :  
`root#> service postgresql restart` 
 