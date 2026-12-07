# 🌱 Smart Crop Recommendation System

A machine learning application that recommends a suitable crop based on soil nutrient values and environmental conditions. The project includes data analysis, model comparison, a trained Random Forest classifier, and a Streamlit web application.

## Project Overview

Choosing a suitable crop depends on soil nutrients and local environmental conditions. This project uses seven input features to predict one of 22 crop categories from the supplied Crop Recommendation dataset.

**Application:** Streamlit  
**Dataset:** [Crop Recommendation Dataset on Kaggle](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)  
**Deployment:** Not deployed yet

## Dataset

The dataset contains **2,200 records**, **7 input features**, and **1 target column**.

| Feature | Description |
|---|---|
| `N` | Nitrogen content in soil |
| `P` | Phosphorus content in soil |
| `K` | Potassium content in soil |
| `temperature` | Temperature in °C |
| `humidity` | Relative humidity in % |
| `ph` | Soil pH value |
| `rainfall` | Rainfall in mm |
| `label` | Target crop name |

The dataset contains 22 crop categories, with 100 records for each category. In the uploaded CSV, no missing values or duplicate rows were found.

## Project Workflow

1. Loaded the crop recommendation dataset using Pandas.
2. Explored the dataset structure, data types, statistical summary, crop counts, missing values, and duplicate records.
3. Visualized the data using a crop-count bar chart, correlation heatmap, box plot, and confusion matrix.
4. Removed duplicate and missing rows and normalized crop labels by converting them to lowercase and trimming extra spaces.
5. Separated the seven input features from the target column (`label`).
6. Split the data into training and testing sets using an 80:20 ratio, `random_state=42`, and stratified sampling.
7. Applied `StandardScaler` for models that require feature scaling.
8. Trained and compared six classification algorithms.
9. Evaluated the models using accuracy, precision, recall, F1-score, and a confusion matrix.
10. Selected the Random Forest model and saved the trained model for the Streamlit application.

## Models Compared

The notebook compares the following six machine learning algorithms:

- Random Forest
- Gaussian Naive Bayes
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Logistic Regression

## Model Results

The following values are taken from the model comparison output saved in the uploaded notebook.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 99.5% | 99.6% | 99.5% | 99.5% |
| Gaussian Naive Bayes | 99.5% | 99.6% | 99.5% | 99.5% |
| SVM | 98.4% | 98.6% | 98.4% | 98.4% |
| Decision Tree | 98.0% | 98.1% | 98.0% | 97.9% |
| KNN | 98.0% | 98.0% | 98.0% | 97.9% |
| Logistic Regression | 97.3% | 97.4% | 97.3% | 97.2% |

**Selected model: Random Forest Classifier**

Random Forest was selected as the best model by the notebook's F1-score-based comparison. Its recorded test accuracy is **99.5%**, and its test macro F1-score is **0.995**.

These are results from the notebook's 80:20 test split; performance on new real-world data may differ.

## Data Visualizations

Place the four supplied chart images in an `images` folder using these filenames:

### 1. Crop Distribution

![Number of samples per crop](images/crop_distribution.png)

The chart shows 100 samples for each of the 22 crop categories, indicating a balanced dataset.

### 2. Feature Correlation Heatmap

![Correlation between features](images/correlation_heatmap.png)

The heatmap displays the pairwise correlations among the seven numerical input features.

### 3. Feature Box Plot

![Box plot of crop recommendation features](images/feature_boxplot.png)

The box plot helps examine the distributions and potential outliers in the numerical features.

### 4. Confusion Matrix

![Crop recommendation confusion matrix](images/confusion_matrix.png)

The confusion matrix compares the actual crop labels with the labels predicted by the selected model.

## Streamlit Application

The application provides a simple interface for entering soil and weather measurements and receiving a crop prediction.

### Application Features

- Enter Nitrogen, Phosphorus, and Potassium values.
- Enter soil pH.
- Enter temperature, humidity, and rainfall values.
- Generate a crop recommendation using the trained Random Forest model.
- View the model's prediction confidence when probability estimates are available.
- Reset the input values to their defaults.

## Project Structure

Arrange your GitHub repository as follows:

```text
Smart-Crop-Recommendation-System/
│
├── app.py
├── crop_model.pkl
├── crop_scaler.pkl
├── Crop Recommendation Project.ipynb
├── Crop_recommendation.csv
├── requirements.txt
├── README.md
│
└── images/
    ├── crop_distribution.png
    ├── correlation_heatmap.png
    ├── feature_boxplot.png
    └── confusion_matrix.png
```

`crop_scaler.pkl` is saved by the notebook for the model-training workflow. The current `app.py` loads and uses `crop_model.pkl` directly; it does not load the scaler.

## Installation and Run Instructions

### 1. Clone the repository

Replace the URL below with your actual GitHub repository URL.

```bash
https://github.com/Nireeksha-N-Shetty/Crop-Recommendation-System
```

### 2. Open the project folder

```bash
cd Smart-Crop-Recommendation-System
```

### 3. Create and activate a virtual environment (recommended)

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### 4. Install the required libraries

```bash
pip install -r requirements.txt
```

### 5. Run the Streamlit application

```bash
python -m streamlit run app.py
```

The application will open in your default web browser. Keep `crop_model.pkl` in the same folder as `app.py`.

## Requirements

Create a file named `requirements.txt` in the project folder with the following dependencies:

```text
streamlit
pandas
numpy
joblib
scikit-learn==1.3.0
matplotlib
seaborn
jupyter
```

The saved model was created with scikit-learn 1.3.0. Using the same scikit-learn version is recommended when loading the pickle model. Use a Python version compatible with that scikit-learn release.

## Tools and Technologies

- **Programming language:** Python
- **Data handling:** Pandas, NumPy
- **Machine learning:** Scikit-learn
- **Data visualization:** Matplotlib, Seaborn
- **Model persistence:** Joblib
- **Application:** Streamlit
- **Development environment:** Jupyter Notebook
- **Version control:** Git and GitHub

## Limitations and Future Improvements

- Add support for crop names and information in regional languages such as Kannada, Malayalam, and Hindi.
- Add fertilizer recommendations based on soil nutrient values.
- Include crop-specific cultivation guidance.
- Evaluate the model using additional data collected from different regions and seasons.
- Deploy the Streamlit application so that it can be accessed online.

**Note:** This application provides a model-based prediction from the supplied dataset. It should be used as an informational aid, not as a replacement for local agricultural expertise or soil testing.

## Author

**[Nireeksha N Shetty]**  
BCA Student  
Dr. B. B. Hegde First Grade College, Kundapura

Project developed during AI/ML Project Training at MSDC, School of IT Skills (2026).

---

🌾 **Technology for Smarter Agriculture!**

