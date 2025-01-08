La fonction « WplzLam » renvoie le module de flexion plastique selon le sens faible z d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>3</sup>

# Ecriture de la fonction
```ruby
Function WplzLam(h As Double, b As Double, tw As Double, tf As Double, Optional r As Double = 0) As Double
```
## Argument h de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Hauteur totale de la section                      |

## Argument b de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Largeur de la section                             |

## Argument tw de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Epaisseur de l'âme                                |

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
| Formule                       | Résultat [X]<sup>3</sup>       | Commentaire                                                 |
|-------------------------------|--------------------------------|-------------------------------------------------------------|
| =WplzLam(200;100;5,6;8,5;12)  | 44612                          | Conforme                                                    |



## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


