# DA5401 – Assignment 2: Principal Component Analysis (PCA)

**Name:** Sudha Sarraf  
**Roll Number:** ns25z247  

---

## 📂 Folder Structure

├── DA5401_A2_PCA_Mushroom_Notebook.ipynb # Main Jupyter Notebook (answers all assignment questions)
├── mushrooms.csv # Dataset used in the notebook
├── DA5401 A2 PCA.pdf # Assignment PDF (for reference)
├── README.md # This file (submission guide)



---

## 🚀 How to Run

1. Place `mushrooms.csv` in the same folder as the notebook.  
2. Open **DA5401_A2_PCA_Mushroom_Notebook.ipynb** in Jupyter Notebook or JupyterLab.  
3. Run all cells in order (`Kernel → Restart & Run All`).  
4. Outputs (plots, accuracy, confusion matrices) will be generated automatically.  

---

## 📑 Contents of Notebook

- **Part A: Preprocessing**
  - One-hot encoding of categorical features  
  - Explanation of how dimensionality increases  
  - Standardization and its importance  

- **Part B: PCA**
  - Fitting PCA without limiting components  
  - Scree plot and cumulative variance plot  
  - Choice of optimal number of components (≥95% variance)  
  - Visualization of data in first 2–3 principal components  

- **Part C: Logistic Regression**
  - Baseline model on standardized data  
  - PCA-transformed model on reduced data  
  - Accuracy, precision, recall, F1, and confusion matrix  
  - Comparison and analysis of results  

- **Conclusion**
  - Storytelling summary of findings and trade-offs  

---

## 📝 Notes for Evaluators

- The notebook is **self-contained**: just ensure `mushrooms.csv` is in the same folder.  
- All figures (scree plot, cumulative variance, scatter plots, confusion matrices) are automatically generated.  
- The conclusion section provides a narrative summary rather than just technical results.  
- Additional files (`swiss_roll_plot.png`, `kernel_pca_plot.png`, etc.) were used only for class notes and are **not required** for this assignment.  

---

## ✅ Key Takeaways

- PCA successfully reduces the dimensionality of one-hot encoded categorical data.  
- Visualization in PCA space reveals class separation between edible and poisonous mushrooms.  
- Logistic Regression on PCA-reduced features achieves performance comparable to the baseline, showing PCA’s effectiveness in simplifying data without losing essential information.  

---

