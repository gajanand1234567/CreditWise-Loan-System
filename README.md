# CreditWise : Automating the Loan Approval Journey

###  The Problem
Traditional loan processing is a massive headache. SecureTrust Bank was handling everything manually, which led to two big issues: good people were being rejected by mistake, and risky loans were slipping through the cracks. I built **CreditWise** to solve this using a data-driven approach.

---

###  How I Built It

#### 1. Cleaning the Messy Data
Real-world data is rarely perfect. I used a `SimpleImputer` to bridge the gaps:
* **For numbers** (like Income), I filled missing spots with the **average**.
* **For categories** (like Job Type), I used the **most common** answer.

#### 2. Understanding the "Why" (EDA)
Before jumping into the math, I explored the data. I noticed a significant "Imbalance"—about **70%** of applications were approved while **30%** were rejected. I used histograms and boxplots to understand our typical applicant and to hunt down any weird outliers that could throw off the results.

#### 3. The "Secret Sauce": Feature Transformation
I realized the standard data wasn't telling the whole story. To help the model "see" the difference between a good score and a great score more clearly, I created new features by **squaring** the **Credit Score** and the **Debt-to-Income (DTI) ratio**. This small change made the math much more sensitive to risk.

---

### Finding the Best Model
In banking, **Precision** is king. We want to be absolutely sure when we say "Yes" to a loan. I tested three different approaches:

* **Logistic Regression (The Champion)** 
  After adding my new features, this became the top performer. It hit **88% Accuracy** with a fantastic balance of precision and recall. It turned out to be the smartest at picking the safe bets.
* **Naive Bayes** 
  This model was very "cautious." It had the highest **Precision (0.81)**, which is perfect if the bank wants to be extra safe and only approve the very best applicants.
* **KNN** 
  This performed okay (**78.5%**), but it struggled to keep up with the others once the data patterns became more complex.



---

### Why This Matters
* **Less Risk:** We catch more high-risk applicants before they become a financial problem.
* **Faster Answers:** Applicants don't have to wait weeks for a human to read their file; they get results in seconds.
* **Fairness:** Every decision is based on financial math, not human bias or inconsistency.

### Tech Stack
* **Python** (The backbone)
* **Scikit-Learn** (For the AI models)
* **Pandas & NumPy** (For data crunching)
* **Seaborn & Matplotlib** (To make the insights visual)

---
*Created with care to make banking a little bit smarter.*