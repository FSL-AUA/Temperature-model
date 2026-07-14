Python scripts and data of the paper: **"Machine Learning Prediction of Thermal Properties of PHB/PHBV-Based Materials: A Quantitative Structure–Property Relationship Approach Using an Integrated Polymer Database"** by Nikolaos P Sotiropoulos, Leonidas Mindrinos, Jean-David Peltier, Konstantina V Filippou, Marianna I Kotzabasaki, Nikolaos Tsigkas and Chrysanthos Maraveas, published in Polymers 18(13), 1559 (2026). https://www.mdpi.com/2073-4360/18/13/1559

This repository contains the machine learning workflow developed for predicting temperature properties of PHBV polymers.

This folder includes:

1) Original dataset (*scl-PHAs.xlsx)

2) Preprocessing notebook (*_data_preprocessing_LM.ipynb)

3) Cleaned dataset (*_data.csv) Dataset obtained after preprocessing (cleaning, filtering, unit harmonization, removing invalid samples).

4) Final training notebook (*_regression_LM.ipynb)

The models were trained and optimized using Random Forest and XGBoost regressors tailored to the available experimental data.

**Acknowledgments**

This work is based on research conducted within the framework of the Horizon Europe European Commission project ANIPH (Grant Agreement No. 101181943). The content of the paper is the sole responsibility of its authors and does not necessarily reflect the views of the European Commission.
