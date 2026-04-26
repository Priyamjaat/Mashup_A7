# Mashup_A7
# 📊 TOPSIS-Based Model Selection (Assignment)

This project implements the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method using Python and a Jupyter Notebook (Google Colab compatible).

🔗 GitHub Link: https://github.com/Priyamjaat/Topsis_For_Pre

---

## 🎯 Objective
To rank alternatives (e.g., machine learning models) using multiple criteria and select the best one using the TOPSIS method.

---

## 📂 Files Included
```
├── topsis_model_selection.ipynb   # Main Colab notebook (solution)
├── topsis.py                     # Python implementation
├── data.csv                      # Input dataset
└── README.md                     # Documentation
```

---

## 🧠 Methodology (Detailed Explanation)

### Step 1: Decision Matrix
- Data is taken in CSV format  
- Rows → Alternatives (Models)  
- Columns → Criteria (Accuracy, Time, Error, etc.)

---

### Step 2: Normalization
To remove scale differences:

\[
r_{ij} = \frac{x_{ij}}{\sqrt{\sum x_{ij}^2}}
\]

---

### Step 3: Weighted Normalization
Each criterion is multiplied by its weight:

\[
v_{ij} = w_j \cdot r_{ij}
\]

---

### Step 4: Ideal Best & Worst
- **Ideal Best (A⁺)**  
  - Max for beneficial criteria (+)  
  - Min for cost criteria (-)

- **Ideal Worst (A⁻)**  
  - Opposite of ideal best  

---

### Step 5: Distance Calculation
Distance from ideal best:

\[
S_i^+ = \sqrt{\sum (v_{ij} - A_j^+)^2}
\]

Distance from ideal worst:

\[
S_i^- = \sqrt{\sum (v_{ij} - A_j^-)^2}
\]

---

### Step 6: TOPSIS Score
\[
C_i = \frac{S_i^-}{S_i^+ + S_i^-}
\]

---

### Step 7: Ranking
- Higher score → Better alternative  
- Rank assigned in descending order  

---

## ▶️ How to Run

### Option 1: Google Colab (Recommended)
1. Open `topsis_model_selection.ipynb` in Colab  
2. Upload `data.csv`  
3. Run all cells  

---

### Option 2: Python Script
```bash
python topsis.py data.csv "1,1,1,1" "+,+,-,+" result.csv
```

---

## 📥 Input Format
- CSV file with ≥ 3 columns  
- First column → Non-numeric (names)  
- Remaining columns → Numeric  

### Example:
```
Model,Accuracy,Precision,Time,Error
A,0.91,0.89,120,0.09
B,0.88,0.85,100,0.12
C,0.93,0.90,140,0.07
```

---

## ⚖️ Parameters

### Weights
- Example: `"1,2,1,1"`

### Impacts
- `+` → Beneficial  
- `-` → Cost  
- Example: `"+,+,-,-"`

---

## 📊 Result Table

| Model | Topsis Score | Rank |
|------|-------------|------|
| A    | 0.65        | 2    |
| B    | 0.52        | 3    |
| C    | 0.78        | 1    |

👉 **Best Model: C**

---

## 📈 Result Graph

A graph is plotted in the notebook showing:

- X-axis → Models  
- Y-axis → TOPSIS Score  

### Interpretation:
- Higher bar = Better model  
- Model C has highest score → Best choice  

---

## 📊 Observations
- Higher accuracy & lower error improve ranking  
- Weights strongly influence results  
- TOPSIS balances multiple criteria effectively  

---

## ❌ Error Handling
- Invalid file  
- Non-numeric data  
- Wrong weights/impacts  
- Invalid symbols  

---

## 💡 Applications
- Machine learning model selection  
- Product comparison  
- Decision-making systems  

---

## 🛠️ Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  

---

## 👨‍💻 Author
**Priyam Chaudhary**

---

