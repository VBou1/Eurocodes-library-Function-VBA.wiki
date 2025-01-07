La fonction « dLam » renvoie la hauteur d d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>1</sup>

# Ecriture de la fonction
```ruby
Function dLam(h As Double, tf As Double, Optional r As Double = 0) As Double
```
## Argument h de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Hauteur totale de la section                      |

## Argument tf de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Epaisseur de la semelle                           |

## Argument r de type Double [Optionnel] par défaut [0]

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Rayon des congés                                  |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>1</sup>     | Commentaire                                                 |
|----------------------------|--------------------|-------------------------------------------------------------|
| =dLam(200;8,5;12)          | 159                |   Conforme                                                  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


