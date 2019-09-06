HT -> TTC
TVACOEFFICIENT est un reel = 1+%TAUXTVA
TTC = arrondi(HT * TVACOEEFICIENT,nbdecimale)
TVA = TTC-HT
 
TTC -> HT
TVACOEFFICIENT est un reel = 1+%TAUXTVA
HT= arrondi(TTC / TVACOEEFICIENT,nbdecimale)
TVA = TTC-HT

Attention, dans le cas où on doit déclarer cette TVA, faire attention que les erreurs d'arrondi soient en faveur de l'administration.

