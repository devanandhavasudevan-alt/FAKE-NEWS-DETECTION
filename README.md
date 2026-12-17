# 📰 Fake News Detection Using Machine Learning

## 📌 Project Overview

Fake news refers to false or misleading information shared through different media platforms. The rapid spread of such information has become a major challenge in the digital world.

This project aims to develop a Machine Learning model that classifies news articles as **Fake News or Real News** using Natural Language Processing (NLP) and the Multinomial Naive Bayes algorithm.

## 🎯 Problem Statement

The spread of fake news on different media platforms has become a major problem. This project aims to develop a machine learning model that can analyze news articles and classify them as fake or real.

## 📂 Dataset Description

This project uses the **WELFake Dataset**.

- Total records: 72,134 news articles
- Total columns: 4
- Features: Title, Text, and an index column
- Target variable: Label

**Label Classification:**
- `1` – Fake News
- `0` – Real News

## ⚙️ Project Workflow

The project follows these steps:

1. **Data Loading:** Importing the dataset using Pandas.
2. **Exploratory Data Analysis (EDA):** Understanding the dataset using basic inspection methods.
3. **Data Preprocessing:** Separating input features and target labels.
4. **Train-Test Split:** Dividing the dataset into 75% training data and 25% testing data.
5. **Feature Extraction:** Converting text into numerical features using CountVectorizer.
6. **Model Building:** Creating a Multinomial Naive Bayes classification model.
7. **Model Training:** Training the model using the training dataset.
8. **Model Evaluation:** Evaluating the model using its score and a confusion matrix.
9. **Prediction:** Predicting whether a given news article is fake or real.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data handling |
| Scikit-learn | Machine Learning |
| CountVectorizer | Text feature extraction |
| Multinomial Naive Bayes | Classification algorithm |
| Google Colab / Jupyter Notebook | Development environment |

## 🧠 Machine Learning Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is a supervised Machine Learning algorithm commonly used for text classification tasks. It is used in this project to classify news articles based on their text features.

## 📊 Model Evaluation

The model evaluation process includes:

- Model Score
- Confusion Matrix

These methods help examine the classification performance of the model.

## 🚀 Expected Outcome

The trained model predicts whether a news article belongs to the Fake News or Real News category based on its textual content.

## 📁 Project Structure

```text
Fake-News-Detection/
│
├── FAKE_NEWS_DETECTION.ipynb
├── README.md
│
└── WELFake_Dataset.csv  (download separately)
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Download the WELFake dataset separately.
3. Open `FAKE_NEWS_DETECTION.ipynb` using Google Colab or Jupyter Notebook.
4. Install the required libraries if they are not already available:

```bash
pip install pandas scikit-learn
```

5. Update the dataset file path in the notebook.
6. Run the notebook cells to execute the project.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding and exploring datasets.
- Working with textual data.
- Text feature extraction using CountVectorizer.
- Implementing a supervised Machine Learning algorithm.
- Training and evaluating a classification model.
- Making predictions using trained models.

## 🔚 Conclusion

This project demonstrates how Machine Learning and Natural Language Processing techniques can be applied to classify news articles as fake or real. It provides practical insight into text classification and the use of machine learning in addressing misleading information.

---

**Project:** Fake News Detection Using Machine Learning  
**Domain:** Artificial Intelligence & Machine Learning  
**Algorithm:** Multinomial Naive Bayes

⭐ If you find this project interesting, feel free to explore the repository!
