La fonction « AvzLam » renvoie l'aire de cisaillement (effort parallèle à l'âme) d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>2</sup>

# Ecriture de la fonction
```ruby
Function AvzLam(b As Double, tw As Double, tf As Double, A As Double, Optional r As Double = 0) As Double
```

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

## Argument A de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Section du profil                                 |

## Argument r de type Double [Optionnel] par défaut [0]

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Rayon des congés                                  |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                       | Résultat [X]<sup>2</sup>     | Commentaire                                                 |
|-------------------------------|------------------------------|-------------------------------------------------------------|
| =AvzLam(100;5,6;8,5;2850;12)  | 1401                         | Conforme                                                    |


## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


