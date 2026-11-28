# Mushroom_Classification

Classification des champignons comestibles et toxiques par des algorithmes de Machine Learning.

## Objectif
Comparer trois algorithmes de classification supervisée (Decision Tree, K-Nearest Neighbors et Random Forest) et étudier l'effet de la taille des données d'entraînement (100 % puis 50 %).

## Jeu de données
« Mushroom Classification » (Kaggle, issu de l'UCI Machine Learning Repository) : 8 124 champignons décrits par 22 caractéristiques morphologiques. La variable cible « class » vaut `e` (comestible) ou `p` (toxique).

## Contenu du dépôt
- `Mushroom_Classification.ipynb` : notebook Google Colab (exploration, prétraitement, entraînement, évaluation).
- `mushrooms.csv` : jeu de données utilisé.
- `README.md` : présentation du projet.

## Méthode
1. Exploration du jeu de données.
2. Encodage One-Hot des variables catégorielles.
3. Séparation train / test (80 % / 20 %, `random_state = 42`, stratifiée).
4. Entraînement des trois modèles avec 100 % puis 50 % de l'ensemble d'entraînement.
5. Évaluation : Accuracy, Precision, Recall, F1-score et matrices de confusion.

## Outils
Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Google Colab, GitHub.

## Auteur
KOCEIR Mohamed Ihab – Master 2 Biotechnologie microbienne, Université Djilali Bounaama – Khemis Miliana (2026–2027).
