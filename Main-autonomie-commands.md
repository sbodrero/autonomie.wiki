
**Reset all passwords:** autonomie/tools/set_all_o_pwd.sh met tous les mots de passe à o

***

**Create user:** autonomie-admin development.ini useradd --user=sebAstienM --pwd=lolito64  --firstname=Sebadmin  --lastname=Autonomie --group=1 --email=bodrero.sebastien@example.fr

***

**Install base:** Pour les serveurs de tests la meilleure méthode pour installer les données et migrer est-elle ?
* 1 Supprimer la base actuelle (cf vagrant provision)
* 2 Installer la base anonymous (celle en commun partagée sur ce canal)
* python setup.py develop
* 3 autonomie upgrade
* 4 autonomie syncdb

***

**Launch tests:** python setup.py test -q   

***

**Show routes:** proutes develoment.ini | grep file_requirement

***

***Réinitialiser la base de donnée vagrant***
* vagrant provision
* `cat 2019-01-08-anonymous-42.sql | vagrant ssh -c 'sudo /usr/bin/mysql -uroot -proot autonomie'

***

***Alembic***
* 1- tu supprimes le script de migration existant
* 2- tu vires la colonne type_
* 3- tu génères une nouvelle version autonomie-migrate development.ini revision --m="Mon message"
* 4- tu t'assures que la table autonomie_alembic_revision contienne bien la valeur de down_revision du script alembic qui a été généré
* MariaDB [autonomie]> select * from autonomie_alembic_version;
* +--------------+
* | version_num |
* +--------------+
* | 182bf34f7989 |
* +--------------+
* 1 row in set (0.01 sec)
* autonomie upgrade

 1- lancer autonomie-migrate development.ini list
retrouver la dernière révision et la mettre comme down_revision de ton script

autonomie-migrate development.ini merge --rev1=432e6cd0752c --rev2=55272ae1d65a
Merger des scripts