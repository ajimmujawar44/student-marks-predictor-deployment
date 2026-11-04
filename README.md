# 🎓 Student Marks Predictor

A Flask-based web application that uses Machine Learning to estimate student marks from academic inputs. The model is a trained **Linear Regression** model served through a simple web interface.

## ✨ Features

- Predicts student marks from user-provided academic inputs
- Trained Linear Regression model for fast, lightweight inference
- Clean Flask web interface (enter values, get a prediction instantly)
- Easy to run locally and ready for deployment

## 🛠️ Tech Stack

- **Language:** Python
- **Web Framework:** Flask
- **Machine Learning:** scikit-learn (Linear Regression)
- **Data Handling:** pandas, NumPy
- **Frontend:** HTML, CSS (Jinja2 templates)

## 📁 Project Structure

```
student-marks-predictor-deployment/
├── app.py              # Flask application
├── model.pkl           # Trained Linear Regression model
├── requirements.txt    # Python dependencies
├── templates/          # HTML templates
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ajimmujawar44/student-marks-predictor-deployment.git
cd student-marks-predictor-deployment
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

```bash
python app.py
```

Open your browser and go to **http://127.0.0.1:5000**

## 🧠 How It Works

1. The user enters academic inputs in the web form.
2. Flask passes the inputs to the trained Linear Regression model.
3. The model predicts the expected marks.
4. The result is displayed on the page.

## 🔮 Future Improvements

- Add more input features and compare other regression models
- Add input validation and error handling
- Deploy to a cloud platform (Render, Railway, or Heroku)
- Add model performance metrics (R², MAE) to the app

## 👨‍💻 Author

**Ajim Mujawar**
GitHub: [@ajimmujawar44](https://github.com/ajimmujawar44)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
