AI Smart Answer Sheet Evaluator

An intelligent AI-powered web application that automatically evaluates student answer sheets using Natural Language Processing (NLP) and Machine Learning techniques.

This project compares student answers with model answers and generates:

Marks
Percentage
Feedback
Evaluation Result

It helps teachers reduce manual correction work and provides fast, automated answer evaluation.

🚀 Features

✅ Student Login & Signup System
✅ Upload PDF/TXT Answer Sheets
✅ AI-Based Answer Evaluation
✅ NLP Text Cleaning & Processing
✅ TF-IDF + Cosine Similarity Scoring
✅ Automatic Marks Calculation
✅ Percentage & Feedback Generation
✅ Flask REST API Backend
✅ Beautiful Responsive Frontend UI
✅ Multiple Model Question Paper Support

🧠 Technologies Used
Frontend
HTML5
CSS3
JavaScript

Backend
Python
Flask
Flask-CORS
Pyngrok

AI / NLP
NLTK
Scikit-learn
TF-IDF Vectorizer
Cosine Similarity

File Processing
PyMuPDF
Pandas
📂 Project Structure
AI-Smart-Answer-Sheet-Evaluator/
│
├── frontend/
│   ├── login.html
│   ├── signup.html
│   ├── correction.html
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── Model 1 Question Paper.csv
│   ├── Model 2 Question Paper.csv
│   └── uploads/
│
└── README.md

How AI Smart Answer Sheet Evaluator Works
Step 1 — User Login

The student or teacher first creates an account and logs into the system.

Step 2 — Upload Answer Sheet

The student uploads the answer sheet in:

PDF format
TXT format
Step 3 — Text Extraction

The system reads the uploaded file and extracts all the text from it.

Example:

Student Answer:
Water is important for plants because...
Step 4 — Text Cleaning using NLP

The AI cleans the text by:

converting to lowercase
removing symbols
removing unnecessary words
converting words into simple form

This improves answer comparison accuracy.

Step 5 — Compare with Model Answer

The system compares:

Student Answer
Model Answer

using:

TF-IDF
Cosine Similarity

It checks how similar both answers are.

Step 6 — Calculate Marks

Based on similarity score, marks are given.

Example:

Similarity above 80% → Full Marks
Similarity around 60% → Partial Marks
Very low similarity → 0 Marks
Step 7 — Generate Result

Finally, the system displays:

Total Marks
Percentage
Feedback

Example:

Marks: 12.4 / 30
Percentage: 41.33%
Feedback: Average
Simple Flow
Upload Answer Sheet
        ↓
Extract Text
        ↓
Clean Text using NLP
        ↓
Compare with Model Answer
        ↓
Calculate Similarity
        ↓
Generate Marks & Feedback
