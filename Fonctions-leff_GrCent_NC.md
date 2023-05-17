La fonction « leff_GrIntCent_NC » renvoie la longueur efficace pour une section en Té pour un groupe de boulon suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Un groupe de boulon de rangées centrale (âme uniquement).   

Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_GrCent_NC(m As Double, e As Double, Sommep As Double) As Double
```

## Visuel et cotation des configurations couvertes
![Rangées centrales en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/07%20-%20Rang%C3%A9es%20centrales%20en%20groupe.JPG)

## Argument m de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument Sommep de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| e   | m   | Sommep | leff_GrCent_NC | Validité |
|-----|-----|--------|----------------|----------|
| 8   | 6,5 | 50,2   | 86,2           | Correct  |
| efz | 6,5 | 50,2   | #VALEUR!       | Correct  |
| 8   | efz | 50,2   | #VALEUR!       | Correct  |
| 8   | 6,5 | gsg    | #VALEUR!       | Correct  |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

