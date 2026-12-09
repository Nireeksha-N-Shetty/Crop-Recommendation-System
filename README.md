# 🌱 Smart Crop Recommendation System

A machine learning application that recommends a suitable crop based on soil nutrient values and environmental conditions. The project includes data analysis, model comparison, a trained Random Forest classifier, and a Streamlit web application.

**Application:** Streamlit  
**Dataset:** [Crop Recommendation Dataset – Kaggle](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)  
**Deployment:** Not deployed yet

## 📌 Project Overview

Choosing a suitable crop depends on soil nutrients and local environmental conditions. This project uses seven input features to predict one of 22 crop categories from the supplied Crop Recommendation dataset.

The application accepts soil nutrient values and environmental measurements and provides a crop recommendation using a trained machine learning model.

## 🎯 Problem Statement

Selecting a suitable crop is important for agricultural productivity. Soil nutrients and environmental conditions play an important role in determining which crops are suitable for cultivation.

This project uses machine learning classification algorithms to recommend a suitable crop based on soil nutrient values and environmental conditions.

## 📊 Dataset

The project uses the Crop Recommendation dataset from Kaggle.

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

## ⚙️ Project Workflow

1. Loaded the crop recommendation dataset using Pandas.
2. Explored the dataset structure, data types, statistical summary, crop counts, missing values, and duplicate records.
3. Visualized the data using a crop-count bar chart, correlation heatmap, box plot, and confusion matrix.
4. Verified that the dataset contains no missing values or duplicate records and normalized crop labels.
5. Separated the seven input features from the target column (`label`).
6. Split the data into training and testing sets using an 80:20 ratio, `random_state=42`, and stratified sampling.
7. Applied `StandardScaler` for models that require feature scaling.
8. Trained and compared six classification algorithms.
9. Evaluated the models using accuracy, precision, recall, F1-score, and a confusion matrix.
10. Selected the Random Forest model and saved the trained model for the Streamlit application.

## 🤖 Models Compared

The notebook compares the following six machine learning algorithms:

- Random Forest
- Gaussian Naive Bayes
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Logistic Regression

## 📈 Model Results

The following values are taken from the model comparison results provided for this project.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 99.5% | 99.6% | 99.5% | 99.5% |
| Gaussian Naive Bayes | 99.5% | 99.6% | 99.5% | 99.5% |
| SVM | 98.4% | 98.6% | 98.4% | 98.4% |
| Decision Tree | 98.0% | 98.1% | 98.0% | 97.9% |
| KNN | 98.0% | 98.0% | 98.0% | 97.9% |
| Logistic Regression | 97.3% | 97.4% | 97.3% | 97.2% |

**Selected Model: Random Forest Classifier**

Random Forest was selected for the Streamlit application based on the model evaluation results. It achieved a test accuracy of **99.5%** and a macro F1-score of **0.995**.

These results are from the notebook's 80:20 test split. Performance on new real-world data may differ.

## 📉 Data Visualizations

The project includes visualizations to understand the dataset and evaluate model performance.

### 1. Crop Distribution

![Crop Distribution](images/crop_distribution.png)

The chart shows the number of samples available for each of the 22 crop categories.

### 2. Feature Correlation Heatmap

![Feature Correlation Heatmap](images/correlation_heatmap.png)

The heatmap displays the pairwise correlations among the seven numerical input features.

### 3. Feature Box Plot

![Feature Box Plot](images/feature_boxplot.png)

The box plot helps examine the distributions and potential outliers in the numerical features.

### 4. Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

The confusion matrix compares the actual crop labels with the labels predicted by the selected model.

## 💻 Streamlit Application

The project includes a Streamlit web application that provides a simple interface for entering soil and environmental measurements and receiving a crop prediction.

### Application Features

- Enter Nitrogen, Phosphorus, and Potassium values.
- Enter soil pH.
- Enter temperature.
- Enter humidity.
- Enter rainfall.
- Generate a crop recommendation using the trained Random Forest model.
- View the model's prediction confidence when probability estimates are available.
- Reset the input values to their defaults.

### Application Screenshot

![Smart Crop Recommendation System – Streamlit Application](images/app_screenshot.png)

The screenshot shows the user interface of the crop recommendation application.

## 📁 Project Structure

The GitHub repository is organised as follows:

```text
Crop-Recommendation-System/
│
├── app/
│   ├── README.md
│   ├── app.py
│   ├── crop_model.pkl
│   └── crop_scaler.pkl
│
├── data/
│   ├── Crop_recommendation.csv
│   └── README.md
│
├── images/
│   ├── README.md
│   ├── confusion_matrix.png
│   ├── correlation_heatmap.png
│   ├── crop_distribution.png
│   ├── feature_boxplot.png
│   └── app_screenshot.png
│
├── .gitignore
├── Crop Recommendation Project.ipynb
├── README.md
└── requirements.txt
```

### Important Files

- **app/app.py:** Streamlit application.
- **app/crop_model.pkl:** Saved Random Forest model used by the application.
- **app/crop_scaler.pkl:** Saved scaler from the model-training workflow.
- **data/Crop_recommendation.csv:** Crop recommendation dataset.
- **Crop Recommendation Project.ipynb:** Jupyter Notebook containing the project implementation and model comparison.
- **images/:** Contains the project visualizations and application screenshot.
- **requirements.txt:** Contains the required Python libraries.

The current `app.py` loads and uses `crop_model.pkl` directly. It does not load the scaler.

## 🚀 Installation and Run Instructions

Follow these steps to run the project on your local computer.

### 1. Clone the repository

```bash
git clone https://github.com/Nireeksha-N-Shetty/Crop-Recommendation-System.git
```

### 2. Open the project folder

```bash
cd Crop-Recommendation-System
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install the required libraries

```bash
pip install -r requirements.txt
```

### 5. Run the Streamlit application

Run this command from the main project folder:

```bash
python -m streamlit run app/app.py
```

The application will open in your default web browser.

**Note:** Keep `app.py` and `crop_model.pkl` together inside the `app` folder.

## 📦 Requirements

The project uses the following Python libraries:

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

The saved model was created with scikit-learn 1.3.0. Using the same scikit-learn version is recommended when loading the saved model. Use a compatible Python version.

## 🛠️ Tools and Technologies

- **Programming Language:** Python
- **Data Handling:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib, Seaborn
- **Model Persistence:** Joblib
- **Application:** Streamlit
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

## 🔮 Limitations and Future Improvements

- Add support for crop names and information in regional languages such as Kannada, Malayalam, and Hindi.
- Add fertilizer recommendations based on soil nutrient values.
- Include crop-specific cultivation guidance.
- Evaluate the model using additional data collected from different regions and seasons.
- Deploy the Streamlit application so that it can be accessed online.

## ⚠️ Note

This application provides a model-based prediction from the supplied dataset. It should be used as an informational aid, not as a replacement for local agricultural expertise or soil testing.

## 👩‍💻 Author

**Nireeksha N Shetty**  
BCA Student  
Dr. B. B. Hegde First Grade College, Kundapura

Project developed during AI/ML Project Training at MSDC, School of IT Skills (2026).

---

🌾 **Technology for Smarter Agriculture!**
