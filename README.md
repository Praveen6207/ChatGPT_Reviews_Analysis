# ChatGPT Reviews Analysis

This repository contains a comprehensive analysis of **ChatGPT user reviews** using Python.  
The project focuses on **data cleaning, sentiment analysis, keyword extraction, and temporal trend analysis** to uncover key insights from the dataset.  

---

## 📂 Dataset
- 🌐 Source: [ChatGPT Reviews Dataset](https://docs.google.com/spreadsheets/d/1btlPNzWPtGGg3y_GTMtOv5E2liz6K2eKChB-1101TNw/edit?usp=sharing)  
- 📊 Size: ~196,000 reviews  
- 📑 Columns:
  - 🆔 `review_id` → Unique identifier for each review  
  - 💬 `review` → User-provided feedback text  
  - ⭐ `ratings` → Rating score (1–5)  
  - 📅 `review_date` → Date when the review was posted  

---

## ⚙️ Project Workflow

### 1. 🧹 **Data Cleaning**
- 🔠 Standardized column names  
- 🧩 Handled missing values in reviews  
- ⏰ Converted `review_date` to datetime  
- 🔢 Ensured `ratings` is numeric  

### 2. 🤖 **Sentiment Analysis**
- 📝 Used **TextBlob** to calculate:  
  - ➕ **Polarity** (positive ↔ negative)  
  - 🎭 **Subjectivity** (factual ↔ opinion-based)  
- 🏷️ Categorized reviews into **Positive, Negative, Neutral**  

### 3. 😃 **Positive Review Insights**
- 🔍 Extracted frequent **keywords and phrases** from positive reviews  
- 🌟 Highlighted what users liked most  

### 4. 😡 **Negative Review Insights**
- 🛠️ Identified common issues using keyword mapping:  
  - 🖥️ **Performance** (slow, crash, lag)  
  - ➕ **Features** (missing, needed)  
  - 🎨 **User Experience** (confusing, difficult)  
  - 📉 **Accuracy** (wrong, incorrect)  
  - 💰 **Subscription** (expensive, pricing)  

### 5. 😐 **Neutral Reviews**
- 🗂️ Categorized neutral feedback into:  
  - 🧩 Feature Requests  
  - ❓ Questions  
  - 🙂 Positive-leaning  
  - 🙁 Negative-leaning  
  - ⚪ Truly Neutral  

### 6. ⏳ **Temporal Analysis**
- 📈 Tracked review **volume growth over time**  
- 📅 Analyzed **sentiment distribution trends** across months  

---

## 📊 Visualizations
The analysis includes several plots:
- 📦 Distribution of review sentiments  
- 📉 Histogram of subjectivity scores  
- 🏷️ Rating distribution by sentiment  
- ✨ Most common positive/negative phrases  
- 🛠️ Categorization of negative issues  
- ⚖️ Categorization of neutral reviews  
- 📆 Review volume over time  
- ⏱️ Sentiment trends across months  

---

## 🛠️ Technologies Used
- 🐍 **Python**  
- 🐼 **Pandas** – Data manipulation  
- 🤖 **TextBlob** – Sentiment analysis  
- 📊 **Matplotlib & Seaborn** – Visualization  
- 🔎 **Regex & Collections.Counter** – Text cleaning & keyword extraction  

---
