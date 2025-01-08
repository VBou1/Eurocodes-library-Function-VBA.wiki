La fonction « WelzLam » renvoie le module de flexion élastique selon le sens faible z d'un profil en I doublement symétrique. Les unités doivent être homogènes.

Unité du résultat : [X]<sup>3</sup>

# Ecriture de la fonction
```ruby
Function WelzLam(b As Double, Iz As Double) As Double
```

## Argument b de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Largeur de la semelle                             |

## Argument Iz de type Double

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| Tout nombre                                                 | Inertie du sens faible Iz de la section           |


## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule                    | Résultat [X]<sup>3</sup>     | Commentaire                                                 |
|----------------------------|------------------------------|-------------------------------------------------------------|
| =WelzLam(100;1423680)      |  28473                       | Conforme                                                  |



## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Sections_I.

# Validation de la fonction
La fonction est vérifiée au travers de la vérification de la fonction [Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)


