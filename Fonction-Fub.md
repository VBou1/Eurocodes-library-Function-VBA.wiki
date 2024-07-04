La fonction « fub » renvoie la résistance ultime à la traction en [MPa] d’une classe de boulon SB.

# Ecriture de la fonction
```ruby
Function fub(Optional Classe As String = "8.8")
```
## Arguments Classe de type String [Optionnel]
L'argument est optionnel, par défaut il est égal à "8.8"

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| 4.6                                                         | Classe de boulon 4.6 / f<sub>ub</sub> = 400 MPa   |
| 4.8                                                         | Classe de boulon 4.8 / f<sub>ub</sub> = 400 MPa   |
| 5.6                                                         | Classe de boulon 5.6 / f<sub>ub</sub> = 500 MPa   |
| 5.8                                                         | Classe de boulon 5.8 / f<sub>ub</sub> = 500 MPa   |
| 6.8                                                         | Classe de boulon 8.8 / f<sub>ub</sub> = 600 MPa   |
| 8.8                                                         | Classe de boulon 8.8 / f<sub>ub</sub> = 800 MPa   |
| 10.9                                                        | Classe de boulon 10.9 / f<sub>ub</sub> = 1000 MPa |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule      | Résultat [MPa] | Commentaire                                                 |
|--------------|----------------|-------------------------------------------------------------|
| =fub()       | 800            | Pas d’argument fourni, la classe par défaut est donc [8.8]  |
| =fub("8.8")  | 800            | Classe [8.8]                                                |
| =fub("10.9") | 1000           | Classe [10.9]                                               |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Boulons.

# Validation de la fonction
Les valeurs des résistances ultimes sont comparées avec le tableau 3.1 de l’EC3-1-8.

| Formule          | Résultat | Résultat attendu |
|------------------|----------|------------------|
| =fub(-1)         | #VALUE!  | Conforme         |
| =fub()           | 800      | Conforme         |
| =fub("4.6")      | 400      | Conforme         |
| =fub("4.8")      | 400      | Conforme         |
| =fub("5.6")      | 500      | Conforme         |
| =fub("5.8")      | 500      | Conforme         |
| =fub("6.8")      | 600      | Conforme         |
| =fub("8.8")      | 800      | Conforme         |
| =fub("10.9")     | 1000     | Conforme         |

