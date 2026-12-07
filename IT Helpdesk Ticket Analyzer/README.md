
# IT Helpdesk Ticket Analyzer Prototype

## Overview

This project is a Python-based artificial intelligence and machine learning system designed to analyze IT helpdesk tickets and automatically suggest issue categories based on written descriptions.

The system uses Natural Language Processing (NLP) and supervised machine learning to classify incoming support requests into four categories:

- Account Access
- Hardware
- Network
- Software

The project demonstrates how text classification can support IT helpdesk operations by reducing repetitive manual categorization and providing technicians with an initial assessment of incoming requests.

The system uses:

- TF-IDF text vectorization
- Logistic Regression
- Scikit-learn machine learning pipelines
- Supervised text classification

The current implementation focuses on ticket classification and evaluation. Additional capabilities such as automated routing, priority recommendations, anomaly detection, and production integrations are proposed for future development.

---

## Features

- Python-based IT ticket classification
- Synthetic helpdesk ticket dataset
- Four-category issue classification
- Text feature extraction using TF-IDF
- Word unigram and bigram analysis
- Logistic Regression classifier
- Scikit-learn classification pipeline
- Stratified training and testing split
- Automated ticket category predictions
- Held-out model evaluation
- Accuracy calculation
- Precision, recall, and F1-score evaluation
- Category-level performance analysis
- Confusion matrix visualization
- New ticket prediction testing
- Model score reporting
- Experimental human-review threshold
- Reproducible random seed
- Proposed AI-assisted helpdesk architecture

---

## Problem Representation

The system analyzes incoming helpdesk tickets using their written descriptions.

Each ticket contains:

- `ticket_text` – description of the IT issue
- `category` – labeled issue category used for model training

The fictional dataset contains 96 support tickets divided evenly across four categories.

| Category | Number of Tickets |
|---|---:|
| Account Access | 24 |
| Hardware | 24 |
| Network | 24 |
| Software | 24 |
| **Total** | **96** |

Example input:

`I forgot my password and cannot sign in`

Expected category:

`Account Access`

The system converts ticket descriptions into numerical features and uses a trained classifier to predict the most relevant category.

The objective is to provide IT support staff with a suggested classification that can assist with ticket triage.

---

## Machine Learning Model

### TF-IDF Vectorization

The system uses Term Frequency-Inverse Document Frequency (TF-IDF) to convert written ticket descriptions into numerical feature representations.

The vectorizer analyzes:

- Individual words (unigrams)
- Two-word combinations (bigrams)
- Relative importance of terms across the dataset

English stop words are removed to reduce the influence of common words.

### Logistic Regression

Logistic Regression is used as the supervised machine learning classifier.

The model learns relationships between ticket descriptions and their assigned support categories.

After training, the classifier predicts which category best matches a new ticket description.

### Scikit-learn Pipeline

The implementation combines TF-IDF vectorization and Logistic Regression into a single Scikit-learn pipeline.

The pipeline handles:

1. Text vectorization
2. Feature transformation
3. Model training
4. Category prediction

The TF-IDF vocabulary is learned from the training data only, preventing test-set information from leaking into model training.

---

## Training and Testing

The dataset is divided into training and testing groups using a stratified 75/25 split.

| Dataset | Number of Tickets |
|---|---:|
| Training Set | 72 |
| Test Set | 24 |
| Total | 96 |

Stratification preserves the representation of all four categories in both groups.

The system uses a fixed random seed of `42` to make the split reproducible.

The held-out test set is used to evaluate how accurately the trained model classifies tickets that were not included in model fitting.

---

## Classification Results

The trained model achieved an overall accuracy of 87.5% on the held-out test set.

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 87.5% |
| Correct Predictions | 21/24 |
| Incorrect Predictions | 3/24 |

### Category Recall

| Category | Recall | Correct Predictions |
|---|---:|---:|
| Account Access | 100% | 6/6 |
| Hardware | 66.7% | 4/6 |
| Network | 83.3% | 5/6 |
| Software | 100% | 6/6 |

The model correctly identified every Account Access and Software ticket in the test set.

Hardware tickets were more difficult to classify, with some predictions assigned to other categories.

These results demonstrate the model's performance on a small synthetic dataset rather than its expected accuracy in a production helpdesk environment.

---

## Confusion Matrix

The implementation generates a confusion matrix to visualize classification performance across the four ticket categories.

The confusion matrix identifies:

- Correctly classified tickets
- Misclassified tickets
- Category-level prediction errors
- Potential confusion between support categories

The visualization helps identify where the model performs well and where additional training data or improvements may be necessary.

---

## New Ticket Testing

The trained model is tested using five additional ticket descriptions that are separate from the original dataset.

Example questions include:

- Account lockout after a password change
- Laptop fan and monitor issues
- VPN connection failures
- Spreadsheet application crashes
- Shared drive access problems after an update

For each ticket, the system produces:

- Original ticket description
- Predicted issue category
- Model score
- Human-review recommendation

The model successfully generated a category prediction for all five example tickets.

However, the model scores ranged from approximately 0.328 to 0.493, indicating uncertainty in these predictions.

---

## Human Review Threshold

The prototype includes an experimental threshold to flag predictions that may require additional review.

The threshold is set to:

`0.55`

If the highest model score is below the threshold, the system displays:

`YES — review suggested`

All five additional example tickets were flagged for human review.

This demonstrates how a classification system could identify uncertain predictions before they are used for ticket-routing decisions.

The threshold is illustrative and has not been validated for production use. Model scores are not calibrated probabilities of correctness.

---

## Proposed AI Helpdesk Architecture

The complete AI-powered IT support platform is designed to assist helpdesk employees with ticket triage and recommendations.

The proposed workflow includes:

1. Employee submits a support ticket.
2. Ticket information is checked and sanitized.
3. The text classification model predicts an issue category.
4. A recommendation component suggests the appropriate support queue.
5. Priority rules identify potentially urgent requests.
6. Monitoring identifies unusual incident patterns.
7. Human reviewers verify ambiguous or high-risk tickets.
8. Final decisions and corrections are recorded for evaluation.

The proposed system could eventually support:

- Automated ticket intake
- Support queue recommendations
- Priority suggestions
- Troubleshooting recommendations
- Incident pattern monitoring
- Security-related ticket escalation
- Human approval and override controls
- Feedback-based model improvement

Only the text classification component and an experimental review flag are implemented in the current prototype.

---

## Testing

The implementation includes testing and evaluation for:

- Synthetic dataset creation
- Ticket category distribution
- Stratified training and testing
- TF-IDF feature extraction
- Logistic Regression model training
- Held-out ticket predictions
- Overall classification accuracy
- Precision, recall, and F1-score reporting
- Category-level recall
- Confusion matrix generation
- New ticket descriptions
- Model score analysis
- Experimental human-review thresholds

---

## Tech Stack

- Language: Python 3
- Environment: Google Colab / Jupyter Notebook
- Libraries:
  - `pandas`
  - `matplotlib`
  - `scikit-learn`
- Machine Learning:
  - TF-IDF Vectorization
  - Logistic Regression
  - Supervised Classification
  - Scikit-learn Pipelines
- Evaluation:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix
- Version Control: GitHub

---

## Project Files

The main implementation is located in:

`IT Helpdesk Ticket Analyzer(2).ipynb`

The project report is located in:

`IT Helpdesk Ticket Analyzer Report(2).pdf`

The notebook contains:

- Synthetic IT helpdesk ticket dataset
- Four support categories
- Training and testing split
- TF-IDF vectorization
- Logistic Regression classifier
- Machine learning pipeline
- Model training
- Accuracy evaluation
- Classification report
- Confusion matrix visualization
- New ticket predictions
- Human-review threshold testing
- Interpretation and future development recommendations

The PDF report documents the proposed AI platform, system architecture, machine learning methods, evaluation results, responsible AI considerations, limitations, and recommendations for future development.

---

## How to Run

1. Download or clone the repository.

2. Open:

   `IT Helpdesk Ticket Analyzer(2).ipynb`

   in Google Colab or Jupyter Notebook.

3. Run all notebook cells.

4. Review the output for:

   - Dataset size and category distribution
   - Training and testing ticket counts
   - Held-out test accuracy
   - Precision, recall, and F1-scores
   - Confusion matrix visualization
   - Predicted categories for new tickets
   - Model scores
   - Human-review recommendations

The synthetic dataset is included directly in the notebook.

No external dataset download or API key is required.

Required Python libraries are Pandas, Matplotlib, and Scikit-learn.

---

## Limitations

This project is an educational machine learning prototype designed to demonstrate IT helpdesk ticket classification.

- The dataset contains only 96 fictional tickets.
- Each ticket belongs to one of four predefined categories.
- The dataset is balanced and does not represent real ticket distributions.
- Real support requests may contain multiple issues, abbreviations, or unfamiliar terminology.
- The classifier has not been evaluated on actual enterprise helpdesk data.
- Model scores have not been calibrated.
- The human-review threshold is experimental.
- Automated ticket routing and priority scoring are not implemented.
- Anomaly detection and production helpdesk integrations are not implemented.

Future development could incorporate larger datasets, improved text classification models, priority recommendations, automated ticket routing with human approval, and monitoring for unusual support patterns.
