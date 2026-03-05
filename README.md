# 📊 Basics of Sampling

This repository contains notes and worked examples on **sampling methods**, **standard error calculations**, and **applications of the Central Limit Theorem (CLT)**. It is designed as a learning resource for students and researchers in statistics.

---

## 📖 Contents

### 1. Sampling Methods
- **Systematic Sampling**  
  Select every *k-th* participant after a random start.  
  *Example:* In a mall with 1,000 customers, sample size = 100 → interval = 10. Start at 4th customer, then 14th, 24th, etc.

- **Stratified Sampling**  
  Divide population into strata (e.g., grades in a school) and sample proportionally.  
  Ensures representation across subgroups.

- **Proportional Allocation**  
  Example: 800 students → 400 junior, 250 senior, 150 advanced.  
  For sample size = 100:  
  - Junior: 50  
  - Senior: 31  
  - Advanced: 19  

- **Cluster Sampling**  
  Select entire groups (clusters) randomly, then survey all members.  
  *Advantage:* Cost-effective and time-saving.

- **Voluntary Response Sampling**  
  Participants self-select (e.g., surveys).  
  *Biases:* Nonresponse bias, self-selection bias, lack of representativeness.

---

### 2. Standard Error (SE) Calculations
Formula:  

\[
SE = \frac{\sigma}{\sqrt{n}}
\]

- Example 1: σ = 3, n = 36 → SE = 0.5  
- Example 2: σ = 200, n = 50 → SE ≈ 28.3  

**Effect of Sample Size:**  
- n = 16 → SE = 2.5  
- n = 64 → SE = 1.25  
- n = 256 → SE = 0.625  
➡ Larger samples reduce variability and improve precision.

---

### 3. Sampling Distribution
- Example: 10 sample means → {75, 78, 74, 76, 77, 75, 79, 76, 74, 77}  
- Mean = 76.1  
- Standard deviation ≈ 1.66  

---

### 4. Probability Using CLT
- Population mean (μ) = 200 g  
- σ = 50 g, n = 36  
- Sample mean > 210 g?  

Steps:  
1. SE = 8.33  
2. Z = (210 − 200) / 8.33 ≈ 1.20  
3. P(Z > 1.20) ≈ 0.115 → **11.5% chance**

---

## 🎯 Key Takeaways
- **Systematic sampling** ensures even coverage.  
- **Stratified sampling** improves representativeness.  
- **Cluster sampling** saves time and cost.  
- **Larger samples** reduce standard error, increasing reliability.  
- **Voluntary response sampling** often introduces bias.  
- **CLT** allows probability estimation for sample means.

---

## 📂 Usage
This repository can be used for:
- Study notes  
- Teaching materials  
- Practice problems in statistics courses  
- Quick reference for sampling techniques  

---

## 🧑‍💻 Contributing
Feel free to add:
- More examples of sampling methods  
- Visualizations (graphs, charts)  
- Real-world case studies  
