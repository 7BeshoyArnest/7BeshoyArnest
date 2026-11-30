<h1 align="center">Hi, I'm Beshoy Arnest 👋</h1>

<h3 align="center">Junior AI Engineer · NLP & Computer Vision · LLMs & Deep Learning</h3>

<p align="center">
  <a href="mailto:beshoyarnest01@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-beshoyarnest01@gmail.com-D14836?style=flat&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/beshoy-arnest-a3548a23a/">
    <img src="https://img.shields.io/badge/LinkedIn-Beshoy_Arnest-0A66C2?style=flat&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/7BeshoyArnest">
    <img src="https://img.shields.io/badge/GitHub-7BeshoyArnest-181717?style=flat&logo=github&logoColor=white"/>
  </a>
</p>

---

## 🧠 About Me

I'm a **Junior AI Engineer** and recent graduate working on **NLP, Computer Vision, and Large Language Models**, with hands-on **Data Science and ML** projects.

- 🔭 I build **end-to-end AI projects** — from model training to REST APIs and demo apps
- ⚡ **94.5% accuracy** on a held-out test set for Arabic sentiment analysis and **~93%** token accuracy for Named Entity Recognition
- 🚀 **Fine-tuning transformers** with LoRA & GRPO, and serving models with **FastAPI / Flask + Docker**
- 📊 Also **Data Science** projects — fraud detection, churn prediction, EDA, and BI dashboards
- 🎓 B.Sc. in Computers and Information, Minia University, 2021 – 2025 (GPA: 3.1/4.0)
- 🌍 Open to **collaborations, research, and junior AI/ML opportunities**

---

## 🚀 Featured Projects

### 🔬 ClearSight — AI-Powered Eye Disease Detection *(Graduation Project)*
> Screens retinal fundus images for **cataract, diabetic retinopathy and glaucoma** (plus a normal class) with VGG19 transfer learning. Team project: I built the model and the Flask prediction API; the .NET backend and web app were built mainly by a teammate.

- 📈 Validation accuracy: **87.43%** | F1: Cataract 0.92, DR 0.98, Glaucoma 0.79 (training accuracy 99.47%, so the model overfits)
- 🛠️ Python · TensorFlow · Keras · VGG19 · Flask REST API · Medical Image Classification
- 🔗 [GitHub](https://github.com/7BeshoyArnest/ClearSight)

---

### 🤖 GRPO Fine-Tuning of SmolLM-135M for Length-Controlled Summaries
> Fine-tuned SmolLM-135M-Instruct with **GRPO** + **LoRA** so summaries stay close to a target length (follows the Hugging Face course GRPO tutorial, with my own FastAPI + Streamlit deployment).

- 🛠️ Python · LLMs · GRPO · LoRA · Hugging Face · FastAPI · Streamlit · W&B · Docker
- 🔗 [GitHub](https://github.com/7BeshoyArnest/FineTuning_SmolLM2-135M_UsingGRPO) · [Live Demo](https://7beshoyarnest-finetuning-smollm2-135m-u-streamlit-appapp-3zmsha.streamlit.app/)

---

### 🌐 Arabic Sentiment Analysis with Fine-Tuned AraBERT
> End-to-end Arabic sentiment analysis with **emoji-aware tokenization**, fine-tuned on the Arabic Sentiment Twitter Corpus.

- 📈 Test accuracy: **94.55%** | Macro F1: **94.55%** | AUC: **0.986**
- 🛠️ Python · NLP · AraBERT · Transformer Fine-tuning · FastAPI · Streamlit · Docker
- 🔗 [GitHub](https://github.com/7BeshoyArnest/arabic-bert-sentiment) · [Live Demo](https://7beshoyarnest-arabic-bert-sentiment-streamlit-appapp-juapkj.streamlit.app/)

---

### 🏷️ Transformer-Based Named Entity Recognition (NER)
> Token-level entity recognition (persons, locations, organizations) using fine-tuned **BERT** on WikiANN.

- 📈 Accuracy: **~93%** | F1-Score: **~84.3%**
- 🛠️ Python · BERT · Token Classification · PyTorch · Hugging Face · seqeval · FastAPI · Docker
- 🔗 [GitHub](https://github.com/7BeshoyArnest/Named_Entity_Recognition) · [Live Demo](https://7beshoyarnest-named-entity-recognition-streamlit-appapp-slyhux.streamlit.app/)

---

### 💳 Credit Card Fraud Detection
> Fraud detection on highly imbalanced data (473 fraud cases in 275,663 transactions, ~0.17%). Compared undersampling, SMOTE (training split only) and no resampling with Logistic Regression, Decision Tree and Random Forest. Best: Random Forest with SMOTE, F1 0.80 on a held-out test set. Flask API with Swagger.

- 🛠️ Python · Scikit-learn · imbalanced-learn (SMOTE) · Pandas · Flask · Joblib
- 🔗 [GitHub](https://github.com/7BeshoyArnest/Credit_Card_Fraud_Detection_Using_ML)

---

### 🏦 Bank Customer Churn Prediction
> Predicts which bank customers are likely to leave. Compared six models; Random Forest was best at 81.9% accuracy, 55% precision and 63% recall on a held-out test set (SMOTE on the training split only). Flask API with Swagger.

- 🛠️ Python · Scikit-learn · imbalanced-learn (SMOTE) · Pandas · Flask
- 🔗 [GitHub](https://github.com/7BeshoyArnest/Bank_Customer_Churn_Prediction_Project_Using_ML)

---

### 🩺 Medical Chatbot (RAG)
> Answers medical questions from the Gale Encyclopedia of Medicine (Vol. 1) with retrieval-augmented generation: MiniLM embeddings, a Pinecone index and a Groq LLM, behind a Flask chat UI.

- 🛠️ Python · LangChain · Pinecone · Groq · Flask · Streamlit · Docker
- 🔗 [GitHub](https://github.com/7BeshoyArnest/Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask--Streamlit)

---

### 📊 Marketing Campaign Analysis
> Full pipeline: SQL Server cleaning → Python (NLTK VADER) review sentiment → four-page Power BI dashboard (conversion, social media, customer reviews).

- 🛠️ SQL (CTEs, window functions) · Python · NLTK · Power BI · DAX
- 🔗 [GitHub](https://github.com/7BeshoyArnest/Marketing_Analysis-python-SQL-Power_BI)

---

## 🛠️ Tech Stack

### AI & Machine Learning
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)

### NLP & LLMs
![Transformers](https://img.shields.io/badge/Transformers-FF6F00?style=flat&logo=huggingface&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-009688?style=flat)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat)

### Backend & MLOps
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![W&B](https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=flat&logo=weightsandbiases&logoColor=black)

### Data & BI
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

---

## 📜 Certifications

- 🎓 **Machine Learning Specialization** — DeepLearning.AI / Coursera (Andrew Ng)
- 🎓 **Introduction to PySpark** — DataCamp
- 🎓 **Big Data Fundamentals with PySpark** — DataCamp

---

## 📫 Let's Connect

<p align="center">
  <a href="mailto:beshoyarnest01@gmail.com">📧 beshoyarnest01@gmail.com</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/beshoy-arnest-a3548a23a/">💼 LinkedIn</a> &nbsp;|&nbsp;
  <a href="https://github.com/7BeshoyArnest">🐙 GitHub</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=7BeshoyArnest&label=Profile+Views&color=0e75b6&style=flat" alt="profile views" />
</p>
