# 🧠 Digital Risk Prediction

🏆 **1st place winner at Modelatón, a machine learning modeling competition**

**EquilibrIA Digital** is a web app that estimates a person's digital risk level from their social media habits, using a machine learning model.

### 🔗 [Try the live demo](https://prediccion-riesgo-digital.onrender.com/)

*The first load may take up to a minute while the server wakes up.*

![Home page](images/risk-home.png)

## ✦ Features

- 19-question assessment about social media habits
- Risk level predicted by a logistic regression model
- Breakdown of three factors: mental health, compulsive use and social comparison
- Personalized recommendations

| Questionnaire | Result |
|:--:|:--:|
| ![Questionnaire](images/risk-question.png) | ![Result](images/risk-result.png) |

## ✦ Built with

`Python` `Flask` `scikit-learn` `pandas` `HTML` `CSS` `JavaScript`

## ✦ Run it locally

Requires Python 3.12.

```bash
git clone https://github.com/paulinacancino/digital-risk-prediction.git
cd digital-risk-prediction/01-prediccion-riesgo-digital
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000

## ✦ Note

The app interface is in Spanish. Results are estimates and are not a medical or psychological diagnosis.
