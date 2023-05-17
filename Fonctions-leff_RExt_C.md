La fonction « leff_RSimple_C » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Une rangée extérieure, avec donc une seule semelle (sans raidisseurs).  
Mécanisme circulaire.

# Ecriture de la fonction
```ruby
Function leff_RExt_C(mx As Double, e As Double, w As Double) As Double
```

## Visuel et cotation de la configuration
![Rangée extérieure non raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/0cd372d99a3a315063a232f3d3f245ae070b10e6/Images/03%20-%20Rang%C3%A9e%20ext%C3%A9rieure%20non%20raidie.JPG)

## Argument mx de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument w de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| mx  | w     | e   | leff_Rext_C | Validité |
|-----|-------|-----|-------------|----------|
| 1   | 1     | 0,2 | 3,541592654 | Correct  |
| 1   | 1     | 0,8 | 4,141592654 | Correct  |
| 1   | 6     | 6   | 6,283185307 | Correct  |
| 1,1 | 6     | 6   | 6,911503838 | Correct  |
| afe | 1     | 0,2 | #VALEUR!    | Correct  |
| 1   | fedfs | 0,2 | #VALEUR!    | Correct  |
| 1   | 1     | dsf | #VALEUR!    | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

