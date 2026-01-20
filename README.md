# TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)

This project implements the **TOPSIS** multi-criteria decision-making technique to rank alternatives when multiple (and sometimes conflicting) criteria are involved.

This assignment has been implemented in three parts:
-  **Command-line tool** (Part-I)  
-  **Python package uploaded on PyPI** (Part-II)  
-  **Flask web service** that emails the output file (Part-III)  

---

## 1. Methodology

TOPSIS ranks alternatives based on their distance from an **ideal best** solution and an **ideal worst** solution.

### Workflow

Input CSV File  
↓  
Input Validation  
↓  
Normalization of Decision Matrix  
↓  
Weighted Normalization  
↓  
Ideal Best & Ideal Worst Identification  
↓  
Distance Calculation  
↓  
TOPSIS Score Computation  
↓  
Final Ranking of Alternatives  

---

### Explanation of Steps

 **Input Validation**
- Verifies that the input file exists  
- Ensures all criteria columns contain numeric values  
- Validates the format of weights and impacts  

 **Normalization**
- Eliminates scale differences among criteria values  
- Ensures fair comparison between criteria  

 **Applying Weights**
- Assigns the importance level to each criterion using user-defined weights  

 **Ideal Solutions**
- For **positive impact (+)** criteria: higher values are preferred  
- For **negative impact (-)** criteria: lower values are preferred  

 **Distance Calculation**
- Computes Euclidean distance from both ideal best and ideal worst values  

 **Scoring & Ranking**
- A higher TOPSIS score indicates a better alternative  
- Final ranking is assigned based on TOPSIS score  

---

## 2. Description

- **Input Type:** CSV File  
- **Decision Criteria:** Multiple numerical columns  
- **Weights:** User-defined (comma-separated)  
- **Impacts:** `+` or `-` for each criterion  
- **Output:** Ranked alternatives based on TOPSIS score  

---

## 3. Input / Output Format

###  Input File Format (Example)

| Fund Name | P1   | P2   | P3  | P4   |
|----------|------|------|-----|------|
| M1       | 0.67 | 0.45 | 6.5 | 12.56 |
| M2       | 0.60 | 0.38 | 6.3 | 14.47 |
| M3       | 0.82 | 0.67 | 3.8 | 17.10 |

---

###  Output File Format (Example)

| Fund Name | P1   | P2   | P3  | P4   | TOPSIS Score | Rank |
|----------|------|------|-----|------|-------------|------|
| M3       | 0.82 | 0.67 | 3.8 | 17.10 | 1.0000 | 1 |
| M5       | 0.68 | 0.55 | 5.2 | 15.25 | 0.5415 | 2 |
| M4       | 0.75 | 0.50 | 4.5 | 13.80 | 0.4711 | 3 |

---

## 4. Result Analysis

- Alternatives with a higher TOPSIS score receive a better rank.  
- TOPSIS effectively handles both benefit (`+`) and cost (`-`) type criteria.  
- The final ranking helps decision-makers select the most suitable option.  

---

#  PART-I (Command Line Program)

### Run Command

python topsis.py <InputDataFile> <Weights> <Impacts> <OutputResultFileName>


# PART-II (PyPI Package)
PyPI Package Name

Topsis-Dhruv-102303116

Install from PyPI
pip install Topsis-Dhruv-102303116

Run using CLI command
topsis data.csv "1,1,1,2" "+,+,-,+" output.csv

PyPI Link

https://pypi.org/project/Topsis-Dhruv-102303116

 # PART-III (Web Service)

This project also includes a web service where the user can:

Upload the input CSV file

Provide weights and impacts

Enter an email ID

Receive the output file via email

Run Flask Server
python app.py


Then open the following URL in the browser:

http://127.0.0.1:5000/

5. Screenshot of Web Interface
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b3869a12-18b9-4528-a49e-77bb82f2fef6" />

