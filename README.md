# 📊 Marketing Attribution Analysis

## 🚀 Overview
This project focuses on analyzing customer journey data to understand how different marketing channels contribute to conversions. By implementing multiple attribution models, the goal is to identify high-performing channels and optimize marketing strategies.

---

## 🎯 Objectives
- Analyze customer interactions across marketing channels  
- Assign conversion credit using different attribution models  
- Compare model outputs to identify key revenue-driving channels  
- Provide actionable insights for marketing optimization  

---

## 📂 Dataset
The dataset contains user-level interaction data, including:
- `user_id` – Unique identifier for each user  
- `channel` – Marketing channel (e.g., Email, Social, Direct)  
- `interaction_type` – Type of interaction (click, impression, etc.)  
- `timestamp` – Time of interaction  
- `conversion` – Whether the user converted (0/1)  
- `conversion_value` – Revenue generated from conversion  

---

## 🧹 Data Preprocessing
- Handled missing values and inconsistent data  
- Removed duplicates  
- Converted timestamps to datetime format  
- Treated outliers using IQR method  
- Standardized column names  

---

## 📊 Exploratory Data Analysis (EDA)
- Distribution of interactions across channels  
- Conversion rates by channel  
- Revenue contribution analysis  
- User behavior patterns  

---

## ⚙️ Attribution Models Implemented

### 🔹 Single-Touch Models
- **First-Touch Attribution** – Credit assigned to the first interaction  
- **Last-Touch Attribution** – Credit assigned to the final interaction  
- **Last Non-Direct Attribution** – Ignores direct traffic  

---

### 🔹 Multi-Touch Models
- **Linear Attribution** – Equal credit to all touchpoints  
- **U-Shaped Attribution** – Higher weight to first and last interactions  
- **Time Decay Attribution** – More credit to recent interactions  

---

### 🔹 Advanced Models
- **Markov Chain Model**  
  - Uses transition probabilities  
  - Measures channel importance via removal effect  

- **Shapley Value Model**  
  - Based on cooperative game theory  
  - Fairly distributes contribution across channels  

---

## 📈 Results & Insights
- Identified top-performing marketing channels  
- Observed differences between simple and advanced attribution models  
- Highlighted channels undervalued by last-touch models  
- Provided a balanced view using combined model outputs  

---

## 🛠️ Tech Stack
- **Python**  
- **Pandas, NumPy** – Data manipulation  
- **Matplotlib, Seaborn** – Data visualization  
- **Scikit-learn** – Supporting analysis  

---

## 📌 Key Takeaways
- Attribution modeling provides deeper insights than traditional analysis  
- Multi-touch and probabilistic models offer more realistic credit distribution  
- Data-driven decisions can significantly improve marketing ROI  

---

## ▶️ How to Run
1. Clone the repository  
```bash
git clone https://github.com/your-username/your-repo-name.git
