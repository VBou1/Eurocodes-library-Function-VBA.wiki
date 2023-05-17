La fonction « leff_RExt_NC » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Une rangée extérieure, avec donc une seule semelle (sans raidisseurs).  
Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_RExt_NC(mx As Double, ex As Double, w As Double, e As Double, bp As Double) As Double
```

## Visuel et cotation de la configuration
![Rangée extérieure non raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/0cd372d99a3a315063a232f3d3f245ae070b10e6/Images/03%20-%20Rang%C3%A9e%20ext%C3%A9rieure%20non%20raidie.JPG)

## Argument mx de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument ex de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument w de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument bp de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| mx    | ex  | w   | e    | bp  | leff_Rext_NC | Validité |
|-------|-----|-----|------|-----|--------------|----------|
| 1,1   | 1,2 | 8   | 7    | 15  | 5,9          | Correct  |
| 1,1   | 2   | 0,1 | 7    | 15  | 3,5          | Correct  |
| 1,1   | 2   | 8   | 0,1  | 15  | 3,55         | Correct  |
| 1,1   | 1,2 | 8   | 7    | 4   | 2            | Correct  |
| adfzd | 1,2 | 8   | 7    | 4   | #VALEUR!     | Correct  |
| 1,1   | ef  | 8   | 7    | 4   | #VALEUR!     | Correct  |
| 1,1   | 1,2 | sdf | 7    | 4   | #VALEUR!     | Correct  |
| 1,1   | 1,2 | 8   | qsdf | 4   | #VALEUR!     | Correct  |
| 1,1   | 1,2 | 8   | 7    | qsd | #VALEUR!     | Correct  |




## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

