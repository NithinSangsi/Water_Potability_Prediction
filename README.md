# 🌊💧 Water Potability Prediction 🌊💧

This project focuses on predicting the **potability of water** (whether water is safe for human consumption) using various chemical features.  
The analysis and model building are implemented in a **Jupyter Notebook**.

---

## 📌 Project Overview
Access to safe drinking water is crucial for health and well-being. This project leverages machine learning techniques to analyze different water quality features and predict whether the water is **potable (1)** or **not potable (0)**.  

The notebook walks through:
- Data preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature engineering  
- Model training & evaluation  

---

## 📊 Dataset
The dataset used for this project contains the following water quality attributes:
- **pH** – measure of acidity/alkalinity  
- **Hardness** – capacity to precipitate soap in mg/L  
- **Solids** – total dissolved solids in ppm  
- **Chloramines** – disinfectant in mg/L  
- **Sulfate** – amount of sulfate in mg/L  
- **Conductivity** – electrical conductivity in μS/cm  
- **Organic Carbon** – measure of organic matter in mg/L  
- **Trihalomethanes** – disinfectant byproducts in μg/L  
- **Turbidity** – measure of clarity in NTU  
- **Potability** – target variable (1 = safe, 0 = unsafe)  

⚠️ **Note:** The dataset files (`.csv`) are included in this repository. 
    I Have put both csv files the one before the model is built and after the model is built for the evaluation of the model.
---

## ⚡ Requirements
Make sure you have the following installed:

- Python 3.8+
- Jupyter Notebook / Jupyter Lab
- Required Python libraries:
  ```bash
  pip install numpy pandas matplotlib seaborn scikit-learn

## 🛠 Steps to Run the Notebook
  
  Clone this repository:

      git clone https://github.com/NithinSangsi/water-potability-prediction.git
      cd water-potability-prediction


  ### You can get the dataset from the same repo itself.

  ### Launch Jupyter Notebook:

      jupyter notebook
      Open Water_potability_model.ipynb.

### Run the cells sequentially to:

      Perform EDA
      Train the models
      View performance metrics

## 📈 Expected Results

    Visualizations of feature distributions and correlations
    Data cleaning & preprocessing steps
    Machine learning models predicting water potability
    Evaluation metrics like accuracy, precision, recall, and F1-score

## 📌 Future Work

  Try deep learning models for improved accuracy
  Deploy the model as a web app
  Automate data cleaning & retraining pipeline

## 🤝 Contributing

    Feel free to fork this repo, open issues, and submit pull requests to enhance the project.
    
