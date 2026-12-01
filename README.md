# Industrial Electric Load Forecasting
## Case Studies of AI Implementation

A collaborative university project at Otto-von-Guericke University Magdeburg comparing machine learning approaches for industrial electric load forecasting. Historical load measurements are combined with calendar information and, where available, temperature and radiation features.

This is Vajiheh Montazertorbati's portfolio fork of [the original team repository](https://github.com/philippgri11/CaseStudiesOfAIImplementation). The upstream project and its Git history are preserved.

## Team and contributions

- Philipp Grill
- Vajiheh Montazertorbati
- Willem Weiss

The team shared responsibilities and contributed equally. Vajiheh also sent code to Philipp outside GitHub, so the commit history does not fully represent her contributions. This fork records participation in the shared project and retains attribution to all team members.

## Project objectives

- Explore electric load patterns and their relationship with calendar and environmental variables.
- Engineer time, holiday, lag, temperature and radiation features.
- Compare XGBoost, Automatic Relevance Determination regression, K-nearest neighbors and LSTM models.
- Evaluate forecasts using metrics including MSE, RMSE, MAE and R-squared.
- Track model experiments and hyperparameter searches using Weights & Biases.

The original team report describes XGBoost as the strongest model in its comparisons. That is a historical project finding; model training and reported performance have not been independently reproduced during preparation of this fork.

## Repository map

| Location | Contents |
|---|---|
| [src/load_data.py](src/load_data.py) | Load-curve parsing, date features and holiday joins |
| [src/preprocessing.py](src/preprocessing.py) | Time features, lag windows and sequential dataset splitting |
| [src/train.py](src/train.py) | Model training, evaluation calls and W&B sweep orchestration |
| [src/sweep_config.py](src/sweep_config.py) | Search spaces and original experiment tracking settings |
| [src/evaluation.py](src/evaluation.py) | Forecast evaluation and diagnostic plots |
| [notebook/](notebook/) | EDA and testing notebooks |
| [params.yaml](params.yaml) | Dataset and preprocessing/model configuration |
| [data/](data/) | Data inherited from the original repository |
| [result/](result/) | Previously exported forecast CSVs |
| [eda/](eda/) and [erg/](erg/) | Historical analysis figures |
| [docs/](docs/) | Original documentation sources |

## Environment setup

The requirements reflect the original 2023–2024 environment, including TensorFlow 2.14, NumPy 1.26 and scikit-learn 1.3. Use a separate **Python 3.11** environment. TensorFlow 2.14's [official compatibility table](https://www.tensorflow.org/install/source) lists Python 3.9–3.11; installing the old requirements into Python 3.13 is not a supported starting point. Some dependencies, including W&B, are unpinned, so this is not a fully locked environment.

Clone this fork on a filesystem that supports its inherited paths:

```bash
git clone https://github.com/montazertirbati/CaseStudiesOfAIImplementation.git
cd CaseStudiesOfAIImplementation
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

**Windows checkout note:** the inherited tree contains saved-model paths under a directory literally named `src/..\models`. These legacy paths may prevent a native Windows checkout. A checkout on a Linux filesystem is an alternative; Windows-specific path cleanup has not been performed in this documentation update.

If you already have a valid checkout on Windows, the corresponding environment commands in the repository root are:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Explore the project

Read the notebooks and figures first. To launch the notebook interface from an installed Linux environment:

```bash
.venv/bin/python -m jupyter notebook notebook
```

On Windows with a valid checkout:

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook notebook
```

Opening a notebook does not verify its results. Review its paths and cells before executing it.

## Training prerequisites and known execution limits

The inherited training program needs configuration work before a new training run:

1. **Working directory:** source modules read `../params.yaml` and `../data/` relative to the process directory. Their `src.*` imports also require the repository root on the module search path. These assumptions need to be handled together.
2. **W&B workspace:** `src/train.py` and `src/sweep_config.py` contain the original `philippgrill` entity and experiment project. Configure a workspace you can access and authenticate locally before starting online sweeps. No credentials have been added to this fork.
3. **API mismatch:** `trainXGBRegressorWithCV()` passes `load_lag` to `preprocessing()`, whose current signature does not accept that argument. This path requires a code fix before execution.
4. **Legacy integrations:** W&B and TensorFlow callback imports should be checked against the installed package versions.
5. **Scope of a run:** the `src/train.py` entry point loops over three datasets and launches multiple model sweeps. It is not a small demonstration command.

For these reasons, this README does not present a one-command training run as verified. This update changes documentation and portfolio attribution; it does not refactor or retrain the original models.

## Evaluation considerations

The source contains sequential train/validation/test splitting, while other CV routines use general-purpose folds. Negative shifts and daily/monthly aggregate features must be checked against what would actually be available at prediction time. Full-period aggregate calculations and unknown future covariates can create look-ahead effects.

These are reproducibility checks to address before interpreting the historical scores as evidence for deployment. No new scores or deployment readiness are claimed here.

## Data and acknowledgments

The original team acknowledges Siemens AG for providing the industrial load data. Dataset files and saved artifacts in this fork were inherited from upstream; no additional local datasets, reports or presentation PDFs were uploaded in this update. Do not infer new redistribution rights or industrial-partner endorsement from this portfolio fork.

See also the author's [Python and R coursework portfolio](https://github.com/montazertirbati/data-science-portfolio) and [volunteer scheduling thesis](https://github.com/montazertirbati/volunteer-scheduling-thesis).
