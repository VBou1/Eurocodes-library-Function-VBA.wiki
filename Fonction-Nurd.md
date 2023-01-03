La fonction renvoi en [daN] la résistance N<sub>u,Rd</sub> = 0,9 x A<sub>net</sub> x f<sub>u</sub> / $\gamma$<sub>M2</sub> selon l’EC3-1-1 §6.2.3(2)(b)

# Ecriture de la fonction
```ruby
Function Nurd(Anet As Double, fu As Double, Optional Norme As String = "NF") As Variant
```
## Arguments Anet de type Double
Anet correspond à la section utilisée pour le calcul

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [mm&#178;]     |

## Argument fu de type Double
fu correspond à la résistance ultime à la traction

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [MPa]          |

## Arguments Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|

## Appel de fonctions externes
* La fonction [gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)

## Exemple de fonctionnement
| Formule           | Résultat | Commentaire                                                |   |
|-------------------|----------|------------------------------------------------------------|---|
| =Nurd(12*120;360) | 37324,8  | Pour l'exemple d'un plat de 12mm x 120mm avec fy = 235 MPa |   |
| =Nurd(az;430)     | #VALEUR! | Erreur de saisie                                           |   |
| =Nurd(-50;430)    | #VALEUR! | Refus des valeurs négatives                                |   |

## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonction EC3.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3.xlam), module Résistances.

# Validation de la fonction
Calcul réalisé : $$N_{u,Rd}=\frac{0.9A_{net}f_{u}}{\gamma_{M2}}$$

| Formule         | Résultat | Résultat attendu | Commentaire                 |
|-----------------|----------|------------------|-----------------------------|
| =Nurd(1440;360) | 37324,8  | Correct          |                             |
| =Nurd(-50;235)  | #VALEUR! | Correct          | Rejet des valeurs négatives |
| =Nurd(50;-235)  | #VALEUR! | Correct          | Rejet des valeurs négatives |
| =Nurd(50;Aze)   | #VALEUR! | Correct          | Erreur d'entrée des valeurs |
| =Nurd(Aze;235)  | #VALEUR! | Correct          | Erreur d'entrée des valeurs |


