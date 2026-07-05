# 📈 Prédiction Conforme : Split Conformal Prediction (SCP) & Conformalized Quantile Regression (CQR)

## 📖 Présentation

Ce projet présente une implémentation en **R** de deux méthodes modernes de quantification de l'incertitude des prédictions :

- Split Conformal Prediction (SCP)
- Conformalized Quantile Regression (CQR)

L'objectif est de construire des **intervalles ou  des ensembles de prédiction fiables**, capables de garantir un niveau de couverture fixé (90 % dans ce projet), sans faire d'hypothèses fortes sur la distribution des données.

L'étude combine les fondements théoriques de la prédiction conforme avec une application pratique sur un jeu de données de risque cardiovasculaire.

---

## 🎯 Objectifs

- Comprendre les principes de la prédiction conforme.
- Implémenter les méthodes SCP et CQR sous R.
- Construire des intervalles de prédiction avec garantie statistique.
- Comparer les performances des deux approches.
- Évaluer la couverture empirique et la largeur des intervalles.

---

##  Structure du dépôt

- `PredictionConforme.Rmd` : Code complet du projet.
- `Rapport.pdf` : Rapport détaillant les aspects théoriques et expérimentaux.
- `Images/` : Figures et graphiques produits durant l'étude.
- `README.md`

---

## 🛠️ Méthodologie

Le projet suit les étapes suivantes :

1. Préparation et séparation des données (Entraînement / Calibration / Test).
2. Implémentation du Split Conformal Prediction (SCP).
3. Implémentation du Conformalized Quantile Regression (CQR).
4. Construction des intervalles de prédiction.
5. Évaluation des performances.

---

## 📊 Résultats obtenus

### Split Conformal Prediction (SCP)

- Couverture empirique : **90.73 %**
- Largeur moyenne des intervalles : **12.89**

### Conformalized Quantile Regression (CQR)

- Couverture empirique : **91.27 %**
- Largeur moyenne des intervalles : **13.56**

Les résultats montrent que les deux méthodes atteignent le niveau de couverture attendu, tandis que le CQR produit des intervalles plus adaptatifs selon les profils des observations.

---

## 📚 Notions abordées

- Régression quantile
- Quantiles empiriques
- Scores de non-conformité
- Calibration conforme
- Échangeabilité
- Garanties de couverture
- Validation statistique
- Quantification de l'incertitude

---

## 🧰 Technologies utilisées

- **R**
- quantreg
- tidyverse
- ggplot2
- dplyr

---

## 📈 Visualisations

Le dépôt contient plusieurs graphiques permettant de visualiser :

- les diagnostics du modèle de régression ;
- les intervalles de prédiction SCP ;
- les intervalles de prédiction CQR ;
- la comparaison des deux méthodes ;
- les performances expérimentales.

---

## 💡 Compétences mises en œuvre

Ce projet m'a permis de développer des compétences en :

- Machine Learning
- Statistiques avancées
- Prédiction conforme
- Régression quantile
- Analyse de données sous R
- Validation de modèles
- Visualisation des résultats
- Rédaction scientifique

---

## 👨‍🎓 Contexte

Projet réalisé dans le cadre du **Master 1 Data Science** à l'Université d'Angers.
