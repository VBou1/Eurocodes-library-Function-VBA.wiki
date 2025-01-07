La fonction « hiLam » renvoie la hauteur hi d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>1</sup>

# Ecriture de la fonction
```ruby
Function hiLam(h As Double, tf As Double) As Double
```
## Argument h de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Hauteur totale de la section                      |

## Argument tf de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Epaisseur de la semelle                           |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>1</sup>     | Commentaire                                                 |
|----------------------------|--------------------|-------------------------------------------------------------|
| =hiLam(200;8,5)            | 183                |   Conforme                                                  |



## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


