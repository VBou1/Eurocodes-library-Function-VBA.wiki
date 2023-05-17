La fonction « leff_GrIntExt_NC » renvoie la longueur efficace pour une section en Té pour un groupe de boulon suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Un groupe de boulon qui comprend une rangée interieur (sous une semelle) et une ou plusieurs rangées centrale (âme uniquement) 

Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_GrIntExt_NC(m As Double, e As Double, m2 As Double, Sommep As Double) As Double
```

## Visuel et cotation des configurations couvertes
![Rangées intérieure et centrale(s) en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/06%20-%20Rang%C3%A9es%20int%C3%A9rieure%20et%20centrale(s)%20en%20groupe.JPG)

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

## Argument Sommep de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* [Fonction alpha_Te](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-alpha_Te)

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| e  | m    | m2  | Sommep | leff_GrIntExt_NC | Validité |
|----|------|-----|--------|------------------|----------|
| 20 | 21,5 | 25  | 50     | 166,1898134      | Correct  |
| sf | 21,5 | 25  | 50     | #VALEUR!         | Correct  |
| 20 | fzef | 25  | 50     | #VALEUR!         | Correct  |
| 20 | 21,5 | zef | 50     | #VALEUR!         | Correct  |
| 20 | 21,5 | 25  | zefz   | #VALEUR!         | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

