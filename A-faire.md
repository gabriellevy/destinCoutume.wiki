Déterminer et appliquer la formule qui détermine qu'il est temps de choisir un cmdt ou pas (testSiTempsDeChoisirCmdt)
int tailleCycles = 20;
periodicite = arrondiDessus(tempsPasse/tailleCycles)
bool choix = ((tempsPasse - (periodicite-1) * tailleCycles) % periodicite) == 0; 

Gérer la population (mettre fin au jeu si elle atteint <0...)

Système de génèse de peuple comme premier événement

Entrer en BDD tous les commandements et événements qui trainent encore dans le wiki (et les effacer au fur et à mesure)

Nettoyer le cycle de base de tous les textes informatifs non gameplay

-----------------
Bonus : 
Système d'analyse des caracs de coutume les plus utilisées et les moins utilisées. Voir si il y en a des supprimable car trop semblables ou juste opposées. Globalement faire une passesur ces caracs pour tenter de fixer définitivement leur dénomination