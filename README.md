# PRODIGY_DS_03
## Customer Purchase Prediction using Decision Tree Classifier

### 📌 Overview
This project is developed as part of the **Prodigy InfoTech Data Science Internship (Task 03)**.

The goal of this project is to build a **Decision Tree Classification Model** to predict whether a customer is likely to make a purchase based on customer banking attributes such as account balance and activity status.

A custom target variable (`PurchaseLabel`) is created using customer balance and membership activity information, and a Decision Tree model is trained to classify customers into purchase and non-purchase categories.

---

## 📂 Dataset

**Dataset:** Customer Churn Records

The dataset contains customer banking information including:

- Customer ID
- Credit Score
- Age
- Tenure
- Balance
- Number of Products
- Active Membership Status
- Estimated Salary
- And other customer-related attributes

---

## 🛠 Technologies Used

- Python
- Pandas
- Scikit-learn
- Graphviz
- Decision Tree Classifier

---

## 📊 Project Workflow

### 1. Data Loading
The dataset is loaded using Pandas.

```python
df = pd.read_csv('Customer-Churn-Records.csv')
```

### 2. Data Preprocessing

Unnecessary columns are removed:

```python
RowNumber
Surname
Geography
Gender
Card Type
```

The dataset is checked for:

- Duplicate values
- Missing values
- Dataset dimensions

---

### 3. Creating Target Variable

A custom target column named **PurchaseLabel** is generated.

Conditions:

- Customer Balance > Average Balance
- Customer IsActiveMember > Average Active Member Value

If both conditions are satisfied:

```text
PurchaseLabel = 1
```

Otherwise:

```text
PurchaseLabel = 0
```

---

### 4. Train-Test Split

The data is divided into:

- Training Data: 65%
- Testing Data: 35%

```python
train_test_split(
    x,
    y,
    test_size=0.35,
    random_state=42
)
```

---

### 5. Model Training

A Decision Tree Classifier is used:

```python
DecisionTreeClassifier(random_state=42)
```

---

### 6. Model Evaluation

The model performance is evaluated using:

- Accuracy Score
- Classification Report

```python
accuracy_score()
classification_report()
```

---

### 7. Decision Tree Visualization

The trained decision tree is exported and visualized using Graphviz.

```python
export_graphviz()
```

The generated visualization is saved as:

```text
decision_tree.pdf
```

---

## 📈 Model Output

The project produces:

- Predicted purchase labels
- Accuracy score
- Precision
- Recall
- F1-score
- Decision Tree visualization

---

## 📁 Project Structure

```text
PRODIGY_DS_03/
│
├── Customer-Churn-Records.csv
├── PRODIGY_DS_03.py
├── decision_tree.pdf
├── decision_tree.png
└── README.md
```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/Ayush-Sharmaaa/PRODIGY_DS_03.git
```

### Install Dependencies

```bash
pip install pandas scikit-learn graphviz
```

### Run Project

```bash
python PRODIGY_DS_03.py
```

---

## Learning Outcomes

Through this project, I learned:

- Data preprocessing using Pandas
- Feature selection techniques
- Creating custom target variables
- Training Decision Tree models
- Model evaluation metrics
- Decision Tree visualization with Graphviz

---

## Author

**Ayush Sharma**

M.Tech in Artificial Intelligence and Machine Learning  

GitHub: https://github.com/Ayush-Sharmaaa

---

## Internship

**Prodigy InfoTech - Data Science Internship**

Task 03: Build a Decision Tree Classifier to Predict Customer Purchase Behavior.
