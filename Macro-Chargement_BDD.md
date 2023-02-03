# Description générale
A l'ouverture d'un fichier Excel il est chargé en mémoire la base de donnée des profilés pré-enregistrée.

Il s’agit en réalité de l’exécution de 5 « Sub » qui s’exécutent dès l’ouverture d’un fichier Excel. Ils ont pour fonction d’enregistrer le contenu du catalogue dans un tableau de variable de type « Profil ».

Les Sub sont :
* Chargement_BDD
* Chargement_BDDsuite1
* Chargement_BDDsuite2
* Chargement_BDDsuite3
* Chargement_BDDsuite4

Ces Sub ont eux-mêmes été écrits automatiquement par une procédure qui n’apparait pas dans le fichier.

Il apparait une variable "Nombreprofiles" qui correspond au nombre de profils enregistrés dans la base de donnée. Dans l'éventualité ou l'on souhaiterait agrandir la base de donnée, ce nombre serait à modifier en conséquence directement dans le code.

# Module de classe Profil
Permet le fonctionnement de la fonction et le chargement des données en tableau. Une nouvelle classe est crée il s’agit de la classe « Profil » listant toutes les caractéristiques du catalogue Arcelor 2021 d’un profil.

# Appel de fonctions externes
* Chargement_BDD
* Chargement_BDDsuite1
* Chargement_BDDsuite2
* Chargement_BDDsuite3
* Chargement_BDDsuite4


# Exemple de fonctionnement
Se lance à l'ouverture d'un fichier Excel.


# Ou trouver la fonction
La fonction se trouve dans le fichier [Fonctions Base de donnees sections.xlam](https://github.com/VBou1/Eurocodes-library-Function-VBA/wiki/Fichier-Fonctions-Base-de-donn%C3%A9es-sections.xlam), module BDD.

