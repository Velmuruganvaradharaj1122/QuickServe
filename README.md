# QuickServe

Kitchen order management and demand forecasting using random forest regression.

Send a kitchen order and forecast tomorrow. Local, single-user demonstration. No external AI service, API key or GPU required.

## Start locally

Use Python 3.12 from this folder. On Windows activate with `.venv\Scripts\activate.bat` in Command Prompt instead of the source line. Installation requires internet access once.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py train
python test.py
python app.py 8807
```

Open http://127.0.0.1:8807/ and try the prefilled example or sample file. Stop with Ctrl+C. Keep the same port to retain browser data.

Use 1–999 units and 1–150 sales for each history input. Weekend is 0 or 1. Update kitchen status below the order. Forecasts use synthetic weighted sales history and weekend uplift, excluding the current order. MAE is servings. Each submission adds a new order.

## Model and evaluation

Synthetic teaching examples only. Metrics do not measure real-world performance.

The included data.json contains input and label pairs. 60-tree random forest regression. A seeded 80/20 split uses seed 42. Training starts from scratch on CPU. Run `python app.py train` with the server stopped to regenerate local.joblib and metrics.txt. Only load models you trained yourself. The server also trains automatically on first run.

Measured locally with Python 3.12

**MAE 5.6087 • 640 training / 160 test**

Accuracy is the fraction correctly classified. MAE is mean absolute prediction error. See app.py for feature extraction and validation. Use only non-sensitive test examples. Any ledger, ticket, kitchen or board entries are saved in browser local storage and can be cleared there. Corrections do not automatically retrain the model.

## Files and tests

- app.py contains training, inference and a loopback-only FastAPI server.
- index.html contains the interface, CSS and browser logic.
- config.json defines labels, example values and provenance.
- requirements.txt lists dependencies.
- test.py retrains and verifies the web routes, blank input rejection and sample prediction. Run with Python assertions enabled.
- GET /config returns UI settings. POST /run accepts a JSON array of strings in field order. Image input uses base64. Open /docs for the schema.

## Data scope

Training examples are synthetic and intended for learning. Reported holdout metrics describe the teaching dataset.

## Portfolio

[Velmurugan V — AI & Software Engineering Lab](https://velmuruganvaradharaj1122.github.io/MY_portfolio/#projects)
