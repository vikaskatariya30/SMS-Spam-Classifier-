# 📩 SMS Spam Classifier

A machine learning web app that classifies SMS/email messages as **Spam** or **Not Spam**, built with Python, scikit-learn, NLTK, and Streamlit.

## 🚀 Demo

Enter any message into the app and get an instant prediction on whether it's spam.

## 🧠 How It Works

1. **Text Preprocessing** — the input message is lowercased, tokenized, stripped of stopwords and punctuation, and stemmed using NLTK's `PorterStemmer`.
2. **Vectorization** — the cleaned text is converted into numerical features using a pre-trained `TfidfVectorizer` (`vectorizer.pkl`).
3. **Prediction** — the vectorized input is passed to a trained classification model (`model.pkl`) to predict **Spam** or **Not Spam**.

## 📁 Project Structure

```
SMS-Spam-Classifier-/
├── app.py                  # Streamlit web app
├── model_training.ipynb    # Notebook: data exploration, preprocessing, model training
├── model.pkl                # Trained classification model
├── vectorizer.pkl            # Fitted TF-IDF vectorizer
├── requirment.txt            # Python dependencies
└── LICENSE
```

## 🛠️ Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/vikaskatariya30/SMS-Spam-Classifier-.git
   cd SMS-Spam-Classifier-
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirment.txt
   ```

3. **Download NLTK data** (required for tokenization and stopwords)
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   ```

4. **Run the app**
   ```bash
   streamlit run app.py
   ```

5. Open the local URL Streamlit provides (usually `http://localhost:8501`), type a message, and click **Predict**.

## 🧰 Tech Stack

- **Python**
- **Streamlit** — web app interface
- **scikit-learn** — model training and TF-IDF vectorization
- **NLTK** — text preprocessing (tokenization, stopwords, stemming)
- **Pickle** — model/vectorizer serialization

## 📓 Model Training

The full training workflow — data cleaning, exploratory data analysis, feature engineering, model selection, and evaluation — is documented in [`model_training.ipynb`](./model_training.ipynb).

## 📄 License

This project is licensed under the [Apache-2.0 License](./LICENSE).

## 👤 Author

**Vikas Katariya**
GitHub: [@vikaskatariya30](https://github.com/vikaskatariya30)