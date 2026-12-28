# Python data science

Libraries for analysis, statistics and machine learning. `coding/python` applies too; other libraries: `coding/libs/python`. Language models and services: `main/ai`. Reading and writing files: `data/files`. Charts: `features/data-visualization`. An entry is not a permission: each new library needs approval.

## Choice

| Task | First choice | Also |
|---|---|---|
| **Tables up to the size of memory** | pandas 3 (largest ecosystem) or Polars 2 (faster, stricter). **One of them per project** | DuckDB for SQL directly on files |
| **Tables larger than memory, one computer** | Polars (`scan_…`), DuckDB | Dask |
| **Many computers** | PySpark | Ray, Dask |
| Arrays, science | NumPy, SciPy | Numba for loops that cannot be avoided |
| Exchange between programs | PyArrow, Parquet | Narwhals, if a library must support pandas and Polars |
| **Statistics:** tests, intervals, regression | statsmodels, SciPy | PyMC (Bayes), lifelines (survival times) |
| **Learning on tables** | scikit-learn; then XGBoost, LightGBM or CatBoost | Neural networks on tables only if measured to be better |
| **Texts, pictures, sound** | PyTorch, Transformers | JAX, Keras |
| Time series | statsforecast, statsmodels | Prophet. Always compare with the last value and the value of the previous period |
| Geodata, networks | GeoPandas (`data/spatial`), NetworkX | |
| Search for settings | Optuna | Search of scikit-learn |
| Explaining models | Permutation importance of scikit-learn, SHAP | **Explains the model, not the cause in reality** |
| Checking data | Pandera | Great Expectations |
| Experiments, models | MLflow | Weights & Biases (service, `business/legal`, *Licenses*), DVC for versions of data |
| Notebooks | JupyterLab | marimo (stored as a Python file, runs in fixed order) |
| Internal apps | Streamlit | Dash, Gradio |
| Pipelines | Airflow, Dagster, Prefect | dbt for SQL. For a single daily job a timer is enough |

## Correct results

The most frequent errors give no message but wrong numbers.

- **Question first:** which decision depends on the result, what is measured, and what would disprove the assumption? Write this down **before** looking at the data.
- **No knowledge from the test data in the training** (*leakage*):
  - divide **first**, then fill gaps, scale, choose features and balance classes, all within a `Pipeline`. Choosing features before dividing makes pure noise look like a good model;
  - the same person, product or picture is never on both sides (`GroupKFold`);
  - with time: train on the past, test on the future (`TimeSeriesSplit`), and use only values known at the moment of prediction;
  - a surprisingly good result is a suspicion, not a success.
- **The test data is used once,** at the end. Choices are made with validation data.
- **Always compare with a simple solution:** mean, last value, most frequent class, linear model. A complicated model must be clearly better.
- **Measure what matters:** with rare cases not accuracy but precision, recall and their curve; costs of both kinds of errors; quality for each important group; calibrated probabilities if they are used as such.
- State uncertainty: interval or spread over several divisions and seeds, not a single number with many decimals.
- **Connection is not cause.** Many tests at once find chance results: correct for this and name the number of tests.
- Missing values: find out **why** they are missing before filling or deleting. Record every removed row and outlier with the rule and number.

## Tables

- After every reading and joining check number of rows, keys, types and missing values. **Joins with `validate="one_to_one"` or `"many_to_one"`,** because double keys multiply rows silently. In pandas missing keys match each other.
- Types are set when reading, not guessed: postal codes and identifiers are text. Dates with format and time zone.
- No loops over rows and no `apply` with a Python function if an operation on columns exists.
- **pandas 3:** every result behaves as a copy; `df["a"][mask] = x` never changes `df`. Write `df.loc[mask, "a"] = x`. Texts have the type `str`, no longer `object`. No `inplace=True`; tricks against the former `SettingWithCopyWarning` are outdated.
- **Polars 2:** `scan_parquet(…)` … `.collect()`. The order of rows is **not** guaranteed after joining and grouping: sort or `maintain_order`. Expressions instead of `map_elements`. Null and NaN are different.
- **DuckDB:** parameters for values; no files or extensions from foreign input (`enable_external_access=false` for foreign SQL).
- Store results as Parquet with a schema, not as CSV and not as pickle.

## Numbers

- Random numbers with `np.random.default_rng(seed)`; the generator is passed on, no global `np.random.seed`.
- Watch overflow with `int32` and `float16`, comparing with `np.isclose`, and shapes that NumPy silently extends (`(n,)` and `(n,1)` give a table).
- Money is not calculated with NumPy or in `float`.

## Learning

- **scikit-learn:** `Pipeline` with `ColumnTransformer`; the whole pipeline is stored, not only the model. `set_output(transform="pandas")` keeps names. `OneHotEncoder(handle_unknown="ignore")`.
- **XGBoost, LightGBM, CatBoost:** early stopping with **validation** data, not test data. Mark categories as such.
- **PyTorch:** `model.eval()` and `torch.inference_mode()` for use, `model.train()` for training; `optimizer.zero_grad()`; no `softmax` before `CrossEntropyLoss`; loss as number with `.item()`. Save the `state_dict`. Test first whether the model can learn ten examples by heart.
- Transformers: fix the version (`revision`) of a model; `trust_remote_code=True` runs foreign programs: only with approval.

## Security and law

- **NEVER** load models or data from foreign sources with `pickle`, `joblib`, `np.load(allow_pickle=True)` or `torch.load(weights_only=False)`: **loading runs foreign code.** Use safetensors, ONNX or skops, and with skops look through the list of untrusted types before accepting.
- Models, datasets and pictures have licences and conditions, often "not commercial" (`business/legal`, *Licenses*).
- **Personal data:** only for the stated purpose, pseudonymous where possible (`security/data-protection`). Notebooks, stored outputs, samples in error messages and trained models can contain it.
- Decisions about people: test for unequal treatment of groups (for example with Fairlearn), and the user decides whether the use is permitted (`main/ai`; AI Act).
- Streamlit, Dash, Gradio, Jupyter and MLflow have no or only weak login of their own: **never open to the internet** without a login in front.

## Reproducible

- Lock file for packages, version of Python, seed, version or checksum of the data, settings and code (commit) are stored with every result. Complete equality on graphics processors is not always possible: state it.
- **Notebooks are for trying and showing.** Whatever is used repeatedly moves into modules with tests. Before saving: restart and run from top to bottom. No outputs with data in the repository (`nbstripout`).
- Raw data is never changed. Every step from raw data to result is a program.
- Paths, limits and dates are parameters, not constants in cells.

## In operation

- The same code prepares the data for training and use.
- A record accompanies each model: purpose, data with period, quality by group, limits, version, responsible person.
- Watch input data and results for changes, and quality as soon as the truth is known. Define beforehand when to train again and when to switch off. A simple rule stands ready as a replacement.
- A new version first runs beside the old one without effect, then for a share.

## Tests

- Preparation of data: small tables with known results, empty table, missing values, double keys, unknown category, change of the clocks.
- Check of the schema at the entrance and exit of each step.
- Model: quality above a fixed limit on a fixed dataset; result unchanged if irrelevant things change; expected direction when one value rises.
- Synthetic data: `data/synthetic-datasets`.
