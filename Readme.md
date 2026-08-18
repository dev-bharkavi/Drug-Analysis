## Drug-Analysis
Drug Consumption analysis is used to understand how much alcoholics are in a group or a city. So it is more generally a survey.

## Requirements
### Language:- PYTHON
### IDE:- JUPYTER NOTEBOOK

## To Draw Decision Tree:
### Language:- R
### IDE:- RStudio

## import required modules

# Drug Consumption Analysis

## Overview

Drug Consumption Analysis is a machine learning and exploratory data analysis project that investigates patterns of drug use based on demographic characteristics, personality traits, impulsiveness, and sensation-seeking behavior.

The project uses the Drug Consumption Dataset and applies data preprocessing, visualization, feature engineering, and predictive modeling techniques to identify factors associated with drug consumption.

## Project Objectives

* Analyze relationships between personality traits and drug consumption.
* Explore demographic influences such as age, gender, education, country, and ethnicity.
* Visualize correlations and distributions within the dataset.
* Build machine learning models to predict drug usage.
* Evaluate model performance using standard classification metrics.

---

## Dataset

The dataset contains:

* Demographic information

  * Age
  * Gender
  * Education
  * Country
  * Ethnicity

* Personality measures

  * Neuroticism (Nscore)
  * Extraversion (Escore)
  * Openness (Oscore)
  * Agreeableness (Ascore)
  * Conscientiousness (Cscore)

* Behavioral traits

  * Impulsiveness
  * Sensation Seeking (SS)

* Drug consumption records for multiple substances including:

  * Alcohol
  * Cannabis
  * Cocaine
  * Crack
  * Ecstasy
  * Heroin
  * Amphetamines
  * Benzodiazepines
  * Ketamine
  * LSD
  * Methamphetamine
  * And others

### Original Drug Usage Labels

| Label | Meaning                |
| ----- | ---------------------- |
| CL0   | Never Used             |
| CL1   | Used Over a Decade Ago |
| CL2   | Used in Last Decade    |
| CL3   | Used in Last Year      |
| CL4   | Used in Last Month     |
| CL5   | Used in Last Week      |
| CL6   | Used in Last Day       |

---

## Project Structure

```text
Drug-Analysis/
│
├── finial_project.ipynb        # Main analysis notebook
├── drug_consumption.data       # Original dataset
├── drug_consumption.csv        # Dataset in CSV format
├── dataframe_final_3.csv       # Cleaned and processed dataset
├── poly_2df.csv                # Additional transformed dataset
├── Readme.md                   # Project documentation
│
└── outputs/
    ├── visualizations
    ├── correlation analysis
    └── model evaluation results
```

---

## Data Preprocessing

The dataset undergoes several preprocessing steps:

* Removal of unnecessary columns.
* Conversion of categorical values into machine-learning-friendly formats.
* Creation of binary target variables.
* Handling of demographic features through binning and encoding.
* Feature selection and transformation.

### Target Variable

A new variable called **Drug_Use** is created:

* **1 (Used)** → Individual used Amphetamines, Benzodiazepines, Cocaine, Crack, Ecstasy, or Heroin within the last decade.
* **0 (Clean)** → Otherwise.

Additional transformations:

* Alcohol and Cannabis usage converted to binary indicators.
* Gender encoded as:

  * 1 = Male
  * 0 = Female
* Age and Education grouped into categories and dummy encoded.

---

## Exploratory Data Analysis

The project includes:

### Distribution Analysis

* Personality trait distributions
* Drug usage distributions
* Demographic analysis

### Correlation Analysis

A correlation heatmap is generated to identify relationships among:

* Personality traits
* Demographics
* Drug consumption variables

### Visualization Tools

* Matplotlib
* Seaborn

Examples include:

* Count plots
* Histograms
* Distribution plots
* Correlation heatmaps
* Confusion matrices

---

## Machine Learning Models

The project uses supervised machine learning techniques to predict drug consumption behavior.

### Workflow

1. Feature Selection
2. Train-Test Split
3. Model Training
4. Prediction
5. Evaluation

### Evaluation Metrics

* Accuracy Score
* Precision Score
* F1 Score
* Confusion Matrix
* Classification Report

Implemented using:

```python
scikit-learn
```

---

## Technologies Used

| Category             | Tools               |
| -------------------- | ------------------- |
| Programming Language | Python              |
| Notebook Environment | Jupyter Notebook    |
| Data Analysis        | Pandas, NumPy       |
| Visualization        | Matplotlib, Seaborn |
| Machine Learning     | Scikit-learn        |

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Drug-Analysis.git
cd Drug-Analysis
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the Notebook

```bash
jupyter notebook
```

Open:

```text
finial_project.ipynb
```

and run all cells.

---

## Results

The trained models are evaluated using multiple classification metrics to measure their effectiveness in predicting drug usage patterns. Results can be viewed directly within the notebook along with visual performance analysis.