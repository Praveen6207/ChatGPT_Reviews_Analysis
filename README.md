# 💬 ChatGPT Reviews Analysis

> **Analyzing 196K+ user reviews to understand customer sentiment, feedback themes, common issues, and trends over time.**

This project analyzes a large dataset of **ChatGPT user reviews** using Python to identify patterns in customer feedback, sentiment, ratings, and recurring issues.

The analysis follows an end-to-end data analytics workflow — **data cleaning → exploratory analysis → sentiment analysis → text analysis → issue categorization → temporal analysis → business insights**.

---

## 🎯 Business Objective

Customer reviews contain valuable information about what users like, what frustrates them, and what improvements they expect.

The objective of this project is to answer questions such as:

* ⭐ How are users rating ChatGPT?
* 😊 What are users saying positively about the product?
* 😡 What are the most common negative issues?
* 🛠️ What features or improvements are frequently requested?
* 📈 How has review volume changed over time?
* 📊 How does sentiment vary across different periods?
* 🔍 What recurring themes appear in customer feedback?

---

## 📂 Dataset

**Source:** [ChatGPT Reviews Dataset](https://docs.google.com/spreadsheets/d/1JfYyJdQvZ0QwJqV8L3c0sZQW6y8jVq0Q/edit)

**Dataset size:** ~196K reviews

### Key Columns

| Column        | Description                       |
| ------------- | --------------------------------- |
| `review_id`   | Unique identifier for each review |
| `review`      | User-provided review/feedback     |
| `ratings`     | User rating from 1–5              |
| `review_date` | Date when the review was posted   |

---

# 🔄 Project Workflow

```text
Raw Dataset
     ↓
Data Cleaning & Validation
     ↓
Exploratory Data Analysis
     ↓
Sentiment Analysis
     ↓
Positive / Negative / Neutral Classification
     ↓
Keyword & Phrase Extraction
     ↓
Issue Categorization
     ↓
Temporal Trend Analysis
     ↓
Business Insights
```

---

# 🧹 1. Data Cleaning & Preparation

The raw dataset was prepared for analysis by:

* Standardizing column names
* Checking missing values
* Handling missing review text
* Converting `review_date` into datetime format
* Validating rating values
* Preparing text data for sentiment and keyword analysis
* Removing unnecessary characters during text processing

### Why this matters

Reliable analysis starts with reliable data.

> **Clean Data → Accurate Analysis → Better Insights**

---

# 📊 2. Exploratory Data Analysis

The dataset was explored to understand:

* Rating distribution
* Review volume
* Sentiment distribution
* Subjectivity patterns
* Relationship between ratings and sentiment
* Review activity over time

This helped establish the overall structure and behavior of the dataset before performing deeper text analysis.

---

# 🤖 3. Sentiment Analysis

**TextBlob** was used to calculate sentiment scores for each review.

### Polarity

Polarity measures whether the review is more:

```text
Negative ←──── Neutral ────→ Positive
```

### Subjectivity

Subjectivity measures whether the review is more:

```text
Objective / Factual ←────→ Opinion-Based
```

Reviews were then categorized into:

* 🟢 Positive
* 🟡 Neutral
* 🔴 Negative

---

# 😊 4. Positive Review Analysis

Positive reviews were analyzed to identify the aspects users appreciated most.

The analysis included:

* Frequent words
* Common phrases
* Repeated positive themes
* Rating patterns
* Frequently mentioned product strengths

This helps identify areas that contribute to positive user experiences.

---

# 😡 5. Negative Review Analysis

Negative reviews were analyzed to identify recurring customer pain points.

Issues were grouped into categories such as:

### 🖥️ Performance

Examples:

* Slow
* Lag
* Crash

### ➕ Features

Examples:

* Missing functionality
* Feature requests
* Required improvements

### 🎨 User Experience

Examples:

* Confusing
* Difficult
* Usability-related complaints

### 📉 Accuracy

Examples:

* Wrong answers
* Incorrect information
* Reliability concerns

### 💰 Subscription & Pricing

Examples:

* Expensive
* Pricing concerns
* Subscription-related feedback

This converts unstructured customer comments into **structured business categories**.

---

# 😐 6. Neutral Review Analysis

Neutral reviews were further categorized to distinguish different types of feedback.

Categories included:

* 🧩 Feature Requests
* ❓ Questions
* 🙂 Positive-Leaning
* 🙁 Negative-Leaning
* ⚪ Truly Neutral

This provides additional context that a simple positive/negative sentiment classification may miss.

---

# 📈 7. Temporal Analysis

Review activity was analyzed over time to identify changes in customer feedback.

The analysis tracks:

* Monthly review volume
* Sentiment distribution over time
* Changes in customer feedback patterns
* Growth in review activity

This helps identify whether customer sentiment and feedback themes change across different periods.

---

# 📊 Visualizations

The project includes visualizations covering:

* 📦 Sentiment distribution
* ⭐ Rating distribution
* 📊 Rating vs. sentiment
* 📉 Subjectivity score distribution
* 🔤 Common positive phrases
* 🔤 Common negative phrases
* 🛠️ Negative issue categories
* 🧩 Neutral review categories
* 📅 Review volume over time
* 📈 Monthly sentiment trends

---

# 🔍 Key Analytical Areas

| Analysis               | Purpose                                          |
| ---------------------- | ------------------------------------------------ |
| Rating Analysis        | Understand overall user ratings                  |
| Sentiment Analysis     | Identify positive, neutral and negative feedback |
| Keyword Analysis       | Discover frequently mentioned topics             |
| Issue Categorization   | Convert feedback into structured themes          |
| Temporal Analysis      | Identify changes in feedback over time           |
| Review Volume Analysis | Understand customer engagement patterns          |

---

# 🛠️ Technologies Used

### Programming & Analysis

* 🐍 **Python**
* 🐼 **Pandas**
* 🔢 **NumPy**

### NLP & Text Analysis

* 🤖 **TextBlob**
* 🔎 **Regular Expressions (`re`)**
* 📚 **Collections / Counter**

### Data Visualization

* 📊 **Matplotlib**
* 📈 **Seaborn**

### Environment

* 📓 **Jupyter Notebook**

---

# 📁 Repository Structure

```text
ChatGPT_Reviews_Analysis/
│
├── ChatGPT_Reviews_Analysis.ipynb
│
└── README.md
```

---

# 💡 Business Value

This project demonstrates how unstructured customer feedback can be transformed into structured analytical insights.

The workflow can support business teams in:

* Identifying recurring customer pain points
* Understanding product strengths
* Prioritizing frequently requested improvements
* Monitoring changes in customer sentiment
* Understanding customer experience trends
* Supporting product and customer experience decisions

---

# 📌 Skills Demonstrated

**Data Analytics**

`EDA` `Data Cleaning` `Data Validation` `Trend Analysis`

**Python**

`Pandas` `NumPy` `Regex` `TextBlob`

**NLP / Text Analytics**

`Sentiment Analysis` `Keyword Extraction` `Text Classification`

**Visualization**

`Matplotlib` `Seaborn`

**Business Analytics**

`Customer Feedback Analysis` `Issue Categorization` `Trend Analysis` `Insight Generation`

---

# 🚀 Future Improvements

Potential extensions to this project include:

* Topic modeling using **LDA or BERTopic**
* Advanced NLP using **Transformer-based models**
* Interactive dashboard using **Power BI**
* Automated sentiment monitoring pipeline
* Review classification using machine learning
* Word clouds and advanced phrase analysis
* Automated monthly customer-feedback reporting

---

⭐ If you find this project useful, feel free to explore the notebook and the other analytics projects in my portfolio.
