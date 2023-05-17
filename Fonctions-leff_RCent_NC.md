La fonction « leff_RCent_NC » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Une rangée centrale.  
Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_RCent_NC(m As Double, e As Double) As Double
```

## Visuel et cotation de la configuration
![Rangée centrale non raidie](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/57ade59bf63ed1a87c1770f5e4a904da75c35799/Images/04%20-%20Rang%C3%A9e%20centrale%20non%20raidie.JPG)

## Argument m de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| m    | e   | leff_RCent_NC | Validité |
|------|-----|---------------|----------|
| 1,2  | 1,5 | 6,675         | Correct  |
| 2    | 6   | 15,5          | Correct  |
| zegf | 1,5 | #VALEUR!      | Correct  |
| 1,2  | fe  | #VALEUR!      | Correct  |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

