# Premier League Match Outcome Predictor

## Project Overview
A machine learning system that predicts Premier League match outcomes (Home Win, Draw, Away Win) using match data from the **2019-2020 to 2024-2025 seasons**. The project implements a Random Forest classifier to handle the three-class prediction problem.

## Key Results
- **Achieved 60% prediction accuracy** on test data
- Outperforms bookmaker baseline targets (~55% accuracy)
- Competes with published academic models (typically 50-60% accuracy range)
- **Models compared**: Simple feature set vs. enhanced with 10-game rolling averages

## Model Performance Comparison

### Model 1: Simple Feature Set
- **Accuracy**: 60%
- **Best at**: Draw predictions (F1-score: 0.30)
- **Advantage**: Simpler, more maintainable, better balanced performance

### Model 2: With Rolling Averages (10-game)
- **Accuracy**: 60%
- **Best at**: Home win precision (71% precision)
- **Trade-off**: Improved home win prediction but reduced draw accuracy

**Selection**: The simpler model was chosen for production due to its better balance and maintainability.

## Technical Implementation
- **Algorithm**: Random Forest Classifier (multi-class classification)
- **Data Source**: Premier League match data (6 seasons)
- **Features**: Team identifiers, historical performance metrics
- **Evaluation**: Multi-class metrics including precision, recall, F1-score, and confusion matrices

## Business Impact
- **60% accuracy** exceeds the 55% threshold required for profitable sports betting operations
- Demonstrates viability of ML approaches in sports outcome prediction
- Provides insights into which match outcomes are most predictable (away wins) vs. least (draws)

## Key Insights
1. **Draws are the most challenging** to predict (consistent with industry knowledge)
2. **Away wins** show the highest recall (79% in best model)
3. **Feature engineering** (rolling averages) improves specific prediction types but complicates the model
4. **Model simplicity** vs. **predictive power** trade-off analyzed and documented

## Future Improvements
- Incorporate real-time team news and player availability
- Implement ensemble methods combining multiple algorithms
- Expand to include goal difference and over/under predictions

---

## Technical Details

### Model Performance Metrics

**Model 1 Results:**
```
              precision    recall  f1-score   support

           0       0.66      0.64      0.65       132
           1       0.37      0.26      0.30        93
           2       0.64      0.78      0.71       155

    accuracy                           0.60       380
   macro avg       0.56      0.56      0.55       380
weighted avg       0.58      0.60      0.59       380
```

**Model 2 Results:**
```
              precision    recall  f1-score   support

           0       0.71      0.64      0.67       127
           1       0.31      0.22      0.26        89
           2       0.63      0.79      0.70       154

    accuracy                           0.60       370
   macro avg       0.55      0.55      0.54       370
weighted avg       0.58      0.60      0.58       370
```

### Interpretation
- **Class 2**: Home Win
- **Class 1**: Draw (most challenging to predict)
- **Class 0**: Away Win (best predicted with 78-79% recall)

The project demonstrates that while feature engineering (rolling averages) can improve specific predictions, a simpler model often provides better overall balance and maintainability in production environments.

