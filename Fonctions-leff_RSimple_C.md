La fonction « leff_RSimple_C » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.
Configuration : Une seule rangée isolée simple sans raidissage avec une longueur de platine matériellement fixe et définie.  
Mécanisme circulaire.

# Ecriture de la fonction
```ruby
Function leff_RSimple_C(m As Double) As Double
```
## Visuel et cotation de la configuration
![Rangée simple non raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/ecdb225e46bdc339ee04a4d4c643860df46b520c/Images/01%20-%20Simple%20non%20raidie.JPG)

## Argument m de type Double
m correspond à la distance entre l'axe du boulon et l'âme.
| Arguments possibles | Unitée attendue |
|---------------------|-----------------|
| Toute valeur ≥ 0   | [mm]            |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| m    | leff_RSimple_C | Validité |
|------|----------------|----------|
| 1    | 6,283185307    | Correct  |
| 2    | 12,56637061    | Correct  |
| 5    | 31,41592654    | Correct  |
| 5,3  | 33,30088213    | Correct  |
| 50,2 | 315,4159024    | Correct  |
| fze  | #VALEUR!       | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

