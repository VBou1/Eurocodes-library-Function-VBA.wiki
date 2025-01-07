La fonction "VerifNomSectionI" retourne le nom de la section entrée au format d’écriture tel qu’écrit dans le catalogue Arcelor si la section est reconnue. Si la section n’est pas reconnue, aucune modification n’est effectuée et le nom renvoyé est le même que celui donné.
Cela permet une certaine liberté dans la façon d’écrire le nom des sections.

# Ecriture de la fonction
```ruby
Function VerifNomSection(Nom As String) As String
```
## Argument Nom de type String

| Arguments possibles | Exemple                  |
|---------------------|--------------------------|
| Tout texte          | Ipe100, IPE 100, Hea 200 |


## Appel de fonctions externes
* Aucune fonction externe utilisée

## Exemple de fonctionnement

| Entrée    | Résultat   | Commentaire                                                                                            |
|-----------|------------|--------------------------------------------------------------------------------------------------------|
| ipe100    | IPE 100    | Formatage reconnu                                                                                      |
| IPE 100   | IPE 100    | Formatage reconnu                                                                                      |
| ipe 110   | IPE 110    | Formatage reconnu, même si la section n'existe pas, ce n'est pas le rôle de cette fonction             |
| ipeaa 100 | IPE AA 100 | Formatage reconnu                                                                                      |
| 100 ipe   | 100 ipe    | Ici le format d'écriture n'est pas reconnu, la donnée d'entrée est fournie sans modification en sortie |
| hea200    | HE 200 A   | Formatage reconnu                                                                                      |
| he100     | he100      | Nom non reconnu, pas de modification                                                                   |



## Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions Base de donnees sections.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-Base-de-donn%C3%A9es-sections.xlam), module BDD.

# Validation de la fonction
La validation de cette fonction est effectuée en même temps que la validation de la fonction "[Beam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fonction-Beam)". En effet, la présente fonction est appelée automatiquement par la fonction "Beam" dans le but de simplifier l'utilisation de cette dernière.

