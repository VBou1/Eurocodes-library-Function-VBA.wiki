La fonction renvoi en [daN] la résistance N<sub>pl,Rd</sub> = A x f<sub>y</sub> / $\gamma$<sub>M0</sub> selon EC3-1-1 §6.2.3(2)(a).

# Ecriture de la fonction
```ruby
Function Nplrd(A As Double, fy As Double, Optional Norme As String = "NF") As Variant
```
## Arguments A de type Double
A correspond à la section utilisée pour le calcul

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [mm&#178;]     |

## Arguments fy de type Double
fy correspond à la limite d’élasticité prise pour le calcul

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [MPa]     |

## Arguments Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|

## Appel de fonctions externes
* La fonction [gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)

## Exemple de fonctionnement
| Formule            | Résultat | Commentaire                                                           |
|--------------------|----------|-----------------------------------------------------------------------|
| =Nplrd(12*120;235) | 33840    | Pour l'exemple d'un plat de 12mm x 120mm avec f<sub>y</sub> = 235 MPa |
| =Nplrd(1030;275)   | 28325    | Pour un IPE 100 en S275                                               |
| =Nplrd(az;275)     | #VALUE!  | Erreur de saisie                                                      |
| =Nplrd(-50;275)    | #VALUE!  | Refus des valeurs négatives                                           |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonction EC3.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3.xlam), module Résistances.

# Validation de la fonction
La vérification ici est une multiplication de deux termes en [mm&#178;] et [MPa] puis d’une division par 10 afin d’obtenir des [daN]

| Formule          | Résultat | Résultat attendu | Commentaire                 |
|------------------|----------|------------------|-----------------------------|
| =Nplrd(1440;235) | 33840    | Correct          |                             |
| =Nplrd(-50;235)  | #VALUE!  | Correct          | Rejet des valeurs négatives |
| =Nplrd(50;-235)  | #VALUE!  | Correct          | Rejet des valeurs négatives |
| =Nplrd(50;Aze)   | #VALUE!  | Correct          | Erreur d'entrée des valeurs |
| =Nplrd(Aze;235)  | #VALUE!  | Correct          | Erreur d'entrée des valeurs |

