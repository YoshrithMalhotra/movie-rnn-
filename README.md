# 🎬 IMDB Movie Review Sentiment Analysis using Simple RNN

A deep learning web application that analyzes movie reviews and classifies them as **Positive** or **Negative** using a trained Simple Recurrent Neural Network (RNN).

The application allows users to enter a movie review and receive a sentiment prediction along with the model's prediction score.

## 🚀 Live Demo

**[Try the Movie Review Sentiment Analyzer](https://movie-rnn.streamlit.app)**

## 📌 Project Overview

Sentiment analysis is a Natural Language Processing (NLP) task that identifies the emotional polarity of textual data.

This project uses a Simple RNN trained on the IMDB movie review dataset to classify reviews into two sentiment categories:

- Positive
- Negative

The trained model is integrated into a Streamlit application, providing a simple and interactive interface for real-time sentiment classification.

## 🧠 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Streamlit
- IMDB Movie Review Dataset

## ⚙️ How It Works

1. The user enters a movie review into the application.
2. The input text is converted into numerical tokens using the IMDB word index.
3. The encoded sequence is padded to a fixed length of 500.
4. The pre-trained Simple RNN model processes the sequence.
5. The model generates a sentiment prediction score.
6. The application classifies the review as Positive or Negative based on a threshold of 0.5.

## 📂 Project Structure

```text
movie-rnn-/
├── main.py
├── requirements.txt
├── simple_rnn_imdb.h5
└── README.md
```

## 🖥️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/YoshrithMalhotra/movie-rnn-.git
cd movie-rnn-
```

### 2. Create a virtual environment

```bash
python3.11 -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the application

```bash
streamlit run main.py
```

The application will open locally in your browser.

## 📊 Model Details

- **Architecture:** Simple Recurrent Neural Network (RNN)
- **Task:** Binary Sentiment Classification
- **Dataset:** IMDB Movie Reviews
- **Output:** Positive or Negative Sentiment
- **Sequence Length:** 500 tokens
- **Classification Threshold:** 0.5

## 🌐 Deployment

The application is deployed using Streamlit Community Cloud.

**Live Application:** https://movie-rnn.streamlit.app

## 🎯 Learning Objectives

This project explores:

- Text preprocessing and tokenization
- Sequence padding for NLP models
- Recurrent Neural Networks for text classification
- Model inference using TensorFlow and Keras
- Deploying machine learning applications using Streamlit

## 👨‍💻 Author

**Yoshrith Malhotra**

[GitHub Profile](https://github.com/YoshrithMalhotra)

---

*Built as a hands-on deep learning and NLP project.*
