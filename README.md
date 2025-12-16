# Advanced Statistical Methods in R: From Theory to Implementation

This repository contains a portfolio of projects developed for the Master's level course "Computational Statistics and Stochastic Optimization" at the National Technical University of Athens (NTUA). It serves as a practical, in-depth exploration of fundamental statistical methods, with each algorithm implemented **from scratch in R**. The primary focus is on bridging the gap between statistical theory and practical, efficient code.

---

## 🚀 Project Highlights & Implementations

This work is structured around four key exercises, each tackling a different area of computational statistics and demonstrating specific outcomes.

### 1. Non-Parametric Regression & Model Validation
-   **Nadaraya-Watson Estimator:** Implemented the kernel regression algorithm from scratch to model non-linear relationships in data.
-   **Leave-One-Out Cross-Validation (LOOCV):** Developed two versions of LOOCV to select the optimal bandwidth: a standard loop-based approach and a **highly efficient vectorized implementation**, showcasing a deep understanding of computational performance.

### 2. Resampling and Stochastic Simulation
-   **Bootstrap Methods:**
    -   Implemented **Non-Parametric Bootstrap** to approximate a sampling distribution, while also analyzing its critical limitations for extreme value statistics like `min(X)`.
    -   Implemented **Parametric Bootstrap** as a superior alternative in this specific context.
-   **Squeezed Rejection Sampling:** Built an efficient simulation engine to generate samples from a standard Normal distribution, avoiding direct calculation of the target PDF in over 75% of accepted cases.
-   **Importance Sampling:** Achieved an **~87% reduction in standard error** for a Monte Carlo integral estimation compared to the classic approach, demonstrating a powerful variance reduction technique.

### 3. Parameter Estimation with Latent Variables
-   **Expectation-Maximization (EM) Algorithm:** Implemented the EM algorithm from the ground up to estimate the mixing probability (`p`) in a mixture of two exponential distributions, visualizing its rapid convergence in just 45 iterations.

### 4. Advanced Model & Variable Selection
-   **Exhaustive Search (Best Subset Selection):** Performed a full search over all 8,192 (2¹³) possible models on the "Boston Housing" dataset to identify the optimal model based on the **Akaike Information Criterion (AIC)**.
-   **LASSO Regression:** Utilized `glmnet` to perform regularization and automatic variable selection, creating a more parsimonious model and comparing its trade-offs with the AIC-selected model.
-   **Residual Bootstrap:** Constructed a robust 95% confidence interval for a key regression coefficient (`rm`), enabling statistical inference without assuming normality of errors.

---

## 🛠️ Key Skills Demonstrated

-   **Algorithmic Implementation**: Translating complex statistical formulas (LOOCV, EM, Bootstrap) into functional and efficient R code from scratch.
-   **Statistical Theory**: Deep understanding of the assumptions, advantages, and limitations of each method.
-   **Model Validation & Selection**: Mastery of techniques like Cross-Validation, AIC, and LASSO for building robust models.
-   **Stochastic Simulation**: Practical application of Monte Carlo methods (Rejection & Importance Sampling) for simulation and integration.
-   **Data Visualization**: Using `ggplot2` to create insightful plots for model diagnostics, convergence analysis, and distribution visualization.

---

## ⚙️ Getting Started

### Prerequisites
-   R (version 4.0 or newer recommended)
-   RStudio (recommended)

### Dependencies
The following R packages are required. You can install them using the command below:
```R
install.packages(c("ggplot2", "glmnet", "fitdistrplus", "MASS"))
```

### Running the Code
The code is organized into scripts corresponding to the exercises described above. Each script is self-contained and can be run independently to reproduce the results.

---

## 💻 Technology Stack

-   **Language**: R
-   **Core Packages**: `ggplot2`, `glmnet`, `fitdistrplus`, `MASS`
