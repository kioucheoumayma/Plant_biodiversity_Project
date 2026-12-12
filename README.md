# Plant_Biodiversity_Project

## Objectif
Réaliser une analyse descriptive reproductible de données biologiques portant sur cinq espèces végétales observées dans quatre sites.

## Structure
- `data/plant_data.csv` : données brutes exportées depuis le fichier Excel fourni.
- `notebooks/analyse.ipynb` : notebook d'importation, de contrôle, de nettoyage, d'analyse et de visualisation.
- `results/plant_data_clean.csv` : données nettoyées.
- `results/summary_by_species.csv` : statistiques descriptives par espèce.
- `results/summary_by_site.csv` : moyennes par site.
- `figures/` : graphiques exportés.

## Variables
`Species`, `Site`, `Temperature`, `Rainfall`, `Height`, `Leaf_area`, `Biomass`.

## Méthode de nettoyage
Les espaces superflus des variables catégorielles sont supprimés, les doublons exacts sont retirés et les valeurs numériques manquantes sont remplacées par la médiane de leur colonne. Le fichier brut est conservé sans modification.

## Exécution
Ouvrir `notebooks/analyse.ipynb` dans Jupyter Notebook ou JupyterLab et exécuter toutes les cellules dans l'ordre.

Dépendances : Python, pandas, matplotlib, openpyxl.

## Limites
L'analyse est descriptive. Les relations observées ne démontrent pas une causalité. Les unités des variables ne sont pas précisées dans le fichier source.
