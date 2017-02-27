### Presentation

le Gestionnaire de Fond d'Écran se sert du registre pour stocker sa configuration est quelques variables comme le nombre de wallpapers affichés dans un but statistique.

Vous pouvez aller voir ses informations quand vous le voulez en ouvrant **regedit.exe**, et en allant dans :
*HKEY_CURRENT_USER\SOFTWARE\Gestionnaire de Fond d'Écran*

Si vous avez un problème avec le Gestionnaire de Fond d'Écran, vous pouvez supprimer son dossier dans le registre, vous allez perdre sa configuration, mais vous pourrez la refaire.

***

### Explication

Voici les clefs présentent dans le dossier du registre :
 - **Disposition** : C'est la clef qui permet de stocker la disposition de l'affichage des fonds d'écran. *(Valeur par défaut : "Étirer")*
 - **LogicielExterne** : C'est le logiciel qui sera utilisé pour modifier l'image quand on cliquera sur le bouton modifier. *(Valeur par défaut : "C:\\Windows\\System32\\mspaint.exe")*
 - **nbErreur** : Le nombre d'erreurs de lecture de fichiers rencontrées depuis le début. *(Valeur par défaut : 0)*
 - **nbFond"** : Le nombre de fonds d'écran affichés depuis le début. *(Valeur par défaut : 0)*
 - **Rappel** : Permet de savoir si le logiciel doit revenir au numéro où il était quand il a été fermé la dernière fois. *(Valeur par défaut : "True")*
 - **AncienChemin** : le dernier chemin (*path*) utilisé par le logiciel. *(Valeur par défaut : "")*
 - **AncienID** : L'ancien ID utilisé par le logiciel, ne sert à rien si **Rappel** est sur *False*. *(Valeur par défaut : 0)*
 - **MiseAJour** : Affiche un petit message à l'ouverture du logiciel, utilisée pour les mises à jours. *(Valeur par défaut : "False")*
 - **Extensions** : Représente une chaîne de caractères contenant les extensions des fichiers à affichés séparée par un -**;** (point-virgules). *(Valeur par défaut : "png;jpg;jpeg;bmp")*
 - **SousDossier** : Permet de savoir si le logiciel doit parcourir les sous-dossiers du dossier donné. *(Valeur par défaut : "False")*
 - **VerifConstante** : Vérifie la liste fichiers à chaque fois qu'on affiche un fond d'écran, à utiliser seulement sur des dossiers peu volumineux et si on manipule les fichiers en dehors du logiciel. *(Valeur par défaut : "False")*

