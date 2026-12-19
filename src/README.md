# Reproduction of Koklu et al. (2021): Pumpkin Seeds Classification

Reproduction of *"The use of machine learning methods in classification of pumpkin seeds (Cucurbita pepo L.)"* (*Genetic Resources and Crop Evolution*, DOI: `10.1007/s10722-021-01226-0`).

## Dataset
- **Source:** [Murat Koklu Datasets](https://www.muratkoklu.com/datasets/)
- **Size:** 2,500 samples, 12 morphological features, 2 classes (`Çerçevelik`: 1,300; `Ürgüp Sivrisi`: 1,200)

## Method
- 10-fold stratified cross-validation (`StratifiedKFold(n_splits=10, shuffle=True, random_state=42)`)
- Scaling (`StandardScaler`) inside scikit-learn `Pipeline` (no data leakage)
- Models: LR, MLP, SVM (sigmoid), RF, k-NN

## Results Summary
| Model | Paper Acc. (%) | Reproduced Acc. (%) | Diff (pts) |
| :--- | :---: | :---: | :---: |
| LR | 87.92 | 88.04 | +0.12 |
| MLP | 88.52 | 88.16 | -0.36 |
| SVM (sigmoid) | 88.64 | 78.36 | -10.28 |
| RF | 87.56 | 88.92 | +1.36 |
| k-NN | 87.64 | 87.16 | -0.48 |

*Post-reproduction ablation:* SVM with `gamma=1/12` (sigmoid) remained 78.36%, while `SVC(kernel="rbf")` reached 88.52%, indicating strong kernel/hyperparameter sensitivity.

## How to Run
```bash
pip install -r requirements.txt
# Run notebooks/pumpkin_seed_reproduction.ipynb in Google Colab or Jupyter