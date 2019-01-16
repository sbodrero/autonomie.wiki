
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

**Show routes:** proutes app.ini | grep file_requirement

***

***Réinitialiser la base de donnée vagrant***
* vagrant provision
* `cat 2019-01-08-anonymous-42.sql | vagrant ssh -c 'sudo /usr/bin/mysql -uroot -proot autonomie'