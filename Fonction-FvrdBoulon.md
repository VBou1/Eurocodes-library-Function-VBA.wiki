La fonction « FvrdBoulon » renvoie la résistance au cisaillement par plan d’un boulon SB (non précontraint) en [daN]
Eurocode : EC3-1-8 Tab. 3.4 (Essentiellement)


# Ecriture de la fonction
```ruby
Function FvrdBoulon(mx As Integer, Optional Classe As String = "8.8", Optional d0phi2M12M14 As Boolean = False, Optional Fourrure As Double = 0, Optional PlanCisailFiletage As Boolean = True, Optional Norme As String = "NF", Optional M10Galva As Boolean = True) As Variant
```
## Argument Mx de type Integer
Mx correspond au diamètre du boulon

| Arguments possibles  | Signification          |
|----------------------|------------------------|
| 10                   | Boulon de diamètre M10 |
| 12                   | Boulon de diamètre M12 |
| 14                   | Boulon de diamètre M14 |
| 16                   | Boulon de diamètre M16 |
| 18                   | Boulon de diamètre M18 |
| 20                   | Boulon de diamètre M20 |
| 22                   | Boulon de diamètre M22 |
| 24                   | Boulon de diamètre M24 |
| 27                   | Boulon de diamètre M27 |
| 30                   | Boulon de diamètre M30 |
| 33                   | Boulon de diamètre M33 |
| 36                   | Boulon de diamètre M36 |

## Argument Classe de type String [Optionnel]
Représente la classe du boulon. Par défaut = "8.8"

| Arguments possibles | Signification         |
|---------------------|-----------------------|
| 4.6                 | Boulon de classe 4.6  |
| 5.6                 | Boulon de classe 5.6  |
| 5.8                 | Boulon de classe 5.8  |
| 6.8                 | Boulon de classe 6.8  |
| 8.8                 | Boulon de classe 8.8  |
| 10.9                | Boulon de classe 10.9 |

## Argument d0phi2M12M14 de type Boolean [Optionnel]
Prend en compte si le diamètre de perçage de boulons M12 et M14 sont en φ+2.

Par défaut = "FAUX"

| Arguments possibles | Signification                                                                                                                                                                                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TRUE                | Le perçage des boulons M12 et M14 est prévu en φ+2, un coefficient de réduction de 0,85 doit être appliquée sur la résistance de ces derniers conformément au §3.6.1(5) de l’EN1993-1-8 (2005). La réduction n’est pas appliquée aux autres diamètres de boulons. |
| FALSE               | Pas de réduction appliquée à la résistance des boulons.                                                                                                                                                                                                           |

## Argument Fourrure de type Double [Optionnel]
L’argument Fourrure attend de recevoir l’épaisseur t<sub>p</sub> en [mm] de la fourrure ou cale de calcul utilisée. La définition de l’épaisseur de la fourrure est conforme à l’eurocode, notamment le §3.6.1 (13) de l’EN1993-1-8 (2005)

Par défaut = 0
| Arguments possibles | Signification                                                                                                                                                                                                            |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0 ≤ tp < d/3        | La réduction sera calculée selon le §3.6.1(12) de l’EN1993-1-8. Il n’y aura donc pas de réduction appliquée dans ce cas.                                                                                                 |
| d/3 ≤ tp < 2d       | La réduction sera calculée selon le §3.6.1(12) de l’EN1993-1-8.                                                                                                                                                          |
| 2d ≤ tp < ∞         | La réduction sera calculée selon le §3.6.1(12) de l’EN1993-1-8. Si l’argument Norme est égal à [NF], le calcul pourra s’effectuer également mais un message d’avertissement apparaît recommandant de souder la fourrure. |

## Argument PlanCisailFiletage de type Boolean [Optionnel]
Par défaut = "VRAI"

| Arguments possibles | Signification                                                                                                            |
|---------------------|--------------------------------------------------------------------------------------------------------------------------|
| VRAI                | Le plan de cisaillement passe par le filetage du boulon, la section de calcul du boulon est prise en conséquence.        |
| FAUX                | Le plan de cisaillement ne passe pas par le filetage du boulon, la section de calcul du boulon est prise en conséquence. |

## Argument Norme de type String [Optionnel] par défaut [NF]
| Arguments possibles (respecter la casse) | Signification                                                                                  |
|----------------------------------------- |------------------------------------------------------------------------------------------------|
| NF                                       | Prise en compte des Annexes nationales et recommandations NF.                                  |
| EN                                       | Pas de prise en compte des annexes nationales, valeurs recommandées par défaut dans l’Eurocode.|                                                                                                                                                                                                                   

## Argument M10Galva de type Boolean [Optionnel]
Prend en compte si le boulon M10 est galvanisé ou non.

Par défaut = "VRAI"

| Arguments possibles | Signification                                                                                                                                                                                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VRAI                | Le boulon M10 est galvanisé, un coefficient de réduction de 0,85 doit être appliquée sur la résistance de ces derniers conformément à la référence [Métaléttech](https://metaletech.com/2022/12/19/resistance-des-boulons-ordinaires/). La réduction n’est pas appliquée aux autres diamètres de boulons. |
| FAUX               | Pas de réduction appliquée à la résistance des boulons.                                                                                                                                                                                                           |

## Appel de fonctions externes
* [Fonction gammaM](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-gammaM)
* [Fonction Fub](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Fub)

## Exemple de fonctionnement
| Formule                                        | Résultat [daN]   | Commentaire                                                                                                                                                                                                                                                                                                                   |
|------------------------------------------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| =FvrdBoulon(12)                                | 3237.12     | Utilisation la plus simple possible, il n’est fourni que le premier argument (diamètre [12]). La résistance est donnée avec les options par défaut. Nous avons donc la résistance d’un boulon [8.8] dont le plan de cisaillement passe par le filetage, sans calage et avec un perçage par défaut (φ+1 dans le cas d’un M12). |
| =FvrdBoulon(12;;VRAI)                          | 2751.552    | Ici l’argument d0phi2M12M14 est [VRAI], ce n’est pas son état par défaut. Comme le boulon est toujours de diamètre 12, une réduction de 0,85 lui est appliquée.                                                                                                                                                               |
| =FvrdBoulon(16;;VRAI)                          | 6028.8      | Même chose que précédemment mais avec un diamètre 16. Cette fois, la réduction ne s’applique pas car cela ne concerne que les boulons M12 et M14. On obtient bien la résistance « standard » d’un boulon M16                                                                                                                  |
| "=FvrdBoulon(16;""8.8"";;10)"                  | 5494.602532 | Boulon M16 standard. La classe 8.8 est précisée ici mais cela n’a aucune incidence, elle pourrait ne pas être fournie. En revanche le paramètre Fourrure reçoit la valeur 10 mm. La réduction de résistance correspondante est calculée et appliquée.                                                                         |
| "=FvrdBoulon(16;""10.9"";VRAI;35;FAUX;""EN"")" | 5962.712446 | Utilisation de plusieurs paramètres ensemble. On a dans l’ordre : boulon M[16], Classe [10.9], perçage de M12 et M14 en φ+2 [VRAI], Fourrure d’épaisseur [35]mm, Plan de cisaillement dans le filetage [FAUX] et Norme [EN] utilisée sans annexes nationales.                                                                  |
|                                                |             |                                                                                                                                                                                                                                                                                                                               |




## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions EC3-1-8.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-EC3_1_8.xlam), module Boulons.

# Validation de la fonction
Les valeurs des résistances F<sub>v,Rd</sub> sont comparées avec celles fournies par le logiciel « Boulons – Capacités nominales » en Version 2015.720.1.0 du CTICM téléchargeable sur le site.

## Vérification 01
Tous les arguments Optionnels sont laissés par défaut, tous les diamètres de boulons sont testés et un diamètre non existant est testé.

| Formule         | Résultat | Résultat attendu |
|-----------------|----------|------------------|
| =FvrdBoulon(12) | 3237     | Conforme         |
| =FvrdBoulon(14) | 4416     | Conforme         |
| =FvrdBoulon(16) | 6029     | Conforme         |
| =FvrdBoulon(18) | 7373     | Conforme         |
| =FvrdBoulon(20) | 9408     | Conforme         |
| =FvrdBoulon(22) | 11635    | Conforme         |
| =FvrdBoulon(24) | 13555    | Conforme         |
| =FvrdBoulon(27) | 17626    | Conforme         |
| =FvrdBoulon(30) | 21542    | Conforme         |
| =FvrdBoulon(31) | #VALEUR! | Conforme         |


## Vérification 02
Tous les arguments Optionnels sont laissés par défaut à l’exception de la classe de boulon en [10.9], tous les diamètres de boulons sont testés et un diamètre non existant est testé.

| Formule                | Résultat | Résultat attendu |
|------------------------|----------|------------------|
| =FvrdBoulon(12;"10.9") | 3372     | Conforme         |
| =FvrdBoulon(14;"10.9") | 4600     | Conforme         |
| =FvrdBoulon(16;"10.9") | 6280     | Conforme         |
| =FvrdBoulon(18;"10.9") | 7680     | Conforme         |
| =FvrdBoulon(20;"10.9") | 9800     | Conforme         |
| =FvrdBoulon(22;"10.9") | 12120    | Conforme         |
| =FvrdBoulon(24;"10.9") | 14120    | Conforme         |
| =FvrdBoulon(27;"10.9") | 18360    | Conforme         |
| =FvrdBoulon(30;"10.9") | 22440    | Conforme         |
| =FvrdBoulon(31;"10.9") | #VALEUR! | Conforme         |

## Vérification 03
Argument par défaut mais test de l’utilisation de l’argument d0phi2M12M14. Seuls les boulons M12 et M14 doivent être affectés.

| Formule               | Résultat | Commentaire                                |
|-----------------------|----------|--------------------------------------------|
| =FvrdBoulon(12;;VRAI) | 2752     | Application du coefficient réducteur 0,85  |
| =FvrdBoulon(14;;VRAI) | 3754     | Application du coefficient réducteur 0,85  |
| =FvrdBoulon(16;;VRAI) | 6029     | Pas d'application du coefficient réducteur |
| =FvrdBoulon(12;;test) | #VALEUR! | Erreur dans l'application du coefficient   |

## Vérification 04
Arguments par défaut mais test de l’utilisation de l’argument Fourrure. La résistance est réduite à partir d’une épaisseur de d/3 de calage. Au-delà d’un calage supérieur à 2d avec l’argument Norme [NF], le calcul se poursuit mais avec l’apparition d’un message d’avertissement.

| Formule                         | Résultat    | Commentaire                                | Résultat attendu |
|---------------------------------|-------------|--------------------------------------------|------------------|
| =FvrdBoulon(12;;VRAI)           | 2751.552    | Application du coefficient réducteur 0,85  | Conforme         |
| =FvrdBoulon(14;;VRAI)           | 3753.6      | Application du coefficient réducteur 0,85  | Conforme         |
| =FvrdBoulon(16;;VRAI)           | 6028.8      | Pas d'application du coefficient réducteur | Conforme         |
| =FvrdBoulon(12;;test)           | #VALUE!     | Erreur dans l'application du coefficient   | Conforme         |
| =FvrdBoulon(12;;;-1)            | #VALUE!     |                                            | Conforme         |
| =FvrdBoulon(12;;;0)             | 3237.12     |                                            | Conforme         |
| =FvrdBoulon(12;;;4)             | 3237.12     |                                            | Conforme         |
| =FvrdBoulon(12;;;5)             | 3149.63027  |                                            | Conforme         |
| =FvrdBoulon(12;;;23)            | 2118.842182 |                                            | Conforme         |
| =FvrdBoulon(12;;;24)            | 2081.005714 | Apparition du message d'avertissement      | Conforme         |
| "=FvrdBoulon(12;;;0;;""EN"")"   | 3237.12     |                                            | Conforme         |
| "=FvrdBoulon(12;;;23;;""EN"")"  | 2118.842182 |                                            | Conforme         |
| "=FvrdBoulon(12;;;24;;""aze"")" | #VALUE!     | Pas d'apparition de message                | Conforme         |
| "=FvrdBoulon(12;;;24;;""EN"")"  | 2081.005714 | Pas d'apparition de message                | Conforme         |
| =FvrdBoulon(16;;;5)             | 6028.8      |                                            | Conforme         |
| =FvrdBoulon(16;;;6)             | 5946.213699 |                                            | Conforme         |

## Vérification 05
Arguments par défaut mais test de l’utilisation de l’argument PlanCisailFiletage. Le test est également l’occasion de vérifier que les données de section des boulons entrés sont correctes.

| Formule                  | Résultat | Résultat attendu |
|--------------------------|----------|------------------|
| =FvrdBoulon(12;;;;FAUX)  | 4339     | Conforme         |
| =FvrdBoulon(14;;;;FAUX)  | 5914     | Conforme         |
| =FvrdBoulon(16;;;;FAUX)  | 7718     | Conforme         |
| =FvrdBoulon(18;;;;FAUX)  | 9754     | Conforme         |
| =FvrdBoulon(20;;;;FAUX)  | 12058    | Conforme         |
| =FvrdBoulon(22;;;;FAUX)  | 14592    | Conforme         |
| =FvrdBoulon(24;;;;FAUX)  | 17357    | Conforme         |
| =FvrdBoulon(27;;;;FAUX)  | 21965    | Conforme         |
| =FvrdBoulon(30;;;;FAUX)  | 27110    | Conforme         |
| =FvrdBoulon(31;;;;FAUX)  | #VALEUR! | Conforme         |

## Vérification 06
Ajout d'une gamme de classe de boulon plus étendue (4.6, 4.8, 5.6, 5.8, 6.8), contrôle avec TB-M Version 1.1 du cticm

| Formule                | Résultat | Résultat attendu |
|------------------------|----------|------------------|
| =FvrdBoulon(12;"4.6")  | 1619     | Conforme         |
| =FvrdBoulon(12;"4.8")  | 1349     | Conforme         |
| =FvrdBoulon(12;"5.6")  | 2023     | Conforme         |
| =FvrdBoulon(12;"5.8")  | 1686     | Conforme         |
| =FvrdBoulon(12;"6.8")  | 2023     | Conforme         |

## Vérification 07
Ajout des sections de boulons M33 et M36, contrôles avec TB-M Version 1.1 du cticm et calculs manuels
| Formule                  | Résultat | Résultat attendu |
|--------------------------|-----------|-----------------|
| =FvrdBoulon(33)          | 26650     | Conforme        |
| =FvrdBoulon(33;;;;FAUX)  | 32832     | Conforme        |
| =FvrdBoulon(36)          | 31373     | Conforme        |
| =FvrdBoulon(36;;;;FAUX)  | 39086     | Conforme        |

## Vérification 08
Ajout de la section de boulon M10, galvanisé ou non, contrôle avec TB-M Version 1.1 du cticm et calculs manuels
| Formule                        | Résultat | Résultat attendu |
|--------------------------------|-----------|-----------------|
| =FvrdBoulon(10)                | 1893      | Conforme        |
| =FvrdBoulon(10;;;;;;FAUX)      | 2227      | Conforme        |
| =FvrdBoulon(10;;;;FAUX;;FAUX)  | 3014      | Conforme        |