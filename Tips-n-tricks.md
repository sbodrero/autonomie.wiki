**Route et traversal:**
du coup pour être plus précis, l'appel arrive, une route est matchée, si elle a une option traverse, l'arbre de traversal est utilisé pour récupérer le contexte de la requête

ensuite en fonction des predicates de la requête (paramètre GET, méthode http ...), la vue qui doit être éxécutée est choisie et lancée avec le context et la requête en argument

***


1- la requête arrive, on matche la route

2- on consulte l'arbre de traversal (RootFactory), si la route a une option traverse dans sa déclaration, elle décrit le chemin dans l'arbre
après 1 et 2 on a une request et un context
le context ayant une acl associée
ensuite pyramid va chercher la vue associée à la route qui répond au plus de prédicat (un prédicat peut être une permission, une méthode http ...)
dans 1 et 2 on désigne le code de pyramid
"on" désigne pyramid

si tu veux par exemple que les vues associées à la route company_workshops aient la Company courante comme contexte

il faut rajouter une option traverse = "/companies/{id}"
dans ton add_route

dans ce cas les droits de l'utilisateur courant sur le contexte courant seront calculés en fonction des acls de Company

dans ce cas les droits de l'utilisateur courant sur le contexte courant seront calculés en fonction des acls de Company
