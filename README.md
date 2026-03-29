# FUTURE_ML_02
An end-to-end NLP pipeline that automatically classifies customer support tickets into categories and assigns priority levels  helping support teams respond faster and smarter.

Given a raw customer support message, the system answers two questions:
What type of issue is this? → Category (Technical, Billing, Product, Account, Shipping)
How urgent is it? → Priority (High / Medium / Low)

Dataset
Source: Kaggle — Customer Support Ticket Dataset
Size: 8,469 support tickets
Key columns used: Ticket Subject, Ticket Description, Ticket Priority

Tools & Libraries
Python-Core programming language
NLTKText - preprocessing (tokenization, stopwords, lemmatization)
Scikit-learnTF-IDF vectorization, Logistic Regression, evaluation metrics
PandasData- loading, manipulation and label engineering
Matplotlib & SeabornVisualisations (confusion matrix, category distribution, heatmap)
Google ColabDevelopment environment

Key Features
Text cleaning and tokenization pipeline
Supervised classification with Logistic Regression
Engineered clean labels from inconsistent source data
Priority tagging with keyword rules engine
Confidence scores for every prediction
Full model evaluation with confusion matrix and classification report
classify_ticket() — single function pipeline for any new ticket
