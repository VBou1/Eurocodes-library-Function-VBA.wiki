La fonction « leff_RSimple_NC » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.
Configuration : Une seule rangée isolée simple sans raidissage avec une longueur de platine matériellement fixe et définie.  
Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_RSimple_NC(m As Double, e As Double, bp As Double) As Double
```
## Visuel et cotation de la configuration
![Rangée simple non raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/ecdb225e46bdc339ee04a4d4c643860df46b520c/Images/01%20-%20Simple%20non%20raidie.JPG)

## Argument m de type Double
| Arguments possibles | Unité attendue  |
|---------------------|-----------------|
| Toute valeur ≥ 0    | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue  |
|---------------------|-----------------|
| Toute valeur ≥ 0    | [mm]            |

## Argument bp de type Double
| Arguments possibles | Unité attendue  |
|---------------------|-----------------|
| Toute valeur ≥ 0    | [mm]            |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| m  | e  | bp  | leff_RSimple_NC | Validité |
|----|----|-----|-----------------|----------|
| 0  | 0  | 1   | 0               | Correct  |
| 1  | 1  | 6   | 5,25            | Correct  |
| 1  | 1  | 0,5 | 0,5             | Correct  |
| ga | 1  | 0,5 | #VALEUR!        | Correct  |
| 1  | he | 1   | #VALEUR!        | Correct  |
| 1  | 1  | th  | #VALEUR!        | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

