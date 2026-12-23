# 📊 Analyse de la productivité des employés -- Power BI

Tableau de bord interactif Power BI pour suivre la productivité et l'engagement des employés et identifier les tendances clés.

> **Mini-projet n°7** — Bases de données avancées (LST IDDL – S6)
> Faculté des Sciences et Techniques d'Al-Hoceima, Université Abdelmalek Essaâdi
> Encadrant : Pr. M. Fariss

**Réalisé par :** Imane Ahachi et Aya Qataoui

---

## 🎯 Objectif

Créer un tableau de bord interactif permettant de :

- visualiser les heures travaillées par employé, par département et par mode de travail ;
- comparer la productivité entre les départements ;
- identifier les employés les plus performants et les axes d'amélioration ;
- analyser le lien entre performance, satisfaction et ancienneté.

## 📁 Contenu du dépôt

```
.
├── projetBD.pbix            # Rapport Power BI (2 pages)
├── Rapport_du_projet.pdf    # Compte rendu
├── dataset/
│   ├── Extended_Employee_Performance_and_Productivity_Data.csv
│   └── Lien du dataset.txt  # Lien vers la source Kaggle
├── docs/
│   └── screenshots/         # Captures d'écran des pages du rapport
├── README.md
└── .gitignore
```

## 🗂️ Données

- **Table principale :** `Employees` (une ligne par employé)
- **Source :** [Employee Performance and Productivity Data](https://www.kaggle.com/datasets/mexwell/employee-performance-and-productivity-data) (Kaggle)
- **Colonnes utilisées :** `Employee_ID`, `Department`, `Gender`, `Age`, `Job_Title`, `Years_At_Company`, `Performance_Score`, `Monthly_Salary`, `Work_Hours_Per_Week`, `Projects_Handled`, `Remote_Work_Frequency`, `Employee_Satisfaction_Score`
- **Mesures DAX :** `%_Faible` et `%_Performant` (répartition des employés par niveau de satisfaction)

## 🖼️ Aperçu

| Page 1 — Profil et performance | Page 2 — Productivité et engagement |
| :---: | :---: |
| ![Page 1](docs/screenshots/page1.png) | ![Page 2](docs/screenshots/page2.png) |

## 📖 Guide d'utilisation

### Ouvrir le rapport

1. Installer [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows, gratuit).
2. Cloner ou télécharger ce dépôt, puis ouvrir `projetBD.pbix`.

### Page 1 — Profil et performance des employés

| Visuel | Ce qu'il montre | Comment l'interpréter |
| --- | --- | --- |
| Cartes (KPI) | Nombre d'employés, heures moyennes par semaine, satisfaction moyenne, âge moyen, ancienneté moyenne, salaire mensuel moyen | Vue d'ensemble instantanée de la population étudiée |
| Total des heures travaillées par semaine | Volume d'heures et effectifs | Repère les groupes qui concentrent la charge de travail |
| Répartition des employés par département | Poids de chaque département | Contexte pour comparer les départements entre eux |
| Évolution de la performance moyenne selon l'ancienneté | Performance moyenne par année d'ancienneté | Montre si l'expérience améliore la performance |
| Répartition selon le niveau de satisfaction | Part d'employés à faible satisfaction / performants | Repère les risques de désengagement |
| Distribution des scores de performance par département | Nombre d'employés par score et par département | Compare la qualité de performance entre départements |

### Page 2 — Productivité et engagement

| Visuel | Ce qu'il montre | Comment l'interpréter |
| --- | --- | --- |
| Répartition selon les heures travaillées par semaine | Distribution des heures hebdomadaires | Détecte les surcharges ou sous-charges |
| Projets réalisés par département | Total de projets traités | Mesure la production de chaque département |
| Heures moyennes selon la fréquence de télétravail | Effet du mode de travail sur les heures | Compare présentiel, hybride et télétravail |
| Performance vs satisfaction par département | Deux indicateurs côte à côte | Un département performant mais peu satisfait est à surveiller |
| Les employés les plus performants | Tableau : projets, score de performance, ancienneté | Identifie les profils les plus efficaces |

### Filtres interactifs (segmentations)

- **Job title** (intitulé du poste) et **Gender** (genre) sur la page 2.
- Cliquer sur un élément d'un graphique filtre les autres visuels de la page ; recliquer dessus annule le filtre.
- Astuce : maintenir `Ctrl` pour sélectionner plusieurs valeurs.

### Prendre des mesures

- **Surcharge de travail :** si un département cumule beaucoup d'heures et une satisfaction basse, envisager une redistribution de la charge.
- **Talents :** utiliser le tableau des employés les plus performants pour la reconnaissance et l'évolution de carrière.
- **Télétravail :** comparer les heures et la performance selon la fréquence pour ajuster la politique de télétravail.

## ⚠️ Limites et pistes d'amélioration

- Le suivi des **délais respectés** et des **tâches en retard** n'est pas couvert dans la version actuelle (à ajouter si des données de dates d'échéance sont disponibles).
- Ajouter un **objectif cible** (ex. score de performance attendu) pour comparer le réel au benchmark.
- Ajouter une segmentation par **département** et par **période** sur toutes les pages.

## 🛠️ Outils

- Power BI Desktop (modélisation, DAX, visualisation)
- Git / GitHub (versionnement)

## 📄 Licence

Projet académique.
