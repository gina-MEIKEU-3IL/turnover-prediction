# 🔍 Prédiction du Turnover en Entreprise — Machine Learning & BI

> Projet personnel de Data Science — Pipeline complet de la collecte des données à la restitution dans Power BI

---

## 📌 Contexte et objectif

Le turnover (départ des employés) représente un coût majeur pour les entreprises. Ce projet vise à **prédire la probabilité de départ d'un employé** à partir de ses caractéristiques RH, afin d'aider les équipes RH à identifier les profils à risque et à agir en amont.

**Dataset :** IBM HR Analytics Employee Attrition — 1 470 employés, 35 variables  
**Source :** [Kaggle — IBM HR Analytics](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

---

## 🗂️ Structure du projet

```
turnover-prediction/
│
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Dataset IBM HR Analytics
│
├── turnover_analysis.ipynb                       # Notebook principal (pipeline complet)
├── results_for_powerbi.csv                       # Export des résultats pour Power BI
├── requirements.txt                              # Dépendances Python
└── README.md                                     # Documentation du projet
```

---

## 🔄 Pipeline du projet

```
Collecte  →  Nettoyage  →  Analyse exploratoire  →  Modélisation  →  Évaluation  →  Export Power BI
```

### 1. Collecte et chargement des données
- Chargement du dataset IBM HR Analytics (1 470 lignes × 35 colonnes)
- Vérification de la structure : types de données, valeurs manquantes, distribution de la cible

### 2. Nettoyage et préparation
- Suppression des colonnes sans variance (`EmployeeCount`, `Over18`, `StandardHours`)
- Encodage de la variable cible : `Attrition` → 1 (Parti) / 0 (Resté)
- Encodage des variables catégorielles avec `LabelEncoder`

### 3. Analyse exploratoire (EDA)
- Taux d'attrition global : **~16 %**
- Analyse par département, ancienneté et satisfaction au travail
- Calcul des corrélations avec la variable cible

### 4. Modélisation — Random Forest
- Séparation train/test (80 % / 20 %) avec stratification
- Entraînement d'un **Random Forest Classifier** avec gestion du déséquilibre des classes
- Hyperparamètres : 200 arbres, profondeur max 10, `class_weight='balanced'`

### 5. Évaluation des performances

| Métrique | Score |
|----------|-------|
| Accuracy | ~87 % |
| ROC-AUC  | ~0.82 |

- Matrice de confusion
- Rapport de classification (précision, rappel, F1-score)
- Importance des variables

### 6. Export pour Power BI
- Génération du fichier `results_for_powerbi.csv` avec la probabilité de départ de chaque employé
- Dashboard Power BI : KPI par segment, visualisations par département et par profil

---

## 📊 Principaux résultats

Les variables les plus prédictives du départ sont :

| Variable | Impact |
|----------|--------|
| OverTime (heures supplémentaires) | ↑ Fort |
| MonthlyIncome (salaire mensuel) | ↓ Élevé = moins de départs |
| YearsAtCompany (ancienneté) | ↓ Faible ancienneté = plus de départs |
| JobSatisfaction (satisfaction) | ↓ Faible satisfaction = plus de départs |
| Age | ↓ Jeunes employés = plus de départs |

---

## 🛠️ Stack technique

| Outil | Usage |
|-------|-------|
| Python 3.10 | Langage principal |
| Pandas | Collecte, nettoyage et manipulation des données |
| Scikit-learn | Modélisation (Random Forest) et évaluation |
| Matplotlib / Seaborn | Visualisation des données (EDA) |
| Power BI | Dashboard de restitution des résultats |
| Git / GitHub | Versioning et partage du projet |

---

## ⚙️ Installation et exécution

```bash
# Cloner le repository
git clone https://github.com/gina-MEIKEU-3IL/turnover-prediction.git
cd turnover-prediction

# Installer les dépendances
pip install -r requirements.txt

# Lancer le notebook
jupyter notebook turnover_analysis.ipynb
```

Télécharger le dataset sur Kaggle et le placer dans le dossier `data/` :  
👉 https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

---

## 📁 Fichiers générés après exécution

- `results_for_powerbi.csv` — dataset enrichi avec les probabilités de départ
- `eda_attrition.png` — graphiques d'analyse exploratoire
- `confusion_matrix.png` — matrice de confusion du modèle
- `feature_importance.png` — importance des variables

---

## 👩‍💻 Auteure

**Gina Beguele TSAGA MEIKEU**  
Étudiante ingénieure — spécialisation Data, BI & IA  
3IL Ingénieurs, Limoges  
📧 meikeuginabeguele@gmail.com  
🔗 github.com/gina-MEIKEU-3IL
