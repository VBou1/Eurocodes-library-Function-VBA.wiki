La fonction Beam retourne la caractéristique demandée d’une section souhaitée ou renvoie une erreur « #VALEUR ! » (xlErrValue) si la demande est erronée.

# Ecriture de la fonction
```ruby
Function Beam(Nom As String, Caracteristique As String) As Variant
```
## Argument Nom de type String

| Arguments possibles           | Exemple                                      |
|-------------------------------|----------------------------------------------|
| Tout IPE du catalogue Arcelor | IPE AA 80; IPE 200; IPE O 220; IPE 750 x 134 |
| Tout HE du catalogue Arcelor  | HE 100 AA; HE 220 A; HE 360 M; HE 1000 x 584 |

## Argument Caractéristique de type String

| Arguments possibles | Type    | Signification et unitée                                                                                                              |
|---------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------|
| Nom                 | String  | Nom du profil tel qu’il apparaît dans le catalogue correspondant                                                                     |
| G                   | Double  | [kg/m] Poids du profil par mètre linéaire                                                                                            |
| h                   | Double  | [mm]   Hauteur du profil                                                                                                             |
| b                   | Double  | [mm]   Largeur du profil                                                                                                             |
| tw                  | Double  | [mm]   Epaisseur de l'âme                                                                                                            |
| tf                  | Double  | [mm]   Epaisseur de la semelle                                                                                                       |
| r                   | Double  | [mm]   rayon de congé                                                                                                                |
| A                   | Double  | [mm²]  Aire de section                                                                                                               |
| hi                  | Double  | [mm]   hauteur intérieur entre les ailes                                                                                             |
| d                   | Double  | [mm]   hauteur de la portion droite d'âme                                                                                            |
| phi                 | Variant | [mm]   diamètre de boulon maximal || ou renvoi du texte ""-"" si pas de données"                                                    |
| pmin                | Variant | [mm]   entraxe minimal admissible pour de boulon maximal || ou renvoi du texte ""-"" si pas de données"                             |
| pmax                | Variant | [mm]   entraxe maximal admissible pour boulon de diamètre maximal || ou renvoi du texte ""-"" si pas de données"                    |
| Al                  | Double  | [m²/m] surface à peindre par unité de longueur                                                                                       |
| Ag                  | Double  | [m²/t] surface à peindre par unité de masse                                                                                          |
| Iy                  | Double  | [mm4] Inertie de flexion autour de l'axe principal y                                                                                 |
| Wely                | Double  | [mm3] module de flexion élastique autour de l'axe principal y                                                                        |
| Wply                | Double  | [mm3] module de flexion plastique autour de l'axe principal y                                                                        |
| iyy                 | Double  | [mm]   rayon de giration autour de l'axe principal y                                                                                 |
| Avz                 | Double  | [mm²]  aire de cisaillement                                                                                                          |
| Iz                  | Double  | [mm4] Inertie de flexion autour de l'axe principal z                                                                                 |
| Welz                | Double  | [mm3] module de flexion élastique autour de l'axe principal z                                                                        |
| Wplz                | Double  | [mm3] module de flexion plastique autour de l'axe principal z                                                                        |
| izz                 | Double  | [mm]   rayon de giration autour de l'axe principal z                                                                                 |
| Ss                  | Double  | [mm]   longueur d'appui rigide de l'aile                                                                                             |
| It                  | Double  | [mm4] moment d'inertie de torsion                                                                                                    |
| Iw                  | Double  | [mm6] moment d'inertie de gauchissement                                                                                              |
| ClasseFlexS235      | Variant | Classe d'un profil de nuance S235 sous flexion pure selon son axe principal fort (y) || ou renvoi du texte ""-"" si pas de données" |
| ClasseFlexS355      | Variant | Classe d'un profil de nuance S355 sous flexion pure selon son axe principal fort (y) || ou renvoi du texte ""-"" si pas de données" |
| ClasseFlexS460      | Variant | Classe d'un profil de nuance S460 sous flexion pure selon son axe principal fort (y) || ou renvoi du texte ""-"" si pas de données" |
| ClasseCompS235      | Variant | Classe d'un profil de nuance S235 sous compression pure || ou renvoi du texte ""-"" si pas de données"                              |
| ClasseCompS355      | Variant | Classe d'un profil de nuance S355 sous compression pure || ou renvoi du texte ""-"" si pas de données"                              |
| ClasseCompS460      | Variant | Classe d'un profil de nuance S460 sous compression pure || ou renvoi du texte ""-"" si pas de données"                              |


## Appel de fonctions externes
* Appel de la fonction [VerifNomSection](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-VerifNomSection) du même fichier [Fonction Base de données](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-Base-de-donn%C3%A9es-sections.xlam)
* Appel de la fonction ALam
* Appel de la fonction hiLam
* Appel de la fonction dLam
* Appel de la fonction AlLam
* Appel de la fonction AgLam
* Appel de la fonction IyLam
* Appel de la fonction IzLam
* Appel de la fonction WelyLam
* Appel de la fonction WplyLam
* Appel de la fonction iyyLam
* Appel de la fonction AvzLam
* Appel de la fonction WelzLam
* Appel de la fonction WplzLam
* Appel de la fonction izzLam
* Appel de la fonction SsLam
* Appel de la fonction ItLam
* Appel de la fonction IwLam

## Exemple de fonctionnement

| Formule                       | Résultat | Commentaire                        |
|-------------------------------|----------|------------------------------------|
| "=Beam(""IPE A 120"";""Iy"")" | 2573615  | Inertie selon y en [mm^4]          |
| "=Beam(""IPE 450"";""G"")"    | 77.6     | Masse par mètre linéaire en [Kg/m] |
| "=Beam(""HE 200 A"";""h"")"   | 190      | Hauteur h du profil en [mm]        |
| "=Beam(""hea200"";""h"")"     | 190      | Hauteur h du profil en [mm]        |
| "=Beam(""HE 360 B"";""A"")"   | 18063    | Section en [mm²]                   |


## Ou trouver la fonction
La fonction se trouve dans le fichier [BDD_CM.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-BDD_CM.xlam), module BDD_Section_I.

# Validation de la fonction
La vérification ici est une simple lecture des résultats fournis et une comparaison avec les résultats lus sur le catalogue Arcelor de référence (Version 2021) ou calculs manuels basés sur les formules Arcelor.

| Formule        | Résultat    | Résultat attendu |   | Paramètres utilisés |                |
|----------------|-------------|------------------|---|---------------------|----------------|
|                |             |                  |   | 1er paramètre       | 2eme paramètre |
| =Beam(E3;F3)   | 4.9         | Correct          |   | IPE AA 80           | G              |
| =Beam(E4;F4)   | 78          | Correct          |   | IPE AA 80           | h              |
| =Beam(E5;F5)   | 46          | Correct          |   | IPE AA 80           | b              |
| =Beam(E6;F6)   | 3.2         | Correct          |   | IPE AA 80           | tw             |
| =Beam(E7;F7)   | 4.2         | Correct          |   | IPE AA 80           | tf             |
| =Beam(E8;F8)   | 5           | Correct          |   | IPE AA 80           | r              |
| =Beam(E9;F9)   | 630         | Correct          |   | IPE AA 80           | A              |
| =Beam(E10;F10) | 69.6        | Correct          |   | IPE AA 80           | hi             |
| =Beam(E11;F11) | 59.6        | Correct          |   | IPE AA 80           | d              |
| =Beam(E12;F12) | -           | Correct          |   | IPE AA 80           | phi            |
| =Beam(E13;F13) | -           | Correct          |   | IPE AA 80           | pmin           |
| =Beam(E14;F14) | -           | Correct          |   | IPE AA 80           | pmax           |
| =Beam(E15;F15) | 0.325       | Correct          |   | IPE AA 80           | Al             |
| =Beam(E16;F16) | 65.62       | Correct          |   | IPE AA 80           | Ag             |
| =Beam(E17;F17) | 641000      | Correct          |   | IPE AA 80           | Iy             |
| =Beam(E18;F18) | 16400       | Correct          |   | IPE AA 80           | Wely           |
| =Beam(E19;F19) | 18900       | Correct          |   | IPE AA 80           | Wply           |
| =Beam(E20;F20) | 31.9        | Correct          |   | IPE AA 80           | iyy            |
| =Beam(E21;F21) | 300         | Correct          |   | IPE AA 80           | Avz            |
| =Beam(E22;F22) | 68500       | Correct          |   | IPE AA 80           | Iz             |
| =Beam(E23;F23) | 2980        | Correct          |   | IPE AA 80           | Welz           |
| =Beam(E24;F24) | 4700        | Correct          |   | IPE AA 80           | Wplz           |
| =Beam(E25;F25) | 10.4        | Correct          |   | IPE AA 80           | izz            |
| =Beam(E26;F26) | 17.5        | Correct          |   | IPE AA 80           | Ss             |
| =Beam(E27;F27) | 3830        | Correct          |   | IPE AA 80           | It             |
| =Beam(E28;F28) | 90000000    | Correct          |   | IPE AA 80           | Iw             |
| =Beam(E29;F29) | 1           | Correct          |   | IPE AA 80           | ClasseFlexS235 |
| =Beam(E30;F30) | 1           | Correct          |   | IPE AA 80           | ClasseFlexS355 |
| =Beam(E31;F31) | -           | Correct          |   | IPE AA 80           | ClasseFlexS460 |
| =Beam(E32;F32) | 1           | Correct          |   | IPE AA 80           | ClasseCompS235 |
| =Beam(E33;F33) | 1           | Correct          |   | IPE AA 80           | ClasseCompS355 |
| =Beam(E34;F34) | -           | Correct          |   | IPE AA 80           | ClasseCompS460 |
| =Beam(E35;F35) | #VALUE!     | Correct          |   | IPE AA 80           | Aa             |
| =Beam(E36;F36) | #VALUE!     | Correct          |   | IPE AA 80           |                |
| =Beam(E37;F37) | 4.9         | Correct          |   | ipe80aa             | G              |
| =Beam(E38;F38) | #VALUE!     | Correct          |   |                     | G              |
| =Beam(E39;F39) | 584         | Correct          |   | HE 1000 x 584       | G              |
| =Beam(E40;F40) | 1056        | Correct          |   | HE 1000 x 584       | h              |
| =Beam(E41;F41) | 314         | Correct          |   | HE 1000 x 584       | b              |
| =Beam(E42;F42) | 36          | Correct          |   | HE 1000 x 584       | tw             |
| =Beam(E43;F43) | 64          | Correct          |   | HE 1000 x 584       | tf             |
| =Beam(E44;F44) | 30          | Correct          |   | HE 1000 x 584       | r              |
| =Beam(E45;F45) | 74370       | Correct          |   | HE 1000 x 584       | A              |
| =Beam(E46;F46) | 928         | Correct          |   | HE 1000 x 584       | hi             |
| =Beam(E47;F47) | 868         | Correct          |   | HE 1000 x 584       | d              |
| =Beam(E48;F48) | M 27        | Correct          |   | HE 1000 x 584       | phi            |
| =Beam(E49;F49) | 154         | Correct          |   | HE 1000 x 584       | pmin           |
| =Beam(E50;F50) | 208         | Correct          |   | HE 1000 x 584       | pmax           |
| =Beam(E51;F51) | 3.24        | Correct          |   | HE 1000 x 584       | Al             |
| =Beam(E52;F52) | 5.56        | Correct          |   | HE 1000 x 584       | Ag             |
| =Beam(E53;F53) | 12461000000 | Correct          |   | HE 1000 x 584       | Iy             |
| =Beam(E54;F54) | 23600000    | Correct          |   | HE 1000 x 584       | Wely           |
| =Beam(E55;F55) | 28039000    | Correct          |   | HE 1000 x 584       | Wply           |
| =Beam(E56;F56) | 409.3       | Correct          |   | HE 1000 x 584       | iyy            |
| =Beam(E57;F57) | 40320       | Correct          |   | HE 1000 x 584       | Avz            |
| =Beam(E58;F58) | 334300000   | Correct          |   | HE 1000 x 584       | Iz             |
| =Beam(E59;F59) | 2130000     | Correct          |   | HE 1000 x 584       | Welz           |
| =Beam(E60;F60) | 3475000     | Correct          |   | HE 1000 x 584       | Wplz           |
| =Beam(E61;F61) | 67          | Correct          |   | HE 1000 x 584       | izz            |
| =Beam(E62;F62) | 199.1       | Correct          |   | HE 1000 x 584       | Ss             |
| =Beam(E63;F63) | 71538737.68 | Correct          |   | HE 1000 x 584       | It             |
| =Beam(E64;F64) | 8.124E+13   | Correct          |   | HE 1000 x 584       | Iw             |
| =Beam(E65;F65) | 1           | Correct          |   | HE 1000 x 584       | ClasseFlexS235 |
| =Beam(E66;F66) | 1           | Correct          |   | HE 1000 x 584       | ClasseFlexS355 |
| =Beam(E67;F67) | 1           | Correct          |   | HE 1000 x 584       | ClasseFlexS460 |
| =Beam(E68;F68) | 1           | Correct          |   | HE 1000 x 584       | ClasseCompS235 |
| =Beam(E69;F69) | 1           | Correct          |   | HE 1000 x 584       | ClasseCompS355 |
| =Beam(E70;F70) | 2           | Correct          |   | HE 1000 x 584       | ClasseCompS460 |
| =Beam(E71;F71) | #VALUE!     | Correct          |   | HE 1000 x 584       | Aa             |
| =Beam(E72;F72) | #VALUE!     | Correct          |   | HE 1000 x 584       |                |
| =Beam(E73;F73) | #VALUE!     | Correct          |   |                     | G              |

