La fonction « iyyLam » renvoie le rayon de giration selon le sens fort y d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>1</sup>

# Ecriture de la fonction
```ruby
Function iyyLam(A As Double, Iy As Double) As Double
```
## Argument A de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Section du profil                                 |

## Argument Iy de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Inertie du sens fort Iy de la section             |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>1</sup>     | Commentaire                                                 |
|----------------------------|------------------------------|-------------------------------------------------------------|
| =iyyLam(2850;19430000)     |  82,5                        |   Conforme                                                  |



## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


