# URL Phishing Detection

A machine learning model that decides whether a link is phishing from the syntax of the URL alone,
without opening the page. It comes with a small Flask app for checking links by hand.

**Stack:** Python 3.10 · scikit-learn · TensorFlow · pandas · Flask

## Results

Best model: Random Forest, evaluated on 9,906 held-out URLs.

| Metric | Legitimate | Phishing |
|---|---:|---:|
| Precision | 0.892 | 0.937 |
| Recall | 0.942 | 0.884 |
| F1 | 0.916 | 0.910 |

Overall accuracy is **0.913** and ROC AUC is **0.974**.

I compared it with KNN, Gradient Boosting, Extra Trees, Logistic Regression, SVM, Naive Bayes and neural networks.
All experiments are in [`data_visualization_and_traing_models.ipynb`](data_visualization_and_traing_models.ipynb).

## How it works

1. Public datasets of labelled phishing and legitimate URLs are cleaned and merged.
2. [`feature_extraction/`](feature_extraction/) turns each URL into lexical features.
3. The classifiers are trained and compared on a 60/20/20 train, validation and test split.
4. The Flask app in [`web_gui/`](web_gui/) loads the saved Random Forest and classifies the submitted link.

## Run it

The pinned dependencies need Python 3.10.

```bash
git clone https://github.com/hubertmaka/URL-Phishing-Detection.git
cd URL-Phishing-Detection
python3.10 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements_app.txt

cd web_gui
PYTHONPATH=.. python app.py
```

Then open <http://127.0.0.1:9999>. To retrain the models, install `requirements.txt` and use the notebooks.

## Screenshots

![Web app screenshot 1](https://github.com/hubertmaka/URL-Phishing-Detection/assets/121463460/37ba872c-1265-46b6-bc7f-5dc3a7869b91)
![Web app screenshot 2](https://github.com/hubertmaka/URL-Phishing-Detection/assets/121463460/78381f0b-f3e1-4e9b-96fc-fd719760f1e7)
![Web app screenshot 3](https://github.com/hubertmaka/URL-Phishing-Detection/assets/121463460/bf33001e-d43e-4fd5-affe-f19ee6352dcd)
![Web app screenshot 4](https://github.com/hubertmaka/URL-Phishing-Detection/assets/121463460/82505566-d44f-483f-9f8d-ad501e9aa2a9)
![Web app screenshot 5](https://github.com/hubertmaka/URL-Phishing-Detection/assets/121463460/54226b0c-0735-4d15-8e4c-8cfe3bf259c9)

## Limitations

- The model sees only the URL text, so it can miss phishing hosted on a trusted domain.
- The training data dates from 2024, and phishing patterns change over time.
- The app runs in Flask debug mode. Use it locally only.

## Background

I built this in 2024 as a third-year student in the Telephoners Research Club at AGH University of Krakow,
supervised by Dr hab. inż. Marek Natkaniec. The repository includes the full paper
in English and Polish, and the conference slides.

## License

GPL-3.0, see [LICENSE](LICENSE).
