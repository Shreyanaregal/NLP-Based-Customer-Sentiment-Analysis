# P728 | Customer Sentiment Intelligence

A seven-page Streamlit dashboard for customer review classification and EDA. Includes a trained calibrated Linear SVC model, derived EDA features, N-gram frequencies and original notebook charts. No original review text is distributed.

## Run locally (Python 3.12 or 3.13)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

Deploy on Streamlit Community Cloud using `app.py` as the entry point. Keep the `models`, `data`, `charts`, and `.streamlit` directories in the repository. No API key is required.

## Model
Original Linear SVC: 81.25% accuracy, 0.714 macro F1. Calibrated Linear SVC: 79.17% accuracy, 0.640 macro F1, 13.64% neutral recall on the same previously used 288-review split. Calibration uses sigmoid calibration with 5 stratified folds on the training data only; TF-IDF is fit inside each fold. Predictions are the highest calibrated class probability. Calibration is not a guarantee of correctness. Ratings are proxy labels, not ground truth. The original test set has been used for model selection.

To retrain the calibrated classifier, install `openpyxl` in addition to the runtime requirements and run `python train_model.py path/to/P728-Dataset.xlsx`. This updates the model and evaluation JSON, not the fixed EDA dataset or notebook charts; these describe the original P728 dataset only.

## EDA
Interactive rating and TextBlob plots use derived per-review numeric features. VADER and full agreement graphics are saved notebook charts, not recomputed in the app. N-gram frequencies are computed from the original dataset. Batch files are processed in the session and output probabilities are fractions from 0 to 1.

## Testing
Training, serialization and probability normalization were tested. The Streamlit package was unavailable in the build environment, so the browser UI has not been run there. Install dependencies and test locally before cloud deployment.
