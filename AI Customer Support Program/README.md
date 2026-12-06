
# AI Customer Support Program

## Overview

This project is a Python-based artificial intelligence information retrieval system designed to help customer service representatives locate relevant company policies and respond to customer questions more accurately.

The project uses a fictional electronics retailer, Northstar Electronics, to demonstrate how AI-related text analysis techniques can identify relevant information from company policy documents.

The system compares different document retrieval methods to evaluate how effectively they match customer questions with the correct policies.

The system uses:

- Python
- Scikit-learn
- TF-IDF text analysis
- Cosine similarity
- Word-based document retrieval
- Character-based document retrieval

The current implementation focuses on the backend information retrieval component. A complete AI customer support application with automated response generation and a user interface is proposed for future development.

---

## Features

- Python-based information retrieval
- Company policy document indexing
- Customer question processing
- Text feature extraction
- Word-based TF-IDF retrieval
- Character-based TF-IDF retrieval
- Cosine similarity calculations
- Document relevance scoring
- Policy ranking
- Top-result retrieval
- Top-three document retrieval
- Retrieval accuracy evaluation
- Recall@1 calculation
- Recall@3 calculation
- Baseline and improved method comparison
- Unsupported-question testing
- Experimental relevance thresholds
- Performance visualization
- AI system architecture design
- Human oversight and responsible AI planning

---

## Problem Representation

The system uses a fictional knowledge base containing 10 company policy documents.

The policies cover topics including:

- Returns
- Refund processing
- Standard shipping
- Express shipping
- Warranties
- Order cancellations
- Payment methods
- Technical support
- Damaged deliveries
- Package tracking

The input is a customer support question.

For example:

`How long does a refund take?`

The system compares the question with the available policy documents and ranks them according to relevance.

The output includes:

- Ranked policy documents
- Similarity scores
- Most relevant policy
- Top three matching policies

The objective is to identify the policy that best addresses the customer's question.

---

## Document Retrieval Methods

### Word-Based TF-IDF

The baseline system uses word-based TF-IDF to convert customer questions and company policies into numerical representations.

It examines individual words and combinations of words to identify similarities between the question and the documents.

Cosine similarity is then used to rank policies according to relevance.

### Character-Based TF-IDF

The improved system uses character-based TF-IDF to analyze smaller sequences of characters within words.

This approach helps account for differences in wording, such as variations between a customer's question and the terminology used in a company policy.

The system then uses cosine similarity to identify and rank the most relevant documents.

### Cosine Similarity

Cosine similarity measures how closely the numerical representation of a customer question matches each policy document.

The system calculates a similarity score for every policy and ranks the results from most relevant to least relevant.

---

## Retrieval Results

The prototype was evaluated using 10 labeled customer support questions.

| Retrieval Method | Recall@1 | Recall@3 | Correct Top Result |
|---|---:|---:|---:|
| Word-Based TF-IDF | 70% | 70% | 7/10 |
| Character-Based TF-IDF | 90% | 100% | 9/10 |

Recall@1 measures how often the correct policy appears as the first result.

Recall@3 measures how often the correct policy appears within the first three results.

The character-based approach improved:

- Recall@1 from 70% to 90%
- Recall@3 from 70% to 100%
- Correct first-result matches from 7 to 9 out of 10 questions

The revised method was evaluated on the same small question set used to guide its development. These results demonstrate prototype performance rather than accuracy on unseen customer questions.

---

## Unsupported Question Testing

The project also evaluates how the retrieval system responds when a customer asks about information that is not included in the available policies.

The unsupported test questions cover:

- Student discounts
- Cryptocurrency payments
- International shipping
- Employee vacation policies

The system tests different cosine similarity thresholds to determine whether a question should receive a policy recommendation or be rejected as unsupported.

The tested thresholds include:

- `0.1`
- `0.2`
- `0.3`

The results showed that lower thresholds could accept unrelated questions, while higher thresholds could reject questions that had relevant policies.

This demonstrates the importance of testing unsupported requests before using a retrieval system in a real customer support environment.

---

## Proposed AI Assistant Architecture

The complete AI Customer Support Assistant is designed as an advisory system that could support customer service representatives.

The proposed workflow includes:

1. Customer support question submission
2. Privacy and authorization checks
3. Request classification
4. Company policy retrieval
5. Relevance evaluation
6. AI-generated response drafting
7. Response validation
8. Human review and approval

The proposed system would allow representatives to review retrieved information and approve responses before communicating with customers.

It would not independently issue refunds, cancel orders, or modify customer accounts.

Only the document indexing and retrieval functionality has been implemented in the current Python prototype. The remaining components are proposed designs.

---

## Evaluation

The implementation evaluates retrieval performance through:

- Correct policy identification
- Recall@1
- Recall@3
- Document similarity scores
- Baseline comparison
- Improved retrieval comparison
- Unsupported-question testing
- Experimental rejection thresholds
- Error analysis

The project also examines limitations involving:

- Incorrect document selection
- Unsupported information
- Similar wording across policies
- Privacy and authorization
- Outdated policy documents
- Human oversight requirements

---

## Tech Stack

- Language: Python 3
- Environment: Google Colab / Jupyter Notebook
- Libraries:
  - `scikit-learn`
  - `pandas`
  - `numpy`
  - `matplotlib`
- Techniques:
  - TF-IDF
  - Cosine Similarity
  - Information Retrieval
  - Text Analysis
  - Retrieval Evaluation
- Version Control: GitHub

---

## Project Files

The main implementation is located in:

`AI Customer Support Assistant.ipynb`

The project report is located in:

`AI Customer Support Assistant Project Report.pdf`

The notebook contains:

- Fictional company policy dataset
- Customer support test questions
- Text preprocessing
- Word-based TF-IDF retrieval
- Character-based TF-IDF retrieval
- Cosine similarity calculations
- Document ranking
- Recall@1 evaluation
- Recall@3 evaluation
- Baseline and improved method comparison
- Retrieval performance visualization
- Unsupported-question testing
- Experimental relevance thresholds

The PDF report includes the proposed AI architecture, evaluation findings, limitations, risk analysis, and recommendations for future development.

---

## How to Run

1. Download or clone the repository.

2. Open:

   `AI Customer Support Assistant.ipynb`

   in Google Colab or Jupyter Notebook.

3. Run all notebook cells.

4. Review the output for:

   - Retrieved policy documents
   - Similarity scores
   - Ranked search results
   - Recall@1
   - Recall@3
   - Baseline and improved retrieval comparison
   - Performance visualization
   - Unsupported-question results
   - Relevance threshold testing

The fictional policy dataset and evaluation questions are included directly in the notebook.

No external dataset download or API key is required.

Required Python libraries are Scikit-learn, Pandas, NumPy, and Matplotlib.
