# Breast-Cancer-Classification

## Problem Statement
- This is a dataset contianing information about breast cancer paitents, and whether their tumors were diagnosed as malignant or benign. 

- The purpose of the analysis is to predict whether the breast cancer is malignant or benign. 

NOTE: May need to rephrase the problem statement. 

## Data Dictionary
Include a data dictionary to explain the meaning of each variable or field in the dataset. You can also link to an external data dictionary.

| Column Name | Description |
|-------------|-------------|
| radius_mean            | Average radius of the tumor.        |
| texture_mean           | Variation in pixel intensity.       |
| perimeter_mean         | Average perimeter length.           |
| area_mean              | Average area of nuclei.             |
| smoothness_mean        | Smoothness of nuclear boundaries.   |
| compactness_mean       | Compactness score.                  |
| concavity_mean         | Average concavity.                  |
| concave points_mean    | Average number of concave points.   |
| symmetry_mean          | Symmetry measure.                   |
| fractal_dimension_mean | Fractal dimension of the perimeter. |
| radius_se            | Standard error of radius.            |
| texture_se           | Standard error of texture.           |
| perimeter_se         | Standard error of perimeter.         |
| area_se              | Standard error of area.              |
| smoothness_se        | Standard error of smoothness.        |
| compactness_se       | Standard error of compactness.       |
| concavity_se         | Standard error of concavity.         |
| concave points_se    | Standard error of concave points.    |
| symmetry_se          | Standard error of symmetry.          |
| fractal_dimension_se | Standard error of fractal dimension. |
| radius_worst            | Worst (largest) radius value. |
| texture_worst           | Worst texture value.          |
| perimeter_worst         | Worst perimeter value.        |
| area_worst              | Worst area value.             |
| smoothness_worst        | Worst smoothness value.       |
| compactness_worst       | Worst compactness value.      |
| concavity_worst         | Worst concavity value.        |
| concave points_worst    | Worst concave points value.   |
| symmetry_worst          | Worst symmetry measure.       |
| fractal_dimension_worst | Worst fractal dimension.      |



## Executive Summary

### Data Cleaning Steps
I removed a column, `Unnamed: 32` from the dataset, as it contained no information (full of NaN values). 

### Key Visualizations
Include key visualizations that highlight important aspects of the data. Use graphs, charts, or any other visual representation to make your points.

#### Visualization 1: [Benign vs Malignant]
In our data, 62.7% of the data are of benign cases, while the remaining 37.3% are malignant cases. 

![pie chart](./images/piechart.png)

#### Visualization 2: [Mean Feature Column Distributions by Diagnosis]
The below plots show KDE plots of the distribution for each of the "mean" features (radius_mean, perimeter_mean, etc.) and group them by diagnosis, where:

Green = Benign

Red = Malignant

![Visualization 2](./images/mean_column_info.png)

## Conclusions/Recommendations
I trained 3 models on the information provided, Logistic Regression, Random Forest, and K Nearest Neighbors (KNN). The results are below. 

| Model | Accuracy |
| ----- | -------- | 
| Logistic Regression | 0.94 | 
| Random Forest | 0.95 | 
| KNN | 0.97 | 

More results are available [here](./classification.ipynb#Best-of-Models)
in the "Best of Models" section. 

The KNN model performed the best out of the 3, correctly predicting the diagnosis 97% of the time. 

