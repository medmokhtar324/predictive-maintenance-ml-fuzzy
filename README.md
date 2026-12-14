# Predictive Maintenance with Machine Learning and Fuzzy Logic

An Industry 4.0 prototype that predicts machine failure with Random Forest and XGBoost, then turns the estimated risk into a maintenance priority using fuzzy logic.

## Project context

This two-person Mechatronics Engineering project at the National Engineering School of Sousse (ENISo) explores predictive maintenance for machine tools. It combines supervised learning with an interpretable rule-based layer and a Streamlit interface for interactive diagnosis.

## Dataset

The project includes the 0.5 MB `data/ai4i2020.csv` file: the **AI4I 2020 Predictive Maintenance Dataset**, provided by the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset). UCI lists the dataset under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. Please retain this attribution and license when reusing the dataset.

The dataset has 10,000 rows and 14 columns. It contains 9,661 no-failure rows and 339 failure rows. The models use `Machine failure` as the binary target, `Type` and five operating measurements as features, and do not predict the individual failure-mode labels.

## Implemented approach

1. **Explore and prepare:** load the CSV, inspect distributions and missing values, then use a stratified 80/20 train/test split (`random_state=42`). The categorical `Type` feature is one-hot encoded; the five numeric measurements are passed through unchanged.
2. **Train and select models:** train Random Forest and XGBoost classifiers, tune model parameters and classification thresholds, and select XGBoost for the integrated system. The saved model metadata records a decision threshold of approximately `0.6542`.
3. **Calculate maintenance priority:** send the model's failure probability, tool wear, and temperature difference (process temperature minus air temperature) to a `scikit-fuzzy` control system. Its 11 rules produce a score from 0 to 100. The app maps scores below 40 to LOW, 40–69.99 to MEDIUM, and 70 or higher to URGENT.
4. **Interact with the system:** the Streamlit app accepts machine type and operating measurements, displays the failure probability and fuzzy priority, and keeps an in-session diagnostic history that can be exported as CSV.

The fuzzy priority complements the classifier; it does not retrain or alter its probability. The app also shows the classifier's threshold-based failure decision separately from the maintenance recommendation.

## Results

The following values are from the saved final-test outputs in `notebooks/07_model_evaluation.ipynb` (2,000 test rows; positive class: `Machine failure = 1`). The notebook reports a threshold of approximately `0.6542`.

| Model | Accuracy | Precision (failure) | Recall (failure) | F1 (failure) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0.9765 | 0.6207 | 0.7941 | 0.6968 | 0.9700 |

Per-class precision, recall, and F1 from the saved final-test classification report in `notebooks/04_model_optimization.ipynb`:

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| No failure | 0.99 | 0.98 | 0.99 | 1,932 |
| Failure | 0.62 | 0.79 | 0.70 | 68 |

Confusion matrix (rows: actual; columns: predicted; order: no failure, failure):

|  | Predicted no failure | Predicted failure |
|---|---:|---:|
| Actual no failure | 1,899 | 33 |
| Actual failure | 14 | 54 |

The saved integrated-system comparison in `results/system_comparison.csv` reports precision **0.7027**, recall **0.7647**, and F1 **0.7324** for urgent alerts (fuzzy priority score at least 70). These are alert-policy results, not standalone classifier metrics.

The dataset is imbalanced, and the reported metrics are from a single stratified holdout split. The notebook's saved outputs are useful for reproducibility, but the synthetic dataset and test split do not establish real-world performance.

## Figures

Figures are exported from the project notebooks and fuzzy-system definitions. Each image is kept below 1,200 pixels per dimension and 1 MB.

| Figure | Description |
|---|---|
| ![AI4I dataset class distribution](docs/images/class-distribution.png) | AI4I machine-failure class distribution. |
| ![XGBoost confusion matrix](docs/images/confusion-matrix.png) | Final XGBoost test-set confusion matrix. |
| ![XGBoost feature importance](docs/images/feature-importance.png) | Feature importance from the optimized XGBoost model. |
| ![Failure-probability fuzzy memberships](docs/images/fuzzy-failure-probability.png) | Low, medium, and high failure-probability membership functions. |
| ![Tool-wear fuzzy memberships](docs/images/fuzzy-tool-wear.png) | Low, medium, and high tool-wear membership functions. |
| ![Overheating fuzzy memberships](docs/images/fuzzy-overheating.png) | Low, medium, and high overheating membership functions. |
| ![Maintenance-priority fuzzy memberships](docs/images/fuzzy-maintenance-priority.png) | Low, medium, and urgent output membership functions. |
| ![Example fuzzy priority output](docs/images/fuzzy-output-example.png) | Example fuzzy-system output generated in the fuzzy-logic notebook. |

## Streamlit app

From the repository root, install the dependencies and start the app:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run app/main.py
```

The app loads the saved model and fuzzy control system from `models/`. Enter operating measurements in the sidebar and select **Run Intelligent Diagnosis**. The app's diagnostic history lasts for the current Streamlit session.

## Notebooks

The notebooks are designed to run with the working directory set to `notebooks/`, because their data, model, and result paths are relative to that directory:

```powershell
Set-Location notebooks
jupyter notebook
```

Run the numbered notebooks in order to explore the data, preprocess it, train and optimize models, construct the fuzzy system, integrate the components, and evaluate the final model. Training and optimization can take longer than opening the saved models in the app.

## Project structure

```text
app/        Streamlit interface, model loading, fuzzy inference
data/       AI4I dataset and fuzzy test results
models/     Saved Random Forest, XGBoost, fuzzy system, and metadata
notebooks/  Exploration, preprocessing, training, optimization, fuzzy logic,
            integration, and evaluation
results/    Saved integrated-system and scenario CSV outputs
docs/images/Notebook-derived figures for this README
```

## Limitations and future work

- AI4I 2020 is a synthetic dataset; performance should be validated on representative real machine data before operational use.
- Failure events are a minority class, so accuracy alone is not an adequate measure of failure detection.
- The app uses manually entered measurements and does not connect to machine sensors, a maintenance system, or a live data stream.
- The fuzzy membership ranges and rules are hand-specified and should be validated with domain experts.
- The evaluation focuses on binary machine failure; it does not report metrics for each failure mode.

Possible next steps include external validation, probability calibration, per-failure-mode analysis, sensor integration, and systematic review of fuzzy rules and thresholds.

## Team

- Mohamed El Mokhtar Ely Salem — Mechatronics Engineering, ENISo
- **Teammate:** full name to be added

## License

The project code is distributed under the MIT License in [`LICENSE`](LICENSE). The AI4I 2020 dataset retains its separate CC BY 4.0 license and UCI attribution; see the [dataset page](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset).
