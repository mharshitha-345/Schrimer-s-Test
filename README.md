# Schirmer’s Test Predictor Using Machine Learning

*Influence of Digital Lens Utilization on Eye Dryness through Schirmer’s Effect*

A Flask web application that estimates Schirmer’s test results for both eyes, with and without anaesthesia, from a questionnaire about screen use and eye symptoms.

> **Disclaimer:** This is an academic project, not a medical device. Its predictions are not accurate enough to diagnose or rule out dry eye or Sjogren’s syndrome. If you have eye symptoms, see an ophthalmologist.

## Background

Long hours of screen use are associated with digital eye strain, including dryness. The Schirmer’s test measures tear production using a paper strip placed at the lower eyelid for 5 minutes. As a general guide, more than 10 mm of wetting is considered normal, and less than 5 mm may indicate tear deficiency.

## Features

- Web form covering demographics, screen habits and symptoms
- Four predicted values:
  - Schirmer 1 (without anaesthesia), left and right eye
  - Schirmer 2 (with anaesthesia), left and right eye
- Result page with a short dry eye message

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Web server / API | Python, Flask |
| Machine learning | scikit-learn, pandas, NumPy |
| Development | Jupyter Notebook, Spyder |

## How It Works

```
User form → Flask (/predict) → Pickled regression model → Result page
```

## Dataset

- Offline survey of about 300 college students
- 28 columns: participant name, 23 input features and 4 target values
- Contains missing values (mostly in `Duration`) and outliers

The raw data includes participant names. Remove them, and confirm you have consent to share the data, before publishing it.

## Model

The deployed file, `schirmers-test-results-model.pkl`, is a Random Forest Regressor (100 trees, `random_state=42`) trained on 23 unscaled features, without PCA. `Oldmodel.ipynb` records these results for it on an 80/20 split:

| Metric | Value |
|---|---|
| MSE | 37.01 |
| RMSE | 6.08 |
| R² | 0.315 |

It explains only about 32% of the variance.

### Comparison from the project report

These experiments are separate from the deployed model.

| Model | MSE | RMSE | R² |
|---|---|---|---|
| Random Forest with scaling and PCA (10 components) | 38.76 | 6.23 | 0.277 |
| Linear Regression | 40.41 | 6.36 | 0.248 |
| Decision Tree Regressor | 50.82 | 7.13 | 0.060 |

## Project Structure

```
.
├── app.py                              # Flask application
├── schirmers-test-results-model.pkl    # Trained model
├── digital-eye(ori).csv                # Survey data (lacks Complaintsfrequency)
├── Oldmodel.ipynb                      # Trains and saves the model
├── Model/
├── static/                             # Images and other assets
└── templates/                          # HTML pages
```

## Getting Started

### Prerequisites

- Python 3 (the project was run with 3.11)
- pip

### Installation

```bash
git clone <repository-url>
cd <project-folder>

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install flask scikit-learn==1.3.0 pandas numpy
```

The model was saved with scikit-learn 1.3.0, and newer versions may fail to use it. Version 1.3.0 needs an older Python such as 3.11. Only load pickle files from sources you trust.

### Run

```bash
python app.py
```

Then open <http://127.0.0.1:5000/>. You can also open `app.py` in Spyder and run it there.

## Usage

1. Open the home page and scroll to the form.
2. Answer all the questions.
3. For the two symptom questions, enter the option numbers without separators (for example, `135`).
4. Click **Predict** to see the four estimated values.

## Known Issues

- **One input is wrong.** The model expects `Complaintsfrequency`, but the form does not ask for it. `app.py` sends `frequencyofcomplaints` a second time in its place.
- **Training data is incomplete.** The notebook reads `digital-eye.csv`, which includes `Complaintsfrequency`. The `digital-eye(ori).csv` file does not, so it cannot reproduce the saved model.
- **Data needs cleaning.** Some columns contain out-of-range values, such as a `Nature` value of 12 where the form offers 1 or 2.
- **Symptom encoding is fragile.** Lists such as `135` are treated as a single number, and non-numeric input causes an error.

## Future Improvements

- Add cross-validation and hyperparameter tuning
- Try Gradient Boosting or XGBoost
- Collect a larger and more varied dataset
- Encode symptoms as separate yes/no features
- Add server-side input validation

## Team

Batch C15, B.Tech Computer Science and Engineering, Geethanjali College of Engineering and Technology (2024–2025)

- Mandadi Harshitha Reddy
- Banala Prabhakar
- Nadimpally Vaishnavi Devi

**Guide:** Mr. P. Krishna Rao, Assistant Professor
