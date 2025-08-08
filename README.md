# Sentiment Analysis on TripAdvisor Hotel Reviews 🏨📊

This project performs **sentiment analysis** on hotel reviews from TripAdvisor using a labeled dataset. The goal is to classify user reviews into sentiment categories (0–4) based on their textual content.

---

## 📌 Project Overview

The dataset contains reviews labeled with the following sentiments:
- `0`: Negative
- `1`: Somewhat Negative
- `2`: Neutral
- `3`: Somewhat Positive
- `4`: Positive

The notebook includes the following steps:
- Data preprocessing and cleaning
- Exploratory data analysis (EDA)
- Text vectorization using **TF-IDF**
- Model training using **Multinomial Naive Bayes**
- Model evaluation with accuracy and confusion matrix

---

## 🛠️ Dependencies

This project uses the following Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `sklearn` (for preprocessing, TF-IDF, and model training)

You can install them with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 📈 Results

The model achieved a test accuracy of around **82.67%** using **Multinomial Naive Bayes** with TF-IDF features. Most reviews were predicted correctly, with minor confusion around neutral reviews.

---

## 📝 License

This project is open-source and available under the MIT License.
