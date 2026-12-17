# Diabetes Classification Using Random Forest and XGBoost

## Project Overview
This coursework compares two independent machine learning
implementations generated using ChatGPT and Claude for
binary diabetes classification.

## Repository Structure
- Excel Data: Original coursework dataset
- chatgpt: ChatGPT implementation
- claude: Claude implementation
- requirements.txt: Required Python libraries

## Methodology
- Data cleaning and missing-value treatment
- Exploratory data analysis
- Random Forest and XGBoost classification
- Hyperparameter optimisation
- Model evaluation and comparative analysis

## Experimental Configuration
- Original observations: 776
- Cleaned observations: 768
- Train-test splits: 80:20 and 70:30
- Random seed: 42
- Five-fold stratified cross-validation
- Primary optimisation metric: ROC-AUC

## Execution Instructions
1. Download either implementation notebook.
2. Open the notebook in Google Colab.
3. Upload the original Excel dataset.
4. Install any missing required libraries.
5. Select Runtime > Run all.
6. Review the generated metrics and figures.

## Conclusion
Claude achieved higher observed tuned recall and F1-scores,
while ChatGPT provided a simpler implementation and
competitive ROC-AUC performance. Neither tool established
definitive statistical superiority.
