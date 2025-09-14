# OIBSIP_DataScience_taskno3
Oasis Infobyte Internship Tasks-Spam Email Detection

## 📌 Objective  
The goal of this project is to build a machine learning model that can detect whether an email is **Spam** or **Not Spam (Ham)** using natural language processing (NLP) techniques.  

---

## 📂 Dataset  
- **Source:** Spam/Ham Email dataset (CSV file).  
- **Features:**  
  - `text` → The content of the email/message.  
- **Target:**  
  - `label` → Spam / Ham (Not Spam).  

---

## 🛠️ Project Workflow  
1. **Data Loading & Cleaning**  
   - Loaded dataset using pandas.  
   - Checked for missing values and duplicates.  
   - Converted labels into numeric form (Spam → 1, Ham → 0).  

2. **Text Preprocessing (NLP)**  
   - Lowercased all text.  
   - Removed stopwords, punctuation, and special characters.  
   - Applied tokenization.  
   - Converted text to numerical form using **TF-IDF Vectorization**.  

3. **Model Building**  
   - Trained multiple classification models:  
     - Naive Bayes  
     - Logistic Regression  
     - Support Vector Machine (SVM)  
   - Compared performance on validation set.  

4. **Evaluation**  
   - Metrics used:  
     - Accuracy  
     - Precision  
     - Recall  
     - F1-Score  
   - Plotted confusion matrix for model performance.  

5. **Model Saving & Deployment**  
   - Saved best-performing model using `joblib`.  
   - Tested sample email predictions.  

---

## ⚙️ Tools & Libraries  
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  
- NLTK (for text preprocessing)  
- Joblib  
- Jupyter Notebook  

---

## 📊 Results  
- Best model achieved accuracy of ~97–99%.  
- Naive Bayes & Logistic Regression performed very well on text classification.  
- Strong separation between spam and non-spam emails observed.  

---

## 🚀 How to Run  
1. Clone this repository:  
   ```bash
   git clone https://github.com/radhikagrover011/OIBSIP_DataScience_taskno3.git
   cd OIBSIP_DataScience_taskno3
