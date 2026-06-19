# Aortic Surgery Machine Learning Repository

## Repository Structure
- `notebooks/`: Jupyter Notebooks containing the execution code.
- `results/tables/`: Generated CSV tables (descriptive stats, metrics, etc.).
- `results/figures/`: Generated JPG charts (ROC curves, confusion matrices, SHAP, etc.).
- `models/`: Trained machine learning models (`.joblib`), feature names, and encoders.

## Setup
```bash
pip install -r requirements.txt
```
## Model License and Usage Restrictions

While the source code in this repository is licensed under the MIT License, the trained machine learning models, associated weights, and label encoders located in the `/models` directory are strictly licensed under a Custom Academic Non-Commercial License. 

You may use the trained models strictly for non-commercial academic research and replication of the findings in the associated paper. You may NOT use the models for commercial purposes, clinical deployment, or redistribution without explicit written permission from the authors.
