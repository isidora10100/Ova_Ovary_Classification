# OVA_Ovary Dataset - Istraživanje podataka

Projekat iz predmeta Istraživanje podataka - klasifikacija OVA_Ovary dataseta korišćenjem algoritama mašinskog učenja.

## 📋 Opis projekta

Ovaj projekat predstavlja kompletnu analizu OVA_Ovary dataseta (OpenML ID: 1166) sa primenom različitih algoritama mašinskog učenja za klasifikaciju. Projekat uključuje:

- ✅ Preprocesiranje podataka
- ✅ 2D i 3D vizualizaciju
- ✅ Implementaciju 7 algoritama za klasifikaciju
- ✅ Redukciju atributa (PCA, SelectKBest)
- ✅ Poređenje performansi različitih modela
- ✅ Detaljnu analizu i interpretaciju rezultata


## 📁 Struktura projekta

```
OVA_Ovary_Project/
├── data/                          # Podaci
│   ├── OVA_Ovary_original.csv    # Originalni dataset
│   └── OVA_Ovary_preprocessed.csv # Preprocesirani dataset
├── models/                        # Obučeni modeli
│   ├── scaler.pkl                # StandardScaler
│   ├── pca_reducer.pkl           # PCA transformer
│   ├── selector_*.pkl            # Feature selectors
│   └── *.pkl                     # ML modeli
├── notebooks/                     # Jupyter notebooks
│   └── OVA_Ovary_Analiza.ipynb   # Glavna analiza
├── results/                       # Rezultati i vizualizacije
│   ├── *.png                     # Grafikoni
│   ├── *.csv                     # Tabelarni rezultati
│   └── summary_report.txt        # Izvršni izveštaj
├── report/                        # Seminarski rad
│   └── seminarski_rad.tex        # LaTeX izvorni fajl
└── README.md                      # Ova datoteka
```

## 🚀 Kako pokrenuti projekat

### Korak 1: Instalacija potrebnih biblioteka

```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy joblib
pip install openml 
pip install jupyter notebook  
```

### Korak 2: Preuzimanje podataka

Postoje dva načina da preuzmete OVA_Ovary dataset:

#### Opcija A: Automatsko preuzimanje (preporučeno)

Pokrenite sledeći Python kod:

```python
import openml
import pandas as pd

# Preuzimanje dataseta sa OpenML
dataset = openml.datasets.get_dataset(1166)
X, y, categorical_indicator, attribute_names = dataset.get_data(
    dataset_format="dataframe", 
    target=dataset.default_target_attribute
)

# Kombinovanje feature-a i ciljne promenljive
df = pd.concat([X, y], axis=1)

# Čuvanje
df.to_csv('data/OVA_Ovary_original.csv', index=False)
print("Dataset uspešno preuzet i sačuvan!")
```

#### Opcija B: Manuelno preuzimanje

1. Posetite: https://www.openml.org/d/1166
2. Preuzmite dataset u CSV formatu
3. Sačuvajte ga kao `data/OVA_Ovary_original.csv`

### Korak 3: Pokretanje analize

```bash
# Pokrenite Jupyter Notebook
cd OVA_Ovary_Project/notebooks
jupyter notebook OVA_Ovary_Analiza.ipynb

# Pokrenite sve ćelije u notebook-u (Cell -> Run All)
```

## 🔬 Implementirani algoritmi

1. **Decision Tree** - Stabla odlučivanja
2. **Random Forest** - Slučajne šume
3. **Support Vector Machine (SVM)** - Mašine potpornih vektora
4. **Naive Bayes** - Naivni Bajesov klasifikator
5. **K-Nearest Neighbors (KNN)** - K najbližih suseda
6. **Logistic Regression** - Logistička regresija
7. **Gradient Boosting** - Gradijentno pojačavanje

## 📊 Metode redukcije atributa

- **PCA (Principal Component Analysis)** - 95% varijanse
- **SelectKBest (ANOVA F-test)** - Top 50 atributa
- **SelectKBest (Mutual Information)** - Top 50 atributa

## 📈 Rezultati

Svi rezultati se automatski generišu i čuvaju u `results/` folderu:

### Grafikoni
- `01_distribucija_klasa.png` - Distribucija klasa
- `02_boxplots.png` - Boxplot dijagrami
- `03_correlation_matrix.png` - Korelaciona matrica
- `04_pca_2d.png` - 2D PCA vizualizacija
- `05_pca_3d.png` - 3D PCA vizualizacija
- `06_scree_plot.png` - Scree plot
- `07_model_comparison_all_features.png` - Poređenje modela
- `08_confusion_matrix_best_model.png` - Confusion matrix
- `09_feature_importance.png` - Važnost atributa
- `10_feature_reduction_comparison.png` - Poređenje sa redukcijom
- `12_learning_curve.png` - Learning curve

### Tabelarni rezultati
- `comparison_all_features.csv` - Poređenje svih modela
- `comparison_feature_reduction.csv` - Poređenje sa redukcijom
- `summary_report.txt` - Izvršni izveštaj

## 🎯 Metrike evaluacije

Za svaki model računaju se sledeće metrike:

- **Accuracy** - Ukupna tačnost
- **Precision** - Preciznost
- **Recall** - Odziv/Senzitivnost
- **F1-Score** - Harmonijska sredina preciznosti i odziva
- **Cross-Validation Score** - 5-fold unakrsna validacija

## 📝 Napomene

### Preprocesiranje podataka

1. **Nedostajuće vrednosti:**
   - Numeričke kolone: popunjavanje medijanom
   - Kategoričke kolone: popunjavanje modusom

2. **Standardizacija:**
   - Z-score normalizacija (mean=0, std=1)

3. **Podela podataka:**
   - 80% trening skup
   - 20% test skup
   - Stratifikovana podela


## 🐛 Troubleshooting

### Problem: OpenML ne može da preuzme dataset

**Rešenje:** Manuelno preuzmite dataset sa OpenML sajta i sačuvajte ga u `data/` folder.

### Problem: Nedostaju biblioteke

**Rešenje:**
```bash
pip install -r requirements.txt  # Ako postoji requirements.txt
# Ili pojedinačno:
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Problem: Jupyter notebook se ne pokreće

**Rešenje:**
```bash
pip install --upgrade jupyter notebook
jupyter notebook --version
```


## 📚 Reference

- **OpenML:** https://www.openml.org/d/1166
- **Scikit-learn dokumentacija:** https://scikit-learn.org/
- **Pandas dokumentacija:** https://pandas.pydata.org/
- **Matplotlib dokumentacija:** https://matplotlib.org/


