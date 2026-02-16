# GA-Optimized Hyperparameter Tuning for Heart Attack Prediction

## Overview
A custom **Genetic Algorithm (GA)** implementation to optimize hyperparameters of Random Forest and Multi-Layer Perceptron classifiers for heart attack prediction. Compares GA-tuned models against baseline configurations to demonstrate the effectiveness of evolutionary optimization for ML hyperparameter search.

## Business Problem
Heart attack prediction from clinical biomarkers is critical for early intervention. This project goes beyond standard GridSearchCV by implementing a GA-based search that can explore larger hyperparameter spaces more efficiently.

## Dataset
- **Source**: Heart Attack Dataset (Kaggle)
- **File**: `HeartAttack_dataset.csv` (52KB, 1,319 records)
- **Features**: Age, Gender, Heart rate, Blood pressure (systolic/diastolic), Blood sugar, CK-MB, Troponin
- **Target**: Result (positive/negative for heart attack)

## Methodology
1. **Preprocessing**: Log10 scaling, IQR outlier removal, StandardScaler, stratified split
2. **Baseline Models**:
   - Random Forest: 97.6% test accuracy
   - KNN: 86.4%
   - MLP [5,5]: 94.8%
3. **Genetic Algorithm**:
   - Custom chromosome encoding for RF (n_estimators, max_depth, min_samples) and MLP (hidden_layer architecture, learning rate)
   - Tournament/elitist selection, crossover, mutation
   - Fitness = cross-validated accuracy
4. **Evaluation**: Accuracy, precision, recall, F1, confusion matrix

## Key Results
| Model                    | Test Accuracy |
| ------------------------ | ------------- |
| Random Forest (baseline) | 97.6%         |
| KNN (baseline)           | 86.4%         |
| MLP (baseline)           | 94.8%         |
| RF (GA-optimized)        | See notebook  |
| MLP (GA-optimized)       | See notebook  |

## Project Structure
```
ga-hyperparameter-tuning/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── Final_Proj.ipynb     # Clean baseline + evaluation
│   └── project.ipynb        # Full GA implementation
├── data/
│   └── HeartAttack_dataset.csv
└── Comments.md              # Improvement notes
```

## Technologies
- Python 3.12
- scikit-learn (RF, KNN, MLP, cross-validation, metrics)
- pandas, numpy, matplotlib, seaborn

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/project.ipynb
```

## Future Improvements
- Percentage-based elitism instead of fixed top-N
- Flexible MLP architecture encoding (variable depth/width)
- Learning rate tuning for MLP
- Generational accuracy convergence plots
