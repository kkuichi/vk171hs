# Analýza dát o leteckých nehodách

Bakalárska práca — FEI  
Programovací jazyk: Python 3.12 | Metodika: CRISP-DM

---

## Popis projektu

Cieľom práce je analýza dát o leteckých nehodách s využitím metodiky CRISP-DM a programovacieho jazyka Python. Zdrojom dát je verejne dostupná databáza National Transportation Safety Board (NTSB), obsahujúca záznamy o leteckých incidentoch z celého sveta.

V rámci práce boli realizované fázy porozumenia dátam, ich čistenia a prípravy, modelovania a vyhodnotenia. Na klasifikáciu závažnosti nehôd bolo natrénovaných a porovnaných päť algoritmov strojového učenia. Výsledkom je funkcia `predict_incident()`, ktorá na základe vstupných parametrov predikuje pravdepodobnosť fatálneho výsledku nehody.

---

## Štruktúra repozitára

```
vk171hs/
├── zdrojové kódy BP.ipynb   # Jupyter notebook so všetkým kódom
├── AviationData.csv          # Dátová vzorka (zdroj: Kaggle / NTSB)
└── README.md
```

---

## Dáta

- **Zdroj:** [Kaggle — Aviation Accident NTSB](https://www.kaggle.com/datasets/yassereleraky/aviation-accident-ntsb?select=AviationData.csv)
- **Súbor:** `AviationData.csv`
- **Obsah:** Záznamy o leteckých nehodách z databázy NTSB (31 atribútov)

---

## Postup analýzy (CRISP-DM)

| Fáza | Popis |
|------|-------|
| 1. Porozumenie cieľa | Analýza príčin leteckých nehôd, definícia cieľa klasifikácie závažnosti. Zámerný výber úzkej sady atribútov (fáza letu, počasie, poškodenie, typ motora) s cieľom overiť, či obmedzené príznaky dokážu priniesť porovnateľné výsledky |
| 2. Porozumenie dátam | Prieskumná analýza (EDA), distribúcie, chýbajúce hodnoty |
| 3. Príprava dát | Čistenie, normalizácia kategórií, one-hot encoding |
| 4. Modelovanie | Trénovanie 5 klasifikačných modelov |
| 5. Vyhodnotenie | Porovnanie metrík, SHAP analýza, výber najlepšieho modelu |
| 6. Nasadenie | Predikčná funkcia `predict_incident()` overená na 3 scenároch: vysoké riziko, nízke riziko a hraničný prípad |

---

## Modely a výsledky

| Model | Accuracy | Recall (fatal) | F1 (fatal) | AUC-ROC |
|-------|----------|----------------|------------|---------|
| Logistic Regression | 0.862 | 0.76 | 0.69 | 0.89 |
| Decision Tree | 0.856 | 0.79 | 0.69 | 0.89 |
| Random Forest | 0.845 | 0.79 | 0.68 | 0.89 |
| XGBoost | 0.858 | 0.78 | 0.69 | 0.90 |
| **LightGBM** | 0.849 | **0.80** | 0.68 | **0.90** |

---

## Použité knižnice

```
pandas
numpy
matplotlib
scikit-learn
xgboost
lightgbm
shap
```

---

## Spustenie

1. Nainštalujte závislosti:
```bash
pip install pandas numpy matplotlib scikit-learn xgboost lightgbm shap
```

2. Otvorte notebook v JupyterLab alebo Jupyter Notebook:
```bash
jupyter notebook "zdrojové kódy BP.ipynb"
```

3. Spustite bunky postupne od začiatku.

> **Poznámka:** Súbor `AviationData.csv` musí byť umiestnený v rovnakom priečinku ako notebook.

---

## Predikčná funkcia

Notebook obsahuje funkciu `predict_incident()`, ktorá predikuje závažnosť leteckého incidentu na základe 6 vstupných parametrov:

```python
predict_incident(
    phase_of_flight='maneuvering',   # fáza letu
    weather='instrument',             # poveternostné podmienky
    aircraft_damage='destroyed',      # rozsah poškodenia
    engine_type='reciprocating',      # typ motora
    num_engines=1,                    # počet motorov
    schedule='non_scheduled'          # typ letu
)
```

Funkcia vracia predikciu všetkých 5 modelov, priemer pravdepodobností a SHAP vysvetlenie najvplyvnejších faktorov.
