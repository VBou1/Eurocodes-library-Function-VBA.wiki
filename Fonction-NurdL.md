La fonction « NurdL » renvoie la résistance ultime d’une section nette de cornières attachées par une aile et autre barres tendues attachées de façon non symétrique en [daN]. Cette fonction se rapporte à l’EC3-1-8 §3.10.3.

# Ecriture de la fonction
```ruby
Function NurdL(Anet As Double, fu As Double, d0 As Double, p1 As Double, Optional NbBoulons As Integer = 2, Optional Norme As String = "NF") As Variant
```

Il existe une recommandation spécifique (Recommandation CN2CM pour le dimensionnement des assemblages selon la NF EN 1993-1-8 §2.2) pour les cornières jumelées ou disposées en croix, cela n’est pas pris en compte dans cette fonction.

## Arguments Anet de type Double
A<sub>net</sub> correspond à la section utilisée pour le calcul

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [mm&#178;]     |

## Arguments fu de type Double
f<sub>u</sub> correspond à la résistance ultime à la traction

| Arguments possibles      | Unité attendue |
|--------------------------|----------------|
| Toute valeur &#8805; 0   | [MPa]          |

## Argument d0 de type Double
d<sub>0</sub> correspond au diamètre de perçage des boulons

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [mm]           |

## Argument p1 de type Double
p<sub>1</sub> correspond à l’entraxe entre boulons dans le sens de l’effort.

| Arguments possibles | Unité attendue |
|---------------------|----------------|
| Toute valeur ≥ 0    | [mm]           |


## Argument NbBoulons de type Integer [Optionnel] par défaut [2]
| Arguments possibles | Signification                                                                                                                                                                                                                   |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tout entier ≥ 2     | Indique le nombre de boulons en file utilisés pour attacher la section. Il n'est pas offert la possibilité d'attacher la section par un seul boulon. Il est à noter qu'au-delà de 3 boulons, ce facteur n'aura plus d'influence |


## Arguments Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|

## Appel de fonctions externes
* La fonction [gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)

## Exemple de fonctionnement
### Exemple 1

### Exemple 2

### Exemple 3


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonction EC3.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3.xlam), module LSection.

# Validation de la fonction



