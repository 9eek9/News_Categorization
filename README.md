# 📰 News Categorization using Natural Language Processing (NLP)

This project demonstrates how to classify English-language news articles into multiple categories using **Natural Language Processing (NLP)** and **Machine Learning** techniques.  
It applies various vectorization and classification models to identify the best-performing approach for text-based categorization tasks.

---

## 🎯 Objective

To automatically categorize news articles into predefined topics (e.g., Business, Sports, Politics, Tech, Entertainment) using machine learning and text feature extraction methods.

---

## 📊 Dataset Overview

- **Dataset:** English news dataset (Kaggle / open dataset)  
- **Records:** ~2,000–3,000 news articles  
- **Features:**
  - `title` — headline of the article  
  - `text` — full article content  
  - `category` — target label  

| Example | Title | Text | Category |
|----------|-------|------|-----------|
| 1 | “Central Bank cuts interest rates again” | The central bank reduced rates for the third time this year... | Business |
| 2 | “Team wins championship after thrilling final” | Fans celebrated as the team secured their second title... | Sports |

---

## ⚙️ Data Preprocessing

- Lowercasing and punctuation removal  
- Tokenization and stopword filtering (using **nltk**)  
- Lemmatization (optional for cleaner text)  
- Text vectorization via:
  - **TF-IDF Vectorizer**  
  - **Count Vectorizer (baseline)**  
- Train/test split → 80% training, 20% testing  

---

## 🤖 Models Implemented

| Model | Accuracy | Remarks |
|--------|-----------|----------|
| Multinomial Naïve Bayes | **96.0%** | Best overall performance |
| Support Vector Machine (SVM) | 95.1% | Excellent for high-dimensional data |
| Logistic Regression | 94.5% | Strong baseline |
| Random Forest | 93.2% | Slower but interpretable |
| Decision Tree | 90.0% | Slight overfitting |

> ✅ **Final Model Selected:** Multinomial Naïve Bayes with TF-IDF Vectorizer  

---

## 📈 Evaluation Metrics

- Accuracy  
- Precision, Recall, and F1-score  
- Confusion Matrix visualization  
- Per-class metrics to analyze misclassifications  

---

## 💡 Key Insights

- **TF-IDF** features performed significantly better than raw counts.  
- Naïve Bayes achieved top accuracy with minimal tuning.  
- SVM performed well but required more computation.  
- Clean preprocessing is the foundation for strong NLP results.  

---

## 🧰 Tech Stack

- **Python 3.10+**
- **pandas**, **numpy**, **matplotlib**, **seaborn**
- **nltk** — text tokenization and stopword removal
- **scikit-learn** — vectorization, model building, and evaluation

---

## ⚙️ How to Run

```bash
# 1️⃣ Install dependencies
pip install -r requirements.txt

# 2️⃣ Open notebook
jupyter notebook News_Categorization.ipynb

# 3️⃣ Run all cells to train and evaluate models
```

---

## 📁 Project Structure

```
News_Categorization/
│
├── News_Categorization.ipynb    # Main notebook
├── requirements.txt
├── README.md
└── dataset.csv                  # (Optional dataset, not required if using Kaggle link)
```

---

## 🚀 Applications

- Automated news classification systems  
- Topic detection for blogs and social media posts  
- Content recommendation and tagging engines  

---

## 👩‍💻 Author

**Ei Ei Khaing**  
Graduate Certificate in Artificial Intelligence & Machine Learning  
Fanshawe College | London, Ontario, Canada  

🔗 [LinkedIn](https://www.linkedin.com/in/ei-khaing-42595028)    
💻 [GitHub](https://github.com/9eek9)

---

## 🏷️ Keywords
`NLP` `Text Classification` `Machine Learning` `Naive Bayes` `TF-IDF` `News Categorization` `scikit-learn` `Fanshawe College`
