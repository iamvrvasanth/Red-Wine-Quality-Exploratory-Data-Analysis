# 🍷 Red Wine Quality — Exploratory Data Analysis

## Overview
This notebook performs a full EDA on the **UCI Red Wine Quality dataset**, which contains physicochemical measurements of Portuguese "Vinho Verde" red wines, each scored for quality (0–10) by wine experts.

The goal is to understand which chemical properties most strongly influence wine quality — and to surface data characteristics that would affect any downstream ML model.

## Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 1,599 (after removing duplicates)
- **Features:** 11 physicochemical inputs + 1 quality score output
- **Target:** `quality` (integer, 3–8 in this dataset)

## Key Steps
| Step | Action |
|------|--------|
| Data Inspection | `.info()`, `.describe()`, `.shape()` |
| Null Check | Zero null values confirmed |
| Duplicate Removal | `drop_duplicates()` |
| Correlation Analysis | `df.corr()` + Seaborn heatmap |
| Distribution Analysis | KDE plots for all 12 features |
| Multivariate Analysis | Pairplot, boxplots, scatterplots with `hue=quality` |

## Key Findings
- **Alcohol** has the strongest positive correlation with quality
- **Volatile acidity** has the strongest negative correlation with quality
- **Sulphates** show moderate positive correlation with quality
- **Quality distribution is severely imbalanced** — most wines score 5 or 6
- High alcohol + low volatile acidity = consistently higher quality wines

## Visualizations
- Correlation heatmap (all 12 features)
- KDE distribution plots for each feature
- Quality count bar chart
- Pairplot (all feature relationships at once)
- Boxplot: Alcohol vs Quality
- Scatterplot: Alcohol vs pH colored by Quality

## Libraries
`pandas` · `matplotlib` · `seaborn`

## Files
| File | Description |
|------|-------------|
| `redwine.ipynb` | Full EDA notebook |
| `red.csv` | Dataset |

---
