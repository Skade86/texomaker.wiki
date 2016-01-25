Qu'est-ce que TeXoMaker ?
==============



Créer une base
==============

Exécutables LaTeX
-----------------

Cliquer sur `Réglages généraux` pour vérifier si TeXoMaker a bien trouvé
l’emplacement des exécutables LaTeX.

<img src="images/texomaker-1.png" width="200">

![Images](images/texomaker-1.png)

Si le programme a trouvé les exécutables (ce qui doit être le cas avec
la distribution TeXLive normalement), on doit obtenir une fenêtre comme
ci-dessous :

![Images](images/texomaker-2.png)

Création de la base
-------------------

Cliquer sur `Créer une base` :

![Images](images/texomaker-3.png)

Choisir un emplacement et un nom :

![Images](images/texomaker-4.png)

On arrive alors à une fenêtre pour configurer la base.

On peut ajouter des métadonnées (Année, Source, ...) :

![Images](images/texomaker-5.png)

On doit surtout ajouter le préambule LaTeXqui sera utilisé pour compiler
les exercices :

![Images](images/texomaker-6.png)

Par exemple :

![Images](images/texomaker-7.png)

Enfin l’onglet `Options de compilation` permet de choisir la manière de
compiler les exercices (`latex`, `pdflatex` ou `tex`).

Une fois cliqué sur `Accepter`, on arrive alors sur la base vide :

![Images](images/texomaker-8.png)

Gérer les exercices
===================

Ajouter un exercice
-------------------

Prenons l’exemple de l’exercice suivant :

![Images](images/texomaker-9.png)

On voit que la spécificité d’un exercice pour TeXoMaker réside dans
l’en-tête dans laquelle on ajoute la liste des métadonnées désirées.
Dans le cas où il y a des fichiers de figure, il faut les déclarer
également afin de permettre la sauvegarde et l’exportation des bases
TeXoMaker.

Pour ajouter un exercice il suffit de cliquer sur le signe $+$ vert du
menu. Et de choisir le fichier .tex désiré. On peut également
sélectionner plusieurs fichiers d’un même dossier en même temps.

Si la compilation se passe bien, on arrive alors à :

![Images](images/texomaker-10.png)

Si la compilation échoue, une fenêtre s’ouvre avec les erreurs
rencontrées. Un fichier `nom-de-fichier-preview.tex` est alors présent
dans le répertoire du fichier d’exercice, il peut être utiliser pour
tester la compilation. La majorité des échecs de compilation proviennent
de l’absence d’un package.
