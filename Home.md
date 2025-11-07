**Bienvenue sur le wiki du projet referent_data_changement_climatique !**

## Objectif
Ce projet a pour but de fournir des exemples de travaux d'analyses de données pour les étudiants et enseignants en data analyse.

## Description
Il s'agit de fichier avec l'extension .ipynb correspondant chacun a un Notebook Jupyterlab.
Les traitements de données s'y font avec le langage Python 3.

**Il y a les commentaires explicatifs inclus dans chaque fichier jupyterlab fourni.**

## Mise en place de l'environnement local
Après avoir installé Python 3 sur le poste local,  
 executez les commandes suivantes dans un Shell ou "Windows PowerShell" :  
 py -m ensurepip --upgrade
 py -m pip install --upgrade pip

Pour installer chaque librairie utilisée dans les Notebooks, faire :     
 py -m pip install <_nom librairie_>     
 par exemple , pour installer la librairie qui fait des graphiques interactifs 'Plotly':     
py -m pip install plotly

Cas particulier, pour geopandas et toutes ses dépendances, faire :        
pip install 'geopandas[all]'

Pour vérifier la liste des packages et librairies installées :   
py -m pip list

Enfin, pour commencer à faire de la data analyse avec un notebook et le langage Python :   
py -m pip install jupyterlab 

## Lancer le notebook de travail Jupyterlab 
Exécutez les commandes suivantes dans un Shell ou "Windows PowerShell" :   
py -m jupyter lab







