La fonction « fyb » renvoie la résistance élastique en [MPa] d’une classe de boulon SB.

# Ecriture de la fonction
```ruby
Function fyb(Optional Classe As String = "8.8")
```
## Arguments Classe de type String [Optionnel]
L'argument est optionnel, par défaut il est égal à "8.8"

| Arguments possibles                                         | Signification                                     |
|-------------------------------------------------------------|---------------------------------------------------|
| 4.6                                                         | Classe de boulon 4.6 / f<sub>yb</sub> = 240 MPa   |
| 4.8                                                         | Classe de boulon 4.8 / f<sub>yb</sub> = 320 MPa   |
| 5.6                                                         | Classe de boulon 5.6 / f<sub>yb</sub> = 300 MPa   |
| 5.8                                                         | Classe de boulon 5.8 / f<sub>yb</sub> = 400 MPa   |
| 6.8                                                         | Classe de boulon 6.8 / f<sub>yb</sub> = 480 MPa   |
| 8.8                                                         | Classe de boulon 8.8 / f<sub>yb</sub> = 640 MPa   |
| 10.9                                                        | Classe de boulon 10.9 / f<sub>yb</sub> = 900 MPa  |

## Appel de fonctions externes
* Pas d'appel de fonctions externes

## Exemple de fonctionnement
| Formule      | Résultat [MPa] | Commentaire                                                 |
|--------------|----------------|-------------------------------------------------------------|
| =fyb()       | 640            | Pas d’argument fourni, la classe par défaut est donc [8.8]  |
| =fyb("8.8")  | 640            | Classe [8.8]                                                |
| =fyb("10.9") | 900            | Classe [10.9]                                               |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Boulons.

# Validation de la fonction
Les valeurs des résistances ultimes sont comparées avec le tableau 3.1 de l’EC3-1-8.

| Formule          | Résultat | Résultat attendu |
|------------------|----------|------------------|
| =fyb(-1)         | #VALUE!  | Conforme         |
| =fyb()           | 640      | Conforme         |
| =fyb("4.6")      | 240      | Conforme         |
| =fyb("4.8")      | 320      | Conforme         |
| =fyb("5.6")      | 300      | Conforme         |
| =fyb("5.8")      | 400      | Conforme         |
| =fyb("6.8")      | 480      | Conforme         |
| =fyb("8.8")      | 640      | Conforme         |
| =fyb("10.9")     | 900      | Conforme         |

