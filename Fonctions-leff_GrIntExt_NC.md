La fonction « leff_Gr_C » renvoie la longueur efficace pour une section en Té pour un groupe de boulon suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.  
Configuration : Un groupe de boulon. Cela comprend :
* Rangées interieure et centrale(s) en groupe
* Rangées centrales en groupe
* Toutes les rangées intérieures en groupe (donc deux semelles et âme)  

Mécanisme circulaire.

# Ecriture de la fonction
```ruby
Function leff_Gr_C(m As Double, Sommep As Double) As Double
```

## Visuel et cotation des configurations couvertes
![Rangées intérieure et centrale(s) en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/06%20-%20Rang%C3%A9es%20int%C3%A9rieure%20et%20centrale(s)%20en%20groupe.JPG)
![Rangées centrales en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/07%20-%20Rang%C3%A9es%20centrales%20en%20groupe.JPG)
![Rangées intérieures en groupe](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/d77b21374031827875b6558587c90bede69a3b14/Images/08%20-%20Rang%C3%A9es%20int%C3%A9rieures%20en%20groupe.JPG)


## Argument m de type Double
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
| m   | Sommep | leff_Gr_C   | Validité |
|-----|--------|-------------|----------|
| 2   | 6      | 24,56637061 | Correct  |
| 5,2 | 1,3    | 35,2725636  | Correct  |
| azd | 6      | #VALEUR!    | Correct  |
| 2   | gre    | #VALEUR!    | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

