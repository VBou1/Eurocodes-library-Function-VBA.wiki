La fonction gammaM retourne la valeur du coefficient partiel demandé ou renvoie une erreur « #VALEUR ! » (xlErrValue) si la demande est erronée.

# Ecriture de la fonction
```ruby
Function gammaM (Mx As String, Optional Norme As String = "NF") As Variant
```
## Arguments Mx de type String
| Arguments possibles (respecter la casse) | Signification|
| --- | --- |
| m0 | Demande la valeur de $\gamma$<sub>M0</sub>
| m1 | Demande la valeur de $\gamma$<sub>M1</sub>
| m2 | Demande la valeur de $\gamma$<sub>M2</sub>
| m3 | Demande la valeur de $\gamma$<sub>M3</sub>
| m3ser | Demande la valeur de $\gamma$<sub>M3,ser</sub>
| m4 | Demande la valeur de $\gamma$<sub>M4</sub>
| m5 | Demande la valeur de $\gamma$<sub>M5</sub>
| m6ser | Demande la valeur de $\gamma$<sub>M6,ser</sub>
| m7 | Demande la valeur de $\gamma$<sub>M7</sub>

## Arguments Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification|
| --- | --- |
| NF | Prise en compte des Annexes nationales et recommandations NF. |
| EN | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|

## Appel de fonctions externes
Aucun appel de fonction.

## Exemple de fonctionnement
| Formule | Résultat | Commentaire |
| --- | --- | --- |
| =gammaM("m3") | 1,1 | Valeur issue des NA Françaises, argument NF par défaut |
| =gammaM("m3";"NF") | 1,1 | Valeur issue des NA Françaises |
| =gammaM("m3";"EN") | 1,25 | Valeur issue des valeurs recommandées hors Annexes Nationales (NA) |
| =gammaM("m9";"EN") | #VALEUR ! | Erreur de syntaxe d’un paramètre |

# Validation de la fonction

