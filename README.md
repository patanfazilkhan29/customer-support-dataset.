# 📧 Customer Support Emails Dataset with Responses

This repository contains a sample dataset of **customer support emails** along with **human-like professional responses**.  
It can be used for:
- Training customer support AI models
- Fine-tuning NLP models (classification, summarization, response generation)
- Building customer service automation tools

---

## 📂 Files Included
- **support_emails_with_responses.csv** → Original emails + AI-generated human-like responses  
- **example_usage.py** → Sample Python code to load and explore the dataset  

---

## 📊 Dataset Columns
- `sender` → The email sender’s address  
- `subject` → Email subject line  
- `body` → Main message body  
- `sent_date` → Timestamp of the email  
- `response` → Professional human-like reply  

---

## 🚀 Example Usage

```python
import pandas as pd

# Load the dataset
df = pd.read_csv("support_emails_with_responses.csv")

# Preview first few rows
print(df.head())
