# Advanced Data Mining for Data-Driven Insights and Predictive Modeling

### Deliverable 1: Data Collection, Cleaning, and Exploration

**Dataset:** Brain Tumor Feature Dataset  
**Author:** Mariam  
**Course:** MSCS 634 – Advanced Data Mining

---

## Project Overview

This project applies data mining techniques to extract patterns, relationships, and insights from medical imaging data. The primary objective of this deliverable is to **collect, clean, and explore** a dataset containing first-order and second-order features extracted from MRI brain scans. These features help distinguish between tumor and non-tumor images.

The dataset, **Brain Tumor Feature Dataset**, consists of **3,762 records and 15 columns**. Each record corresponds to an image sample with numerical features such as Mean, Variance, Standard Deviation, Skewness, Kurtosis, Contrast, Energy, Entropy, ASM, Homogeneity, Dissimilarity, Correlation, and Coarseness. The **Class** column serves as the target variable, with `1` representing tumor presence and `0` for non-tumor images.

This deliverable establishes a solid foundation for future stages, including feature engineering, regression modeling, classification, and clustering.

---

## Dataset Summary and Key Insights

The dataset contains both **first-order statistical features** (e.g., Mean, Variance, Skewness, Kurtosis) and **texture-based second-order features** (e.g., Contrast, Energy, Homogeneity, ASM, Correlation). These features capture the intensity distribution and textural complexity of MRI images.

Key insights from exploratory data analysis (EDA) include:

1. Tumor images generally have **higher Variance and Dissimilarity**, indicating more irregular intensity patterns than non-tumor images.
2. Features like **Energy, ASM, and Homogeneity** are strongly correlated, reflecting overlapping textural characteristics.
3. **Entropy** and **Contrast** show significant variability, offering strong discriminatory potential for classification.
4. No missing values or duplicates were found. Outlier detection using the **Interquartile Range (IQR)** revealed extreme values, especially in Contrast and Kurtosis.
5. Visualizations such as histograms, boxplots, and heatmaps helped reveal feature distributions, relationships, and outlier presence.

---

## Data Cleaning and Exploration Steps

The dataset underwent systematic cleaning and exploration:

- **Loading and Inspection:** Loaded into a Pandas DataFrame; structure, data types, and non-null counts verified with `.info()` and `.describe()`.
- **Missing Values:** None found; no imputation required.
- **Duplicate Removal:** Checked and confirmed that no duplicates existed.
- **Outlier Detection/Removal:** Outliers identified and removed using the IQR method to enhance model reliability.
- **EDA:** Histograms, boxplots, and correlation heatmaps were used to analyze patterns, relationships, and feature variability.
- **Data Export:** Cleaned dataset saved as `Brain_Tumor_Cleaned.csv` for future feature engineering and modeling.

---

## Challenges and Solutions

- **Feature Scale Variability:** Feature values ranged from near-zero (e.g., Coarseness) to large magnitudes (e.g., Contrast, Kurtosis), which could bias models. This will be addressed using **Min-Max Normalization** or **Z-Score Standardization** in subsequent phases.
- **Outliers:** Numerous extreme values could skew analyses. The **IQR method** allowed systematic detection and removal without compromising dataset integrity.
- **Interpreting Correlations:** Careful visual analysis, supported by heatmaps, ensured proper interpretation of feature relationships.

---

## Conclusion

The Brain Tumor Feature Dataset has been thoroughly cleaned, explored, and prepared for advanced analytics. Insights from this deliverable provide a robust foundation for predictive modeling, including classification, clustering, and association analysis. The cleaned and structured dataset will enable reliable, data-driven insights for early tumor detection and medical image interpretation.
