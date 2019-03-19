alors les paquets modifiés :
* 1- autonomie -> endi
* 2- autonomie_base -> endi_base
* 3- autonomie_celery -> endi_celery
* 4- autonomie_oidc_provider -> endi_oidc_provider
* les manips à faire :
* 1- Updater le fichier development.ini
* 2- Updater le fichier test.ini
* 3- Idéalement renommer votre base de données autonomie-> endi
* De mon côté j'ai 
* - recréé mon environnement virtuel
* - renommer tous les chemins
* - réinstallé tous les paquets endi depuis le répertoire "git-cloné" avec un python setup.py develop
* - réinstallé les requirements endi
* - réinstallé endi avec python setup.py develop
* réinstallé les requirements de dev
* pip install -r test_requirements.txt 