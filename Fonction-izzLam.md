La fonction « izzLam » renvoie le rayon de giration selon le sens faible z d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>1</sup>

# Ecriture de la fonction
```ruby
Function izzLam(A As Double, Iz As Double) As Double
```
## Argument A de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Section du profil                                 |

## Argument Iz de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Inertie du sens fort Iz de la section             |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>1</sup>     | Commentaire                                                 |
|----------------------------|------------------------------|-------------------------------------------------------------|
| =izzLam(2848;1423680)      |  22.4                        |   Conforme                                                  |


## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


