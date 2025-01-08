La fonction « IwLam » renvoie le moment d'inertie de gauchissement (formule catalogue arcelor) d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>6</sup>

# Ecriture de la fonction
```ruby
Function IwLam(h As Double, b As Double, tf As Double) As Double
```
## Argument h de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Hauteur totale de la section                      |

## Argument b de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Largeur de la section                             |

## Argument tf de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Epaisseur de la semelle                           |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>6</sup>     | Commentaire                                                 |
|----------------------------|------------------------------|-------------------------------------------------------------|
| =ALam(200;100;5,6;8,5;12)  | 12988088542                  | Conforme                                                    |



## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


