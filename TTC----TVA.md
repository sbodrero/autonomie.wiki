HT -> TTC
TVACOEFFICIENT est un reel = 1+%TAUXTVA
TTC = arrondi(HT * TVACOEEFICIENT,nbdecimale)
TVA = TTC-HT
 
TTC -> HT
TVACOEFFICIENT est un reel = 1+%TAUXTVA
HT= arrondi(TTC / TVACOEEFICIENT,nbdecimale)
TVA = TTC-HT