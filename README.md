# AI-BASED SPAM MAIL MESSAGE DETECTOR WITH AWARENESS CHATBOT
AI-powered system to detect spam emails/messages and raise user awareness via a chatbot

An intelligent Machine Learning + NLP based web application that automatically detects Spam/Ham (Not Spam) emails and messages and educates users through an interactive awareness chatbot to prevent scams, phishing, and fraud.

Built as a Mini Project for B.E. Artificial Intelligence & Data Science.


 ## Features

✅ Spam/Ham message classification using ML

✅ High accuracy (99% with Linear SVM)

✅ Scam type detection (Phishing, Lottery, Job Scam, etc.)

✅ Awareness tips for user education

✅ Interactive chatbot guidance

✅ User authentication (Login/Register)

✅ Message history tracking

✅ Light/Dark mode UI

✅ Admin panel for model/database management



## Technologies Used

#Programming

Python

#Libraries & Frameworks

Scikit-learn,Pandas,NumPy.Regex,Streamlit,Pickle,ML & NLP,TF-IDF Vectorization,Naïve Bayes,Support Vector Machine (SVM),Linear SVM,Decision Tree


## Frontend

Streamlit UI

HTML, CSS


 ## Project Structure

📁 spam-detector


├── app.py                     # Main Streamlit application

├── spam_classifier.pkl        # Trained ML model

├── vectorizer.pkl             # TF-IDF vectorizer

├── users.pkl                  # User database

├── dataset.csv                # Training dataset



## How It Works

Step-by-step Flow

1️⃣ User enters email/message

2️⃣ Text preprocessing (cleaning, tokenization, stopword removal)

3️⃣ TF-IDF feature extraction

4️⃣ Linear SVM classification

5️⃣ Result displayed (Spam/Ham + confidence)

6️⃣ Chatbot provides awareness tips


## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|-----------|------------|-----------|-----------|
| Naïve Bayes | 96.4% | 95.1% | 94.8% | 94.9% |
| Decision Tree | 95.2% | 94.0% | 93.5% | 93.8% |
| **Linear SVM** | **99.0%** | **98.8%** | **99.2%** | **99.0%** |


✅ Linear SVM selected as final model


## Installation & Setup

Step 1 – Clone repo

git clone https://github.com/thrishashetty1210-rgb/AI-BASED-SPAM-MAIL-MESSAGE-DETECTOR-WITH-AWARENESS-CHATBOT.git spam-detector

cd spam-detector


Step 2 – Install dependencies

pip install -r requirements.txt

Step 3 – Run application

streamlit run app.py

Step 4 – Open browser

http://localhost:8501


## Application Screens

Spam/Ham detection interface

Classification result with confidence

Scam type awareness tips

Chatbot interaction

Login/Register system

<img width="940" height="371" alt="image" src="https://github.com/user-attachments/assets/a91f5472-9246-40fe-9464-934b89ae004f" />

#Frontend
<img width="940" height="456" alt="image" src="https://github.com/user-attachments/assets/d7aa985c-d5d2-4663-ab09-729ae447602f" />

#Options Available
<img width="940" height="455" alt="image" src="https://github.com/user-attachments/assets/6226d111-661e-4c77-a893-7b1480916f01" />

#Spam Detection
<img width="940" height="376" alt="image" src="https://github.com/user-attachments/assets/b4608316-8a1e-42e1-865e-8135354f9269" />

#Chatbot Response
<img width="940" height="322" alt="image" src="https://github.com/user-attachments/assets/ba1bf541-98b7-43db-b8a5-806d4b19b2b8" />



## Objectives

Automatically detect spam messages

Reduce phishing and online fraud

Educate users about cyber threats

Provide an easy-to-use interface

Combine AI detection with human awareness



## Future Enhancements

Gmail/Outlook integration

 Deep learning models (LSTM, BERT, Transformers)
 
 Real-time alerts
 
 Attachment & URL scanning
 
 Mobile app deployment
 
 Continuous learning from user feedback
 
 Smarter NLP chatbot (Rasa/Dialogflow)
 

## Team Members

Ruby Kumari Khadka

Sakshi

Sudeepthi

Thrisha
