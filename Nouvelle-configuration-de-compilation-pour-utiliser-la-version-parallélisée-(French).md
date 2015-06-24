## Création d'une nouvelle configuration

Dans _Project explorer_, clique-droit sur _tototl_ puis aller dans _Properties_. 

![](https://cloud.githubusercontent.com/assets/12256649/8329435/c8fb34aa-1a79-11e5-8c02-e2c2702a27dd.png)

Dans_ C/C++ Build_, cliquer sur _Manage Configurations…_ .

![](https://cloud.githubusercontent.com/assets/12256649/8329415/8e9887d6-1a79-11e5-9a1e-bfa13ed44862.png)

Dans la nouvelle fenêtre, cliquer sur le bouton _New…_ .

![](https://cloud.githubusercontent.com/assets/12256649/8329228/f9771b32-1a77-11e5-91e7-71b005bf5b5d.png)

Dans la nouvelle fenêtre _Create New Configuration_, ajouter le nom **openmp** dans la partie _Name_ et ce qu'elle fait dans la partie _Description_. Dans _Copy setting form_, selectionner _Existing configuration_ en prenant **Release**. Pour finir, cliquer sur _OK_.

Selectionner ensuite **openmp** dans la fenêtre précédente puis cliquer sur _Set Active_. Pour finir, cliquer sur _OK_.

![](https://cloud.githubusercontent.com/assets/12256649/8329489/154e347e-1a7a-11e5-8b37-8373cc5c1e03.png)

A nouveau, dans _C/C++ Build_, mettre Configuration sur **openmp**. Ensuite, aller dans le sous-menu à gauche _Settings_ puis dans la partie _Tool Settings_, selectionner _Miscellanous_ dans _GCC C++ Compiler_. Dans _Other flags_, ajouter le flag **-DOPENMP** à la liste. Toujours dans _Tool Settings_, cliquer sur _GCC C++ Linker_ puis dans la partie _Libraries_, ajouter **gomp** et remplacer **benchlpaggreg** par **openmplpaggreg**. Aller suite dans l'onglet _Build Artifact_ et ajouter **-openmp** à la suite de **{PROJNAME}** dans _Artifact name_. Pour finir, cliquer sur _OK_.

Dans Project explorer, clique-droit sur _tototl_ et cliquer sur _Build Project_ pour compiler.

## Mise à jour du makefile

On modifie ensuite le makefile se trouvant le répertoire _tototl_.
Ajout des lignes :

    openmp :
    	(cd openmp; make)

    install-openmp:
    	cp openmp/${OBJ}-openmp /usr/bin/

Dans _.PHONY_, ajout de la règle **release-openmp** et **install-openmp**.

Dans la cible _clean_, ajout de la ligne :

    (cd openmp; make clean)
