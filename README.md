# 🏡 Haven — House Price Prediction

**An interactive Machine Learning web application that estimates residential property prices using property characteristics and location-related features.**

<p align="center">
  <a href="https://house-price-prediction-priyanshi.streamlit.app/"><strong>🚀 Live Demo</strong></a> ·
  <a href="https://github.com/Priyanshi00Goyal/House-Price-Prediction"><strong>📂 GitHub Repository</strong></a>
</p>

---

## 📌 About the Project

**Haven** is a Machine Learning project designed to explore how property characteristics can be used to estimate house prices. It uses a tuned Random Forest regression model and a preprocessing pipeline to transform property information into model-ready features.

The project combines data preprocessing, regression modelling, model evaluation, and an interactive Streamlit interface into one application.

Whether you're exploring Machine Learning or experimenting with property data, Haven demonstrates an end-to-end regression workflow.

## ✨ Key Features

- 🏠 **House Price Estimation** — Generate estimated property prices from user-provided details.
- 📍 **Location-Aware Inputs** — Incorporates city and locality categories.
- 🧩 **Property Characteristics** — Uses details such as property type, BHK, bathrooms, area, floor, age, furnishing, parking, and amenities.
- ⚙️ **Data Preprocessing** — Applies a saved preprocessing pipeline before prediction.
- 🌲 **Random Forest Regression** — Uses a tuned Random Forest model for price estimation.
- 📊 **Model Evaluation** — Evaluates regression performance using MAE, RMSE, and R².
- 🌐 **Interactive Web App** — Access the application directly through Streamlit Community Cloud.

## 🚀 Live Application

**Try Haven here:** [house-price-prediction-priyanshi.streamlit.app](https://house-price-prediction-priyanshi.streamlit.app/)

Enter property details in the application to explore a model-generated price estimate.

## 📈 Model Performance

The tuned Random Forest model achieved the following evaluation results:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | ₹33.051 lakh |
| Root Mean Squared Error (RMSE) | ₹68.986 lakh |
| R² Score | 0.785 |

### What do these metrics mean?

- **MAE:** The average absolute difference between actual and predicted prices was approximately ₹33.05 lakh.
- **RMSE:** Larger prediction errors receive more weight, resulting in an RMSE of approximately ₹68.99 lakh.
- **R² Score:** The model achieved an R² score of 0.785 on the evaluated dataset, indicating that it explained approximately 78.5% of the target variance in that evaluation.

*These are evaluation results, not a guarantee of prediction accuracy for an individual property. Actual performance depends on the data distribution and the properties being evaluated.*

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Scikit-learn | Preprocessing, model training, and evaluation |
| Joblib | Saving and loading trained model artifacts |
| Streamlit | Interactive web application |
| Matplotlib & Seaborn | Data visualization and analysis |

## 🧠 Machine Learning Workflow

1. **Data preparation** — Prepare property features and the target price.
2. **Preprocessing** — Transform numerical and categorical features into a suitable representation.
3. **Model training** — Train and tune a Random Forest regression model.
4. **Evaluation** — Measure performance using MAE, RMSE, and R².
5. **Model persistence** — Save the trained model and preprocessing pipeline.
6. **Application development** — Build an interactive interface with Streamlit.
7. **Deployment** — Publish the application using Streamlit Community Cloud.

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── app.py
├── requirements.txt
├── README.md
├── House_Price_Prediction.ipynb
├── submission.csv
│
└── models/
    ├── house_price_model.pkl
    ├── preprocessor.pkl
    ├── final_model_comparison.csv
    ├── model_comparison.csv
    └── project_summary.csv
```

## 💻 Run Locally

Follow these steps to run Haven on your computer.

### 1. Clone the repository

```bash
git clone https://github.com/Priyanshi00Goyal/House-Price-Prediction.git
cd House-Price-Prediction
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the application

```bash
streamlit run app.py
```

The application should open in your browser at the local URL displayed in the terminal.

**Important:** Keep the saved model and preprocessor files in the `models/` directory. The application depends on these artifacts to generate predictions.

## 🎯 Learning Outcomes

Through this project, I explored:

- Building a complete supervised Machine Learning regression workflow.
- Preparing numerical and categorical features.
- Training and tuning a Random Forest model.
- Evaluating predictions with regression metrics.
- Saving and reusing trained models with Joblib.
- Building an interactive interface using Streamlit.
- Managing dependencies and deploying a Python application.

## ⚠️ Limitations

- Predictions are estimates based on the data and features used during model development.
- The model may not reflect current market prices or every local market condition.
- Prediction errors can vary substantially between properties.
- The application is an educational and portfolio project, not a substitute for a professional property valuation.

## 🔮 Future Improvements

- Expand the dataset with more representative, up-to-date property listings.
- Improve location-level information and market coverage.
- Evaluate model performance across different cities and property categories.
- Add clearer prediction uncertainty and error explanations.
- Further improve the user interface and accessibility.

## 👩‍💻 Author

**Priyanshi Goyal**

B.Tech Computer Science and Engineering | Machine Learning & Software Development

- **GitHub:** [Priyanshi00Goyal](https://github.com/Priyanshi00Goyal/)
- **LinkedIn:** [Priyanshi Goyal](https://www.linkedin.com/in/priyanshi-goyal-a72b42379/)
- **LeetCode:** [Priyanshi00](https://leetcode.com/u/Priyanshi00/)

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application.

*Built as a hands-on Machine Learning project to learn, experiment, and build practical applications.*
