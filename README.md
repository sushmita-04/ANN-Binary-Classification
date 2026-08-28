# 🧠 Personality Classification using ANN

## 📌 Project Overview

This project implements **Personality Classification using an Artificial Neural Network (ANN)**. The model classifies a person's personality as either **Introvert** or **Extrovert** based on text data.

Since the target contains two classes, this is a **Binary Classification** problem.

The project follows a complete machine learning workflow including data exploration, preprocessing, TF-IDF text vectorization, ANN model development, training, evaluation, visualization, and prediction on new text.

---

## 🎯 Problem Statement

The objective is to develop an ANN model that can analyze personality-related text and classify it into one of two categories:

* **Introvert**
* **Extrovert**

### Problem Type

```text
Supervised Learning
        ↓
Binary Classification
        ↓
Artificial Neural Network (ANN)
```

---

## 📊 Dataset

The dataset contains **2,000 text records** with two columns:

| Column        | Description              |
| ------------- | ------------------------ |
| `Text`        | Personality-related text |
| `Personality` | Target class             |

The dataset contains:

* **1,000 Extrovert records**
* **1,000 Introvert records**

There are no missing values or duplicate records in the processed dataset.

---

## 🔄 Project Workflow

```text
Personality Dataset
        ↓
Data Loading
        ↓
Data Exploration
        ↓
Remove Duplicates
        ↓
Handle Missing Values
        ↓
Separate Input and Target
        ↓
Encode Personality Labels
        ↓
Train-Test Split
        ↓
TF-IDF Vectorization
        ↓
ANN Model
        ↓
Model Training
        ↓
Prediction
        ↓
Model Evaluation
        ↓
External Input Prediction
```

---

## 🧹 Data Preprocessing

### 1. Remove Duplicate Records

Duplicate rows are removed from the dataset.

### 2. Handle Missing Values

Rows containing missing values in `Text` or `Personality` are removed.

### 3. Target Encoding

The personality labels are converted into numerical values:

```text
Introvert → 0
Extrovert → 1
```

### 4. Train-Test Split

The dataset is divided into:

```text
80% → Training
20% → Testing
```

The split uses stratification to maintain the class distribution.

---

## 📝 TF-IDF Vectorization

Since the input is text, it cannot be directly given to an ANN.

The project uses:

**TF-IDF — Term Frequency-Inverse Document Frequency**

to convert text into numerical features.

The implementation uses:

* `max_features = 5000`
* `lowercase = True`
* English stop-word removal

The resulting dataset in the executed notebook contains **1,002 TF-IDF features**.

---

## 🧠 ANN Architecture

The Artificial Neural Network consists of three hidden layers:

```text
Input Layer
     ↓
Dense Layer — 128 neurons
     ↓
Dropout — 20%
     ↓
Dense Layer — 64 neurons
     ↓
Dropout — 20%
     ↓
Dense Layer — 32 neurons
     ↓
Output Layer — 1 neuron
```

### Activation Functions

Hidden layers:

```text
ReLU
```

Output layer:

```text
Sigmoid
```

A single sigmoid output neuron is used because this is a binary classification problem.

---

## ⚙️ Model Configuration

| Parameter         | Value                     |
| ----------------- | ------------------------- |
| Model             | Artificial Neural Network |
| Problem           | Binary Classification     |
| Input Processing  | TF-IDF                    |
| Hidden Layers     | 3                         |
| Hidden Neurons    | 128, 64, 32               |
| Hidden Activation | ReLU                      |
| Dropout           | 20%                       |
| Output Neurons    | 1                         |
| Output Activation | Sigmoid                   |
| Optimizer         | Adam                      |
| Loss Function     | Binary Crossentropy       |
| Metric            | Accuracy                  |
| Epochs            | 30                        |
| Batch Size        | 32                        |

The executed model contains **138,753 trainable parameters**.

---

## 📈 Model Training

The ANN is trained using:

```python
optimizer = "adam"
loss = "binary_crossentropy"
metrics = ["accuracy"]
```

The model is trained for **30 epochs** with a batch size of **32**, using 20% of the training data for validation.

---

## 📊 Model Evaluation

The project evaluates the ANN using:

* Accuracy
* Classification Report
* Precision
* Recall
* F1-score
* Confusion Matrix

The project also visualizes:

* Training vs Validation Accuracy
* Training vs Validation Loss
* Confusion Matrix

---

## 🔮 Prediction

The trained model can classify new personality-related text.

Example:

```text
"I enjoy spending time with many people and talking to everyone"
```

The text is first converted using the same TF-IDF vectorizer and then passed to the ANN.

The final prediction is:

```text
Introvert
```

or

```text
Extrovert
```

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* TensorFlow
* Keras
* TF-IDF
* Artificial Neural Network
* Machine Learning

---

## 📁 Project Structure

```text
ANN-Binary-Classification/
│
├── ANN-BINARY.ipynb
├── personality_dataset_2000.csv
└── README.md
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/sushmita-04/ANN-Binary-Classification.git
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow
```

### 3. Open the notebook

Open:

```text
ANN-BINARY.ipynb
```

using Jupyter Notebook, JupyterLab, VS Code, or Google Colab.

### 4. Add the dataset

Place the personality dataset in the appropriate location and update the dataset path in the notebook if necessary.

### 5. Run all cells

Execute the notebook from beginning to end to perform preprocessing, training, evaluation, and prediction.

---

## 🚀 Future Improvements

* Experiment with different ANN architectures
* Tune hyperparameters
* Compare ANN with traditional machine learning classifiers
* Use word embeddings instead of TF-IDF
* Try LSTM or other deep-learning architectures
* Deploy the model using Streamlit
* Save the trained model for future predictions

---

## 👩‍💻 Author

**Sushmita**

GitHub: `sushmita-04`

---

## ⭐ Project Summary

This project demonstrates the application of an **Artificial Neural Network for binary personality classification**. Text data is converted into numerical features using TF-IDF, and the ANN learns to classify the input as **Introvert or Extrovert**.
