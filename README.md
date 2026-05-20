# 📊 Customer Churn Prediction using Machine Learning

## 📌 Project Overview

Customer churn prediction is an important business problem where companies aim to identify customers who are likely to discontinue their services.

This project uses Machine Learning techniques to analyze customer-related data and predict customer churn based on factors such as:

- Customer tenure
- Monthly charges
- Contract type
- Payment method

The project demonstrates the complete Machine Learning workflow including:
- Data preprocessing
- Exploratory data analysis
- Model training
- Prediction
- Performance evaluation

This project was developed as part of my learning journey in Machine Learning and Data Science and serves as a portfolio project for internship and interview preparation.

---

# 🛠️ Technologies Used

- 🐍 Python
- 📊 Pandas
- 🔢 NumPy
- 📈 Matplotlib
- 🎨 Seaborn
- 🤖 Scikit-learn
- 📓 Jupyter Notebook

---

# 📂 Dataset Features

The dataset includes customer-related attributes used to analyze and predict customer churn.

- 📅 **tenure** — Duration of customer subscription  
- 💰 **MonthlyCharges** — Monthly amount charged to the customer  
- 📜 **Contract** — Type of customer contract  
- 💳 **PaymentMethod** — Customer payment method  
- 🔄 **Churn** — Indicates whether the customer left the service or stayed  

---

# 🤖 Machine Learning Models Used

## 🔹 Linear Regression

Used for:
- Predicting customer monthly charges

### Independent Variable
```python
tenure
```

### Dependent Variable
```python
MonthlyCharges
```

---

## 🔹 Logistic Regression

Used for:
- Predicting customer churn

### Features Used
```python
MonthlyCharges
tenure
```

---

# 📊 Project Workflow

```text
Data Collection
       ↓
Data Cleaning
       ↓
Exploratory Data Analysis
       ↓
Feature Selection
       ↓
Model Training
       ↓
Prediction
       ↓
Performance Evaluation
```

---

# 📈 Evaluation Metrics

The following evaluation metrics were used to assess model performance:

✅ Accuracy Score  
✅ Confusion Matrix  
✅ Mean Squared Error (MSE)  
✅ Root Mean Squared Error (RMSE)

---

# 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── customer_churn_prediction.py
├── customer_churn.csv
├── requirements.txt
└── README.md
```

---

# ⚙️ How to Run the Project

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/dishakataria15/Customer-Churn-Prediction.git
```

---

## 2️⃣ Install Required Dependencies

```bash
pip install -r requirements.txt
```

---

## 3️⃣ Open the Notebook

Run:

```text
Customer_Churn_Prediction.ipynb
```

using:
- Jupyter Notebook
- VS Code
- Google Colab

---

# 📌 Key Highlights

✨ Performed customer churn analysis using Machine Learning  
✨ Applied data preprocessing and cleaning techniques  
✨ Built regression and classification models  
✨ Evaluated model performance using multiple metrics  
✨ Created visualizations for better data understanding  

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Regression techniques
- Classification models
- Model evaluation metrics
- Data visualization
- Machine Learning workflow

---

# 🔮 Future Improvements

🚀 Implement advanced models such as Random Forest and XGBoost  
🚀 Perform hyperparameter tuning  
🚀 Deploy the project using Flask or Streamlit  
🚀 Build an interactive dashboard for visualization  

---

# 👩‍💻 About Me

## Disha Kataria

🎓 B.Tech CSE Student  
💡 Aspiring Machine Learning and Data Science Enthusiast  
📚 Currently learning DSA, AI, and Data Science  
🚀 Preparing for software engineering and data science internships  

---

# ⭐ Acknowledgement

Thank you for visiting this project repository.  
Feedback and suggestions are always appreciated.

---

# 📜 License

This project is created for educational and learning purposes.
