# 📘 Missing Values in Python — Study Notes

These are my personal, **well-organised study notes** summarising everything I learned about **Missing Values in Python** from **Kaggle** and **GeeksforGeeks**.
Since Notepad does not support images, I added **links to Kaggle pages** wherever visual graphs were needed.

The notes follow a **proper step-by-step structure** — starting from *how to find missing values*, then *understanding why they occur*, and finally *how to handle and fix them using Python*.

---

## 📌 Topics Covered

* What are missing values?
* Types of missing data

  * MCAR (Missing Completely at Random)
  * MAR (Missing At Random)
  * MNAR (Missing Not At Random)
* How to detect missing values
* Why missing values occur
* Techniques to handle missing data
* Imputation methods
* Useful Pandas functions

---

## 🧠 Summary of Concepts

### **1️⃣ Missing Completely at Random (MCAR)**

Missing values occur without any pattern or reason.
Not related to any variable.

### **2️⃣ Missing At Random (MAR)**

Missingness depends on *other columns*, not on the missing column itself.

### **3️⃣ Missing Not At Random (MNAR)**

Missingness depends on the actual missing value.
This is the hardest type to handle.

---

## 🛠️ Python Functions Used

```
df.isnull()
df.isna()
df.notnull()
df.dropna()
df.fillna()
df.interpolate()
df.isnull().sum()
```

---

## 🗂️ Organised Structure of My Notes

These notes are arranged in a logical learning flow:

1. **Finding missing values**
   Using multiple Pandas techniques

2. **Understanding why values are missing**
   MCAR, MAR, MNAR explained in simple terms

3. **Handling missing values**
   Drop, fill, interpolation, imputation

4. **References + links to visuals**
   Since Notepad doesn't support images

---

## 📚 References

(Insert your links here)

* Kaggle Tutorial: Handling Missing Data
* GeeksforGeeks: Missing Data in Pandas

---

## 📂 Why This Repo Exists

* To keep my learning organised
* Easy revision
* Track my progress in Data Analysis
* Share my understanding with others

---

## ✍️ Author

**Mahek N Patel**
Aspiring Data Analyst | Python & ML Learner
