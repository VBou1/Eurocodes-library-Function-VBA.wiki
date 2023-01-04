La fonction « Veff2Rd » renvoie la résistance à l’arrachement de bloc pour un chargement excentré.
Eurocode : EC3-1-8 §3.10.2 (3)


# Ecriture de la fonction
```ruby
Function Veff2Rd(Ant As Double, Anv As Double, fu As Double, fy As Double, Optional Norme As String = "NF") As Variant
```
## Argument Ant de type Double
A<sub>nt</sub> correspond à la section nette tendue.

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [mm²]          |

## Argument Anv de type Double
A<sub>nv</sub> correspond à la section nette cisaillée.

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [mm²]          |

## Argument fu de type Double
f<sub>u</sub> correspond à la résistance ultime à la traction.

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [MPa]          |

## Argument fy de type Double
f<sub>y</sub> correspond à la limite d'élasticité

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [MPa]          |

## Argument Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|                                                                                                                                                                                                                   

## Appel de fonctions externes
* [Fonction gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)

## Exemple de fonctionnement
Rappel : tous les résultats sont en [daN], voir la partie « unités »

* Section A<sub>nv</sub> = 148 mm²
* Section A<sub>nt</sub> = 444 mm²

Tôle en S235 de petite épaisseur. On aura donc :
* f<sub>y</sub> = 235 MPa
* f<sub>u</sub> = 360 MPa

| Formule                   | Résultat    |
|---------------------------|-------------|
| =Veff2Rd(148;444;360;235) | 8155.272709 |


Dans cet exemple la norme n’est pas précisée, il s’agit donc par défaut de la norme NF prenant en compte les annexes nationales. Dans le cas de ce calcul cela n’a pas d’incidence entre « EN » ou « NF ».

## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module CisaillementBloc.

# Validation de la fonction

## Vérification 01
Vérification des erreurs.

| Formule                  | Résultat | Résultat attendu | Commentaire        |
|--------------------------|----------|------------------|--------------------|
| =Veff2Rd(-5;296;360;235) | #VALUE!  | Conforme         | Argument incorrect |
| =Veff2Rd(592;-2;360;235) | #VALUE!  | Conforme         | Argument incorrect |
| =Veff2Rd(592;296;-8;235) | #VALUE!  | Conforme         | Argument incorrect |
| =Veff2Rd(592;296;360;-1) | #VALUE!  | Conforme         | Argument incorrect |



## Vérification 02
Les valeurs des résistances V<sub>eff,2,Rd</sub> sont comparées avec des calculs manuels présentés ci-après :

| Formule                   | Résultat    | Résultat attendu |
|---------------------------|-------------|------------------|
| =Veff2Rd(148;444;360;235) | 8155.272709 | Conforme         |
| =Veff2Rd(210;630;430;275) | 13614.59341 | Conforme         |



