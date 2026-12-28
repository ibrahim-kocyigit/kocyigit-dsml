# Kocyigit-DSML 🤖

### A structured study repository for Data Science and Machine Learning - from mathematical foundations to MLOps concepts.

This repository is the result of a year-long, self-directed curriculum consolidating curated Data Science and Machine Learning resources into a single, structured knowledge base. It is organized into **five pillars** that cover the full spectrum - from the math that powers the algorithms to the basics of deploying and monitoring models.

The repository contains detailed lecture notes, Jupyter Notebooks, from-scratch Python implementations of core algorithms, hands-on labs, and reusable project templates.

## Why This Repository Exists

1. **Study notes for anyone who wants to learn.** The notes start from high school math and build up to statistical modeling and machine learning.
2. **Proof of what I know under the hood.** I learned the math so that I could understand what happens inside the statistical models I use. I then wrote classical machine learning models from scratch, using only NumPy.

Today I build my portfolio project with Claude Code. The knowledge in this repository is what lets me question, check, and defend every line of that code.

**Where to look first:**

| To see | Go to |
| :--- | :--- |
| The math behind the models | [Linear Algebra](./01_math/02_linear_algebra_for_ml_and_ds/), [Calculus](./01_math/03_calculus_for_ml_and_ds/), [Probability & Statistics](./01_math/04_probability_and_statistics_for_ml_and_ds/) |
| Statistical models and how to interpret them | [Fitting Statistical Models to Data](./03_specializations/01_fitting_statistical_models_to_data_with_python/) |
| Regression models from scratch | [Linear and logistic regression](./03_specializations/02_machine_learning_with_python/02_linear_and_logistic_regression/) |
| Trees, ensembles, SVM, KNN, and Naive Bayes from scratch | [Non-linear and ensemble models](./03_specializations/02_machine_learning_with_python/03_non-linear_and_ensemble_models/) |
| K-means, DBSCAN, and PCA from scratch | [Unsupervised learning](./03_specializations/02_machine_learning_with_python/04_building_unsupervised_learning_models/) |

The from-scratch files end in `_implementation.py`.

## The Five Pillars

| Pillar | What It Covers |
| :--- | :--- |
| **[Math](./01_math/)** | High School Math, Linear Algebra, Calculus, Probability & Statistics - the mathematical foundations of DS and ML. |
| **[Toolkit](./02_toolkit/)** | Python for Data Science, NumPy, Pandas, Matplotlib, Seaborn - the hands-on libraries for data work. |
| **[Specializations](./03_specializations/)** | Statistical Modeling, Machine Learning (classical) - from inference to prediction. |
| **[MLOps](./04_mlops/)** | Study notes and worked examples on model persistence, FastAPI, Docker, cloud deployment, Streamlit dashboards, and monitoring concepts. |
| **[Methodology](./05_methodology/)** | A 10-stage project lifecycle framework based on the Foundational Methodology for Data Science by **John B. Rollins**. |

## Table of Contents

### 1. Math
1. [High School Math](./01_math/01_high_school_math/)
2. [Linear Algebra](./01_math/02_linear_algebra_for_ml_and_ds/)
3. [Calculus](./01_math/03_calculus_for_ml_and_ds/)
4. [Probability & Statistics](./01_math/04_probability_and_statistics_for_ml_and_ds/)

### 2. Toolkit
1. [Python for Data Science](./02_toolkit/01_python_for_data_science/)
2. [NumPy Fundamentals](./02_toolkit/02_numpy_fundamentals/)
3. [Pandas Fundamentals](./02_toolkit/03_pandas_fundamentals/)
4. [Matplotlib Fundamentals](./02_toolkit/04_matplotlib_fundamentals/)
5. [Seaborn Fundamentals](./02_toolkit/05_seaborn_fundamentals/)

### 3. Specializations
1. [Fitting Statistical Models to Data with Python](./03_specializations/01_fitting_statistical_models_to_data_with_python/)
2. [Machine Learning with Python](./03_specializations/02_machine_learning_with_python/)

### 4. MLOps
1. [Model Persistence](./04_mlops/01_model_persistence/) 
2. [API Development](./04_mlops/02_api_development/) 
3. [Containerization](./04_mlops/03_containerization/) 
4. [Cloud Deployment](./04_mlops/04_cloud_deployment/) 
5. [Interactive Dashboards](./04_mlops/05_interactive_dashboards/) 
6. [Monitoring & Maintenance](./04_mlops/06_monitoring_and_maintenance/) 

### 5. Methodology
1. [Business Understanding](./05_methodology/01_business_understanding.md) 
2. [Analytic Approach](./05_methodology/02_analytic_approach.md)
3. [Data Requirements](./05_methodology/03_data_requirements.md)
4. [Data Collection](./05_methodology/04_data_collection.md)
5. [Data Understanding](./05_methodology/05_data_understanding.md)
6. [Data Preparation](./05_methodology/06_data_preparation.md)
7. [Modeling](./05_methodology/07_modeling.md)
8. [Evaluation](./05_methodology/08_evaluation.md)
9. [Deployment](./05_methodology/09_deployment.md)
10. [Feedback](./05_methodology/10_feedback.md)

## Highlights

- 📐 **From-scratch implementations** of core ML algorithms (AdaBoost, PCA, KNN, Naive Bayes, and more) in pure NumPy - theory notes paired with code.
- 🧪 **Hands-on ML labs** using scikit-learn and other industry libraries to explore real-world implementations of models including Logistic Regression, Decision Trees, SVMs, KNN, Random Forests, XGBoost, and clustering algorithms.
- 🚀 **MLOps walkthrough**: one Iris model followed through persistence, a FastAPI example, Docker, and a Streamlit dashboard, with notes on cloud deployment and monitoring.
- 📘 **10-stage project methodology**: study notes with templates, checklists, and decision frameworks for each stage.
- 📄 **Cheat sheets** included — quick-reference PDFs for the Math topics and Machine Learning.

## Running the Notebooks

The notes and notebooks can be read directly on GitHub. This is a study source, not an installable project, so it does not maintain a pinned environment. To run a notebook yourself, install the libraries it imports:

```bash
git clone https://github.com/ibrahim-kocyigit/kocyigit-dsml.git
cd kocyigit-dsml
pip install jupyter numpy pandas matplotlib seaborn scikit-learn statsmodels
```

These libraries cover most notebooks. A few labs need extra packages, which are listed in their import cells.

## License

This project is licensed under the [MIT License](./LICENSE).

