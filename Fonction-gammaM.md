La fonction gammaM retourne la valeur du coefficient partiel demandé ou renvoie une erreur « #VALEUR ! » (xlErrValue) si la demande est erronée.

# Ecriture de la fonction
```ruby
Function gammaM (Mx As String, Optional Norme As String = "NF") As Variant
```
## Arguments Mx de type String
| Arguments possibles (respecter la casse) | Signification|
| --- | --- |
| m0 | Demande la valeur de $\gamma$<sub>M0</sub>