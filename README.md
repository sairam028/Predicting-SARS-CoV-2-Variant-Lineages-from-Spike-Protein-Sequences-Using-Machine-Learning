# SARS-CoV-2 Lineage Classification

Machine learning pipeline for predicting SARS-CoV-2 lineages from spike protein sequences using k-mer frequency features.

## Project Overview

This project implements a complete ML pipeline for classifying viral lineages:

- **Data Processing**: Load and validate spike protein sequences from FASTA files
- **Quality Control**: Filter sequences by length, ambiguous residues, and duplicates
- **Feature Engineering**: Extract amino acid k-mer frequency vectors
- **Dimensionality Reduction**: Optional PCA for computational efficiency
- **Model Training**: Compare Logistic Regression, Random Forest, and XGBoost
- **Hyperparameter Tuning**: Automated optimization with RandomizedSearchCV
- **Comprehensive Evaluation**: Cross-validation, learning curves, error analysis

## Performance

- **Test Accuracy**: ~80% for 6-class classification
- **Lineages**: B.1.1.7, B.1.351, P.1, B.1.617.2, BA.1, BA.5
- **Best Model**: Logistic Regression (after tuning)

## Installation

```bash
# Clone or download this repository
cd Sarvs-Cov

# Install dependencies
pip install -r requirements.txt
```

## Usage

1. **Prepare your data**: Place spike protein sequences in `data/spike_sequences.fasta`
   - Format: `>sample_id|lineage=LINEAGE_NAME`
   
2. **Configure parameters** in the notebook:
   ```python
   K = 3                      # K-mer size
   MIN_KMER_PRESENCE = 0.01   # Feature filtering threshold
   N_PCA_COMPONENTS = 100     # PCA components (or None)
   ```

3. **Run the notebook**: Execute all cells sequentially

## File Structure

```
Sarvs-Cov/
├── SARS_CoV2_Lineage_Classification.ipynb  # Main notebook
├── data/
│   └── spike_sequences.fasta                # Input sequences
├── requirements.txt                         # Dependencies
└── README.md                                # This file
```

## Features Implemented

### ✅ Core Pipeline
- FASTA parsing with BioPython
- Quality control filters
- K-mer feature extraction
- Train/validation/test splits
- Model comparison

### ✅ Advanced Features (New!)
- **5-fold cross-validation** for robust evaluation
- **Hyperparameter tuning** with RandomizedSearchCV
- **Learning curves** to diagnose bias/variance
- **PCA visualization** with explained variance plots
- **Per-class metrics** visualization
- **Error analysis** with confusion pattern detection
- **K-mer importance** analysis for biological interpretation
- **Data validation** with error checking

## Model Details

### Logistic Regression
- Multinomial classification
- L2 regularization
- Hyperparameters: C, solver, max_iter

### Random Forest
- Ensemble of decision trees
- Hyperparameters: n_estimators, max_depth, min_samples_split

### XGBoost
- Gradient boosting classifier
- Hyperparameters: learning_rate, max_depth, n_estimators

## Results Interpretation

The notebook provides:
1. **Cross-validation scores**: Model stability across folds
2. **Confusion matrix**: Per-class error patterns
3. **Classification report**: Precision, recall, F1 per lineage
4. **Feature importance**: Most discriminative k-mers
5. **Learning curves**: Training efficiency
6. **Error analysis**: Common misclassification patterns

## Citation

If you use this code, please reference the accompanying project report.

## License

Educational project - free to use and modify.

## Contact

For questions or issues, please open an issue in the repository.
