La fonction « leff_GrInt_NC » renvoie la longueur efficace pour une section en Té pour un groupe de boulon suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Un groupe de boulon de rangées centrale (âme uniquement) avec une rangée de boulons sous une semelle à chaque extrémité. Cela peut par exemple correspondre à un IPE soudé sur une platine d'about le tout en traction seule.  

Mécanisme non circulaire.

# Ecriture de la fonction
```ruby
Function leff_GrInt_NC(m As Double, e As Double, m21 As Double, m22 As Double, Sommep As Double) As Double
```

## Visuel et cotation des configurations couvertes
![Rangées intérieures en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/08%20-%20Rang%C3%A9es%20int%C3%A9rieures%20en%20groupe.JPG)

## Argument m de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument e de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument m21 de type Double
| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |

## Argument m22 de type Double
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
| m   | e    | m21 | m22 | Sommep | leff_GrInt_NC | Validité |
|-----|------|-----|-----|--------|---------------|----------|
| 20  | 15   | 20  | 25  | 150    | 257,8713846   | Correct  |
| aef | 15   | 20  | 25  | 150    | #VALEUR!      | Correct  |
| 20  | azef | 20  | 25  | 150    | #VALEUR!      | Correct  |
| 20  | 15   | azf | 25  | 150    | #VALEUR!      | Correct  |
| 20  | 15   | 20  | af  | 150    | #VALEUR!      | Correct  |
| 20  | 15   | 20  | 25  | azef   | #VALEUR!      | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

