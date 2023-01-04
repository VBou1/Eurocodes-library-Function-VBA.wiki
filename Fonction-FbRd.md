La fonction FbRd renvoie la résistance en pression diamétrale d’un boulon sur une tôle. Suivant les configurations entrées, la fonction va automatiquement choisir entre « boulon de rive » ou « boulon intérieur ».

Eurocode : EC3-1-8 §3.10.2 (3)

Si une valeur est à la fois donnée pour e1 et p1, alors la fonction fera un calcul enveloppe en considérant la valeur de résistance minimum.
D’une manière générale en ce qui concerne e1, p1, e2 ou p2, l’absence de valeur ou la valeur 0 entraine à « ignorer » le paramètre et considérer que celui-ci n’existe pas. La fonction calculera tous les termes nécessaires en omettant ceux nuls.

Ainsi on peut avoir les cas suivants :

**__Concernant le calcul de α<sub>d</sub> relatif à la composante longitudinale aux efforts :__**
* e<sub>1</sub> non nul
* p<sub>1</sub> = 0.

Le calcul de α<sub>d</sub> correspond à un boulon de rive.

***

* e<sub>1</sub> = 0
* p<sub>1</sub> non nul

Le calcul de α<sub>d</sub> correspond à un boulon intérieur.

***

* e<sub>1</sub> non nul
* p<sub>1</sub> non nul

Le calcul de α<sub>d</sub> correspond au minimum entre un boulon de rive et un boulon intérieur.

***

 * e<sub>1</sub> = 0
 * p<sub>1</sub> = 0

Le calcul de α<sub>d</sub> n’est pas valide, ce dernier renvoi une erreur

***

**Concernant le calcul de k<sub>1</sub> relatif à la composante transversale aux efforts :**
* e<sub>2</sub> non nul
* p<sub>2</sub> = 0

Le calcul de k<sub>1</sub> correspond à un boulon de rive sans boulons supplémentaires. Le terme $\left(1,4\times\frac{p_{2}}{d_{0}-1,7}\right)$ n’est pas pris en compte pour le calcul de k1.

***

* e<sub>2</sub> = 0
* p<sub>2</sub> non nul

Le calcul de k<sub>1</sub> correspond à un boulon intérieur.

***

* e<sub>2</sub> non nul
* p<sub>2</sub> non nul

Le calcul de k<sub>1</sub> correspond au calcul d’un boulon de rive.

***

* e<sub>2</sub> = 0
* p<sub>2</sub> = 0

Le calcul de k<sub>1</sub> n’est pas valide, ce dernier renvoi une erreur

# Ecriture de la fonction
```ruby
Function FbRd(d As Double, d0 As Double, t As Double, fu As Double, Optional e1 As Double = 0, Optional p1 As Double = 0, Optional e2 As Double = 0, Optional p2 As Double = 0, Optional fub As Double = 800, Optional kb As Double = 1, Optional Norme As String = "NF") As Variant
```

## Argument Mx de type Integer
Mx correspond au diamètre du boulon

| Arguments possibles  | Signification          |
|----------------------|------------------------|
| 12                   | Boulon de diamètre M12 |
| 14                   | Boulon de diamètre M14 |
| 16                   | Boulon de diamètre M16 |
| 18                   | Boulon de diamètre M18 |
| 20                   | Boulon de diamètre M20 |
| 22                   | Boulon de diamètre M22 |
| 24                   | Boulon de diamètre M24 |
| 27                   | Boulon de diamètre M27 |
| 30                   | Boulon de diamètre M30 |

## Argument Classe de type String [Optionnel]
Représente la classe du boulon. Par défaut = "8.8"

| Arguments possibles | Signification         |
|---------------------|-----------------------|
| 8.8                 | Boulon de classe 8.8  |
| 10.9                | Boulon de classe 10.9 |

## Argument Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|                                                                                                                                                                                                                   

## Appel de fonctions externes
* [Fonction gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)
* [Fonction Fub](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Fub)

## Exemple de fonctionnement
| Formule                    | Résultat | Commentaire                                                                                                                                                                                      |
|----------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| =FtrdBoulon(12)            | 4855.68  | Utilisation la plus simple possible. Il n'est fourni que le premier argument (diamètre 12). La résistance est donnée avec les paramètres par défauts. Nous avons donc un boulon de classe [8.8]. |
| =FtrdBoulon(12;"10.9") | 6069.6   | Utilisation en précisant une classe de boulon différente de celle par défaut. On utilise ici la classe [10.9]                                                                                    |


## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Boulons.

# Validation de la fonction
Les valeurs des résistances F<sub>t,Rd</sub> sont comparées avec celles fournies par le logiciel « Boulons – Capacités nominales » en Version 2015.720.1.0 du CTICM téléchargeable sur le site.

## Vérification 01
Vérification des erreurs.
| Formule            | Résultat | résultat attendu | Commentaire        |
|--------------------|----------|------------------|--------------------|
| =FtrdBoulon(az)    | #VALUE!  | Conforme         | Argument incorrect |
| =FtrdBoulon(12;az) | #VALUE!  | Conforme         | Argument incorrect |
| =FtrdBoulon(13)    | #VALUE!  | Conforme         | Argument incorrect |


## Vérification 02
| Formule                    | Résultat | Résultat attendu |
|----------------------------|----------|------------------|
| =FtrdBoulon(12)            | 4855.68  | Conforme         |
| =FtrdBoulon(14)            | 6624     | Conforme         |
| =FtrdBoulon(16)            | 9043.2   | Conforme         |
| =FtrdBoulon(18)            | 11059.2  | Conforme         |
| =FtrdBoulon(20)            | 14112    | Conforme         |
| =FtrdBoulon(22)            | 17452.8  | Conforme         |
| =FtrdBoulon(24)            | 20332.8  | Conforme         |
| =FtrdBoulon(27)            | 26438.4  | Conforme         |
| =FtrdBoulon(30)            | 32313.6  | Conforme         |
| =FtrdBoulon(12;"10.9")     | 6069.6   | Conforme         |

