La fonction « AgLam » la surface de peinture par unité de masse [m²/tonne] d'un profil en I doublement symétrique.

Unité du résultat : [m<sup>2</sup>/t]

# Ecriture de la fonction
```ruby
Function AgLam(Al As Double, A As Double) As Double
```
## Argument Al de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Surface de peinture par unité de longueur en [m<sup>2</sup>/m]                      |

## Argument A de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Section du profil en [mm<sup>2</sup>]                             |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [m<sup>2</sup>/t] | Commentaire                                                 |
|----------------------------|----------------------------|-------------------------------------------------------------|
| =AgLam(0,768;2850)         |  34,32                     |   Conforme                                                  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


