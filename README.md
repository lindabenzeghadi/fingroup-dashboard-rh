# 📊 FinGroup Lyon — Dashboard RH & Analyse Masse Salariale 2024

> **Projet Business Analyst · Portfolio Linda Benzeghadi**  
> Projet fictif illustrant une mission d'analyse RH et financière orientée décision.

---

## 🎯 Contexte & Problématique

**FinGroup Lyon** est une PME fictive de 53 employés répartis sur 7 départements. Le DAF constate un manque de visibilité sur les coûts RH par département et l'évolution de la masse salariale. Sa question : *"Où en sommes-nous par rapport à notre budget RH, et quels départements sont hors contrôle ?"*

**Ma mission en tant que BA :** analyser la masse salariale, identifier les écarts budgétaires et produire un dashboard décisionnel pour aider la direction à piloter les coûts RH.

---

## 📐 Structure des données

```
FinGroup_MasseSalariale_2024.xlsx
│
├── Employés              → 53 employés · 7 départements · 12 colonnes
├── Masse Salariale Mens. → 84 lignes · évolution mensuelle par département
└── KPI Annuels           → synthèse annuelle par département
```

---

## 📊 Dashboard Power BI

![Dashboard FinGroup](capturegithubDASHBOARD_P3.png)

### Visuels créés

| Visuel | Données | Insight |
|--------|---------|---------|
| Carte KPI | Masse salariale totale | **5M€** de masse salariale annuelle |
| Histogramme | Coût RH par département | IT = département le plus coûteux |
| Courbe | Évolution mensuelle | Tendance à la baisse en fin d'année |
| Camembert | Répartition effectifs | Commercial = 22% des effectifs |

---

## 💡 Insights clés

- Le département **IT** concentre le coût RH le plus élevé avec un ratio coût/effectif supérieur aux autres
- La **masse salariale mensuelle** montre une tendance décroissante sur le S2 2024 — à investiguer
- Le département **Commercial** représente 22% des effectifs mais génère proportionnellement moins de coût RH que l'IT
- Plusieurs départements présentent des **écarts budgétaires positifs** (dépassement) nécessitant une action corrective

---

## 📋 Recommandations BA

1. **Audit IT** — investiguer pourquoi le coût RH IT est disproportionné vs les autres départements
2. **Plan d'action S2** — comprendre la baisse de masse salariale (départs, congés ?) et anticiper les recrutements
3. **Révision budgétaire** — revoir les budgets des départements en dépassement pour 2025
4. **Tableau de suivi mensuel** — mettre en place un reporting automatique pour le DAF

---

## 🛠️ Outils utilisés

| Outil | Usage |
|-------|-------|
| **Power BI Desktop** | Dashboard interactif · 4 visuels · KPIs |
| **Excel** | Modélisation des données · 3 tables · 53 employés · 84 lignes |
| **Analyse fonctionnelle** | Identification des KPIs · Recommandations orientées décision |

---

## ⚠️ Note sur les données

Ce projet utilise des données **entièrement simulées**. FinGroup Lyon est une entreprise fictive. La démarche analytique et les KPIs reflètent une mission réelle de Business Analyst.

---

## 👩‍💼 Auteure

**Linda Benzeghadi** — Business Analyst  
Master 2 MS2I · IAE Lyon School of Management  
[LinkedIn](https://www.linkedin.com/in/linda-benzeghadi) · blinda1707@gmail.com
