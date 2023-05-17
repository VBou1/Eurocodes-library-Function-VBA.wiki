La fonction « leff_RExt_raidie_NC » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Une rangée extérieure raidie, la section en Té est considérée dans le calcul dans les deux sens (tourné de 90deg).  
Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_RExt_raidie_NC(mx As Double, ex As Double, m2x As Double, e2x As Double) As Double
```

## Visuel et cotation de la configuration
![Rangée extérieure raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d8464fa7f28ee3c385f81f91b4aea84c1dd9d177/Images/05%20-%20Rang%C3%A9e%20ext%C3%A9rieure%20raidie.JPG)

## Argument mx de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument ex de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument m2x de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e2x de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* [Fonction alpha_Te](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-alpha_Te)

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| mx   | ex   | m2x | e2x | leff_Rext_raidie_NC | Validité |   | alpha1      | alpha2      |
|------|------|-----|-----|---------------------|----------|---|-------------|-------------|
| 37,5 | 37,5 | 35  | 35  | 141,4346316         | Correct  |   | 5,74900814  | 5,594560903 |
| 22,5 | 52,5 | 35  | 35  | 112,8125            | Correct  |   | 6,916666667 | 6,245327905 |
| 20   | 20   | 40  | 80  | 105                 | Correct  |   | 5,25        | 8           |
| 40   | 80   | 20  | 20  | 105                 | Correct  |   | 8           | 5,25        |
| zrg  | 80   | 20  | 20  | #VALEUR!            | Correct  |   | #VALEUR!    | #VALEUR!    |
| 40   | zef  | 20  | 20  | #VALEUR!            | Correct  |   | #VALEUR!    | 5,25        |
| 40   | 80   | zef | 20  | #VALEUR!            | Correct  |   | #VALEUR!    | #VALEUR!    |
| 40   | 80   | 20  | zef | #VALEUR!            | Correct  |   | 8           | #VALEUR!    |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

