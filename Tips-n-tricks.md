**Route et traversal:**
du coup pour être plus précis, l'appel arrive, une route est matchée, si elle a une option traverse, l'arbre de traversal est utilisé pour récupérer le contexte de la requête

ensuite en fonction des predicates de la requête (paramètre GET, méthode http ...), la vue qui doit être éxécutée est choisie et lancée avec le context et la requête en argument

***
