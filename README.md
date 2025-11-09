# Legal Clause Similarity Analysis

## FAST-NUCES Islamabad - Deep Learning (CS452) Assignment 2
**Student Information:**
- Name: Maryam
- Roll Number: 22i1924
- Course: Deep Learning (CS452)
- Instructor: Mahnoor Tariq & Dr. Qurat Ul Ain

## Project Overview
This project implements and compares two neural network architectures for analyzing semantic similarity between legal clauses:
1. Siamese BiLSTM
2. Siamese Attention

### Project Structure
- `code.ipynb`: Main implementation notebook
- `requirements.txt`: Required Python packages
- `images/`: Generated plots and visualizations
- `report/`: Project report and analysis

### Models Implemented
1. **Siamese BiLSTM**
   - Bidirectional LSTM layers
   - Embedding dimension: 128
   - LSTM units: 64

2. **Siamese Attention**
   - Multi-head attention mechanism
   - Learned positional embeddings
   - Number of attention heads: 4

### Dataset
The project uses the Legal Clause Dataset from Kaggle, containing various categories of legal clauses.

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### Requirements
```bash
pip install -r requirements.txt
```

### Training
The notebook includes the complete pipeline:
- Data loading and preprocessing
- Model training and evaluation
- Performance comparison
- Qualitative analysis