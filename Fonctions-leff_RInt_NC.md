La fonction « leff_RInt_NC » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.
Configuration : Une rangée intérieure, avec donc une âme et une semelle perpendiculaire.  
Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_RInt_NC(m As Double, e As Double, m2 As Double) As Double
```
## Visuel et cotation de la configuration
![Rangée intérieure](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/2c17a798802538c38801b446c9c4a1f4e1df7584/Images/02%20-%20Rang%C3%A9e%20int%C3%A9rieure.JPG)

## Argument m de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument m2 de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* [Fonction alpha_Te](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-alpha_Te)

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel
| m   | m2  | e    | leff_Rint_NC | Calcul alpha_Te | Validité |
|-----|-----|------|--------------|-----------------|----------|
| 1   | 1   | 1    | 5,67         | 5,67            | Correct  |
| 0,8 | 1,1 | 5    | #VALEUR!     | #NOMBRE!        | Correct  |
| a   | 1,1 | 5    | #VALEUR!     | #VALEUR!        | Correct  |
| 0,8 | fd  | 5    | #VALEUR!     | #VALEUR!        | Correct  |
| 0,8 | 1,1 | zfge | #VALEUR!     | #VALEUR!        | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

