# MediBot – NLP-Based Medical Chatbot

## Project Overview
MediBot is an end-to-end NLP-based medical chatbot developed using Python and Machine Learning. It processes free-text symptom descriptions and predicts the most likely disease using trained machine learning models.

The chatbot provides structured responses containing disease information, symptoms, precautions and severity-related guidance.

## Project Objectives
- Process user symptom descriptions using Natural Language Processing.
- Clean and preprocess medical text data.
- Apply TF-IDF feature extraction.
- Train and compare multiple machine learning classifiers.
- Predict diseases from symptom descriptions.
- Generate structured and understandable chatbot responses.

## Dataset
- Dataset: Symptom2Disease
- Total records: 1,200
- Disease categories: 24
- Training samples: 960
- Testing samples: 240

## Technologies Used
- Python 3
- Google Colab / Jupyter Notebook
- NLTK
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Joblib

## Main Modules
1. TextPreprocessor – Cleans and preprocesses user text.
2. IntentRecognizer – Identifies greetings, help requests and symptom queries.
3. TF-IDF and Classifier – Extracts text features and predicts diseases.
4. KnowledgeBase – Stores information about 24 medical conditions.
5. ResponseGenerator – Generates structured chatbot responses.
6. MedicalChatbot – Coordinates the complete chatbot workflow.

## Machine Learning Models
The following classifiers were compared:
- Logistic Regression
- Multinomial Naive Bayes
- Linear Support Vector Machine (SVM)
- Random Forest

## Results
Multinomial Naive Bayes achieved the highest test accuracy of 97.92% on 240 held-out test samples.

Weighted precision, recall and F1-score were 0.98.

## Project Documentation
Refer to the uploaded internship report PDF for detailed project implementation, methodology, architecture and evaluation.

## Limitations
This project is an educational prototype and has not been clinically validated. Its predictions must not be treated as medical diagnoses or a substitute for professional medical advice.

## Project Type
Individual AI and Machine Learning Project

