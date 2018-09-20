# Migration bdd

> il ya autonomie-migrate development.ini revision qui génère automatiquement un script de migration dans le répertoire autonomie/alembic/versions
pour les nouveaux modèles, ils sont automatiquement ajoutés avec autonomie-admin development.ini syncdb
qui va également lancé les scripts de population de la base de données (création de certaines conf par défaut)
le problème de autonomie-migrate development.ini revision c'est qu'il se base sur la base que tu as sur disque mais les bases de prod diffèrent (notamment sur le nom des ForeignKey) donc le contenu du script généré peut potentiellement générer des erreurs lors de son application sur d'autres base
il faut donc nettoyer le script généré en conservant la partie qui concerne tes développements en cours
il est aussi possible de générer juste un script vide avec l'option --empty et de le remplir le script à la main (c'est généralement ce que je fais)