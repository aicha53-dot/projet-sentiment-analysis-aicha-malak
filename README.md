# Projet 2 - Analyse de Sentiments sur Avis Clients

## Binôme
- Aicha El Bekali
- Malak Achari

## Module
Stratégies d'exploration de données - Data & AI

## Objectif
Ce projet consiste à développer un système automatique capable de classifier des avis clients en sentiments positifs ou négatifs.

Les méthodes à comparer sont :
- Bag of Words
- TF-IDF
- BERT

## Dataset utilisé
Dataset : Amazon Fine Food Reviews  
Source : Kaggle - Stanford Network Analysis Project

Le fichier principal utilisé est :

data/Reviews.csv

Pour des raisons de taille, le dataset n'est pas inclus dans le dépôt GitHub.

## Installation du dataset
1. Télécharger le dataset Amazon Fine Food Reviews depuis Kaggle.
2. Décompresser le fichier.
3. Placer le fichier Reviews.csv dans le dossier :

data/Reviews.csv

Le nom du fichier doit rester exactement :

Reviews.csv

## Structure du projet

projet_sentiment_analysis/
├── data/
│   └── Reviews.csv
├── figures/
├── notebooks/
│   └── Projet_Aicha_Malak.ipynb
├── outputs/
├── report/
├── README.md
├── requirements.txt
└── .gitignore

## État d'avancement

- Phase 0 : Préparation du projet — terminée
- Phase 1 : Chargement et exploration des données — terminée
- Phase 2 : Prétraitement NLP — à faire
- Phase 3 : Bag of Words — à faire
- Phase 4 : TF-IDF — à faire
- Phase 5 : Modèles classiques — à faire
- Phase 6 : BERT — à faire
- Phase 7 : Visualisations finales — à faire
- Phase 8 : Discussion scientifique — à faire
- Phase 9 : Finalisation — à faire

## Résultats Phase 1

Après suppression des avis neutres :

- Taille initiale : 568454 avis
- Taille après suppression des avis neutres : 525814 avis
- Avis positifs : 443777, soit 84.4 %
- Avis négatifs : 82037, soit 15.6 %
- Le dataset est fortement déséquilibré en faveur des avis positifs
- Longueur moyenne globale : 79.02 mots
- Longueur moyenne des avis positifs : 77.30 mots
- Longueur moyenne des avis négatifs : 88.31 mots

## Remarque importante

Le dataset complet n'est pas poussé sur GitHub. Chaque membre du binôme doit télécharger Reviews.csv et le placer dans data/.
