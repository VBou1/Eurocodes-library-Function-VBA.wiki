La fonction « leff_RInt_C » renvoie la longueur efficace pour une section en Té suivant un mode déterminé. Les arguments à fournir sont relatifs à la partie 6.2.6.4.1 de l'EC3-1-8.
Configuration : Une rangée intérieure, avec donc une âme et une semelle perpendiculaire.  
Mécanisme circulaire.

# Ecriture de la fonction
```ruby
Function leff_RInt_C(m As Double) As Double
```
## Visuel et cotation de la configuration
![Rangée intérieure](https://github.com/VBou1/Eurocodes-library-Function-VBA/blob/2c17a798802538c38801b446c9c4a1f4e1df7584/Images/02%20-%20Rang%C3%A9e%20int%C3%A9rieure.JPG)

## Argument m de type Double

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0   | [mm]            |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement et contrôle de la validité
Le contrôle de validité a été effectué par contre calcul manuel 
| m    | leff_Rint_C | Validité |
|------|-------------|----------|
| 1    | 6,283185307 | Correct  |
| 2    | 12,56637061 | Correct  |
| 5    | 31,41592654 | Correct  |
| 5,3  | 33,30088213 | Correct  |
| 50,2 | 315,4159024 | Correct  |
| fze  | #VALEUR!    | Correct  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Tronçons_Te.

