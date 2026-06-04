# 🛡️ Real-Time Intelligent Spam/Phishing Tweet Classifier

An end-to-end Machine Learning and Natural Language Processing (NLP) framework designed to detect spam and phishing content on social media (specifically Twitter). By combining deep NLP text representations (TF-IDF) with engineered cybersecurity and behavioral features, the system dynamically scores incoming text for risk metrics, achieving near-perfect separation between legitimate and malicious streams.

---

## 🚀 Architectural & Engineering Flow

The framework processes raw text data into an inference-ready state through a dual-channel feature engineering architecture:

1.  **Text Representation Channel (NLP):** Raw content undergoes intensive text normalization (URL/mention stripping, case folding, and WordNet lemmatization via NLTK). It is then transformed into sparse word/n-gram matrices using a `TfidfVectorizer` mapping up to 10,000 distinct structural features.
2.  **Behavioral & Heuristic Channel (Numeric):** Parallel tracking pipelines compute custom domain heuristics (e.g., presence of known URL shorteners, urgent phishing flags, high-profile brand spoofs) alongside dynamic compound indexes (Bot Likelihood, Trust Factor, Influence Weight, and Virality/Reshare Probabilities).
3.  **Unified Processing & Inference:** Features are harmonized using a `ColumnTransformer`, scaled via `StandardScaler`, and evaluated through a class-weighted `LogisticRegression` model tailored for handling highly imbalanced cybersecurity streaming data.

---

## 🧪 Model Performance & Evaluation

The network achieved exceptional baseline performance when validated on the test division ($20\%$ holdout stratified partition):

*   **Overall Classification Accuracy:** **96.68%**
*   **Area Under the ROC Curve (ROC AUC):** **0.9861**
*   **Legitimate Stream (Class 0) Precision / Recall:** **99.05% / 97.10%**
*   **Phishing Stream (Class 1) Precision / Recall:** **83.33% / 93.96%**

### Confusion Matrix Insights
True Legit (0)         938                     28
True Phish (1)           9                    140

*The high recall on the Phishing class (93.96%) ensures that critical network threats and social engineering attempts are caught with minimum false negatives.*

---

## 🛠️ Dynamic Engine Features

The system evaluates text across four custom, algorithmically computed behavioral and risk assessment dimensions:

*   **Bot Score Index:** Measures automated generation likelihood based on structural text complexity, high URL/hashtag density, low emotional polarization, and a reduction in personal pronouns.
*   **Trust Factor:** Evaluates systemic text reliability by factoring in high frequencies of first-person personal pronouns, positive sentiment indicators, and penalizing excessive hyperlinking.
*   **Influence Score:** Estimates the potential authority of the text by weighting vocabulary diversity, overall length, and linguistic emotional intensity.
*   **Probability of Reshare:** Forecasts the virality potential of a message by mapping standard hashtag/mention counts, structural length sweet spots ($5 \le \text{word count} \le 20$), and emotional weight.

---

## 📦 Prerequisites & Local Installation

### Core Software Environment
*   **Python:** `3.8+`
*   **Key Libraries:** `scikit-learn`, `nltk`, `pandas`, `numpy`, `matplotlib`

### Setting up the Environment
1. Clone the repository and install dependencies:
```bash
pip install pandas numpy scikit-learn nltk wordcloud networkx matplotlib
