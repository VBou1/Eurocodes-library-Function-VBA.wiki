La fonction « leff_RExt_raidie_C » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Une rangée extérieure raidie, la section en Té est considérée dans le calcul dans les deux sens (tourné de 90deg).  
Mécanisme circulaire.

# Ecriture de la fonction
```ruby
Function leff_RExt_raidie_C(mx As Double, ex As Double, m2x As Double, e2x As Double) As Double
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
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| mx   | ex   | m2x  | e2x   | leff_Rext_raidie_C | Validité |
|------|------|------|-------|--------------------|----------|
| 0,1  | 5    | 6    | 8     | 0,628318531        | Correct  |
| 3    | 5    | 6    | 0,2   | 9,824777961        | Correct  |
| 3    | 5    | 0,1  | 8     | 0,628318531        | Correct  |
| 6    | 0,1  | 3    | 8     | 9,624777961        | Correct  |
| aefz | 0,1  | 3    | 8     | #VALEUR!           | Correct  |
| 6    | ezfz | 3    | 8     | #VALEUR!           | Correct  |
| 6    | 0,1  | zfef | 8     | #VALEUR!           | Correct  |
| 6    | 0,1  | 3    | zefze | #VALEUR!           | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

