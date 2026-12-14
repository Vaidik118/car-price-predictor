# 🚗 Car Price Predictor

A Machine Learning web application that predicts the estimated resale price of used cars based on their details.

Built using **Python, Flask, Pandas, NumPy, and Scikit-learn**, this project uses a trained Linear Regression model to generate car price predictions through a simple web interface.

## ✨ Features

- Predict estimated used car prices.
- Select car company and model.
- Choose manufacturing year and fuel type.
- Enter kilometres driven.
- Get predictions using a trained ML model.
- Simple and user-friendly web interface.

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- Scikit-learn
- Linear Regression
- Flask
- HTML & CSS
- Pickle

## 🤖 Machine Learning

- **Algorithm:** Linear Regression
- **Learning Type:** Supervised Learning
- **Problem Type:** Regression
- **Target:** Used car price
- **Reported R² Score:** Approximately 0.90

## 📂 Project Structure

```text
car-price-predictor/
│
├── application.py
├── Cleaned_Car_data.csv
├── LinearRegressionModel.pkl
├── requirements.txt
├── runtime.txt
├── Procfile
│
├── templates/
│   └── index.html
│
└── static/
    └── css/
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Vaidik118/car-price-predictor.git
```

**2. Navigate to the project**

```bash
cd car-price-predictor
```

**3. Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Run the application**

```bash
python application.py
```

**6. Open in your browser**

```text
http://127.0.0.1:5000/
```

## 🔄 How It Works

1. Enter car details such as company, model, year, fuel type, and kilometres driven.
2. Submit the information through the web interface.
3. Flask sends the input to the trained Linear Regression model.
4. The model predicts the estimated car price.
5. The result is displayed on the web page.

## 📚 Key Learnings

- Data preprocessing using Pandas.
- Regression model development.
- Model training and evaluation.
- Saving and loading ML models.
- Flask web application development.
- Integrating Machine Learning with a web interface.

## 🚀 Future Improvements

- Compare different regression algorithms.
- Improve prediction accuracy.
- Add data visualizations.
- Improve UI and responsiveness.
- Add input validation.

## 👨‍💻 Author

**Vaidik Vala**

- GitHub: [Vaidik118](https://github.com/Vaidik118)
- LinkedIn: [Vaidik Vala](https://www.linkedin.com/in/vaidik-vala-v118/)
- Portfolio: [vaidikvala.netlify.app](https://vaidikvala.netlify.app/)

---

⭐ If you find this project useful, consider giving it a star!
