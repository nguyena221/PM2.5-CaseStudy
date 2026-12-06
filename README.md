# Can Yesterday's Pollution Predict Tomorrow's?

A DS 4002 case study created by Annie Nguyen for second-year UVA students, adapted from EAZ Inc.'s [PM2.5 forecasting project](https://github.com/nguyena221/DS4002-project2).

## The challenge

You are helping a UVA student organization investigate air quality before an outdoor event. Can an ARIMA model predict next-day PM2.5 concentrations better than simply assuming that tomorrow will equal today?

Use daily measurements from the Albemarle High School monitoring site near Charlottesville to make a fair comparison and explain your findings to a campus audience. You do not need to be an air-quality expert or repeat the original project's model search. Success means supporting your conclusion with evidence, even if the model does not beat the baseline.

This academic exercise is not official public-health guidance and cannot determine whether an event is safe.

## Start here

1. Read [the hook](Hook.pdf) for your role and scenario.
2. Read [the student rubric](Rubric.pdf) for the task and submission requirements.
3. Read the two [supplemental readings](supplemental_materials/) and the [data guide](data/README.md).
4. Set up Python and open [the starter notebook](scripts/pm25_starter.ipynb).
5. Run the notebook in order and complete its written-response prompts. Use your results to prepare the briefing described in the rubric.

## Repository guide

| File or folder | What it contains |
| --- | --- |
| [Hook.pdf](Hook.pdf) | Scenario, motivation, and your role as the analyst. |
| [Rubric.pdf](Rubric.pdf) | Student instructions and success criteria. |
| [data/](data/) | Corrected daily CSV and a README explaining its columns, preparation, missing values, and sources. |
| [scripts/pm25_starter.ipynb](scripts/pm25_starter.ipynb) | Guided code and interpretation prompts for data inspection, model fitting, forecasting, and evaluation. |
| [supplemental_materials/01_EPA_PM_Basics.pdf](supplemental_materials/01_EPA_PM_Basics.pdf) | Accessible EPA reading on particulate matter and why it matters. |
| [supplemental_materials/02_Evaluating_Forecast_Accuracy.pdf](supplemental_materials/02_Evaluating_Forecast_Accuracy.pdf) | Technical reading on evaluating forecasts, from section 5.8 of Forecasting: Principles and Practice. |
| [requirements.txt](requirements.txt) | Pinned direct Python dependencies for the notebook. |
| [References.md](References.md) | Central reference list; currently being completed. The data guide and notebook also credit their sources. |

## Data and forecasting approach

The supplied CSV contains one row per local calendar day from 2021 through 2025 at AQS site **51-003-0001**. It has 1,826 rows, 1,759 observed PM2.5 concentrations, and 67 missing concentrations. Units are micrograms per cubic meter. Missing measurements are not zero pollution.

The data has already been prepared using the corrected measurement history. You do not need nationwide EPA archives, preprocessing notebooks, or saved models from the original project.

The starter notebook:

- Preserves the daily calendar and leaves missing concentrations unfilled.
- Fits the supplied nonseasonal ARIMA(2,1,3) model on 2021-2024 using statsmodels' state-space implementation.
- Forecasts each day in 2025 before incorporating that day's observation, keeping fitted coefficients fixed.
- Compares against persistence: the previous calendar day's observed concentration.
- Scores both approaches on identical dates with observed values on both the target day and previous day.
- Reports MAE, percentage improvement, and the number of scored dates, and displays two labeled figures.

Do not use 2025 to tune model settings or replace missing scoring targets with estimated values. December 31, 2024 supplies the persistence prediction for January 1, 2025.

## Set up and run

The notebook was checked using **Python 3.14.7** and these recorded package versions:

| Package | Version |
| --- | --- |
| numpy | 2.5.3 |
| pandas | 3.0.5 |
| scipy | 1.18.1 |
| statsmodels | 0.15.0 |
| matplotlib | 3.11.1 |
| ipykernel | 7.3.0 |

You also need a notebook editor, such as VS Code with the Python and Jupyter extensions. These editor extensions are separate from the Python requirements. The requirements file lists direct dependencies; pip resolves their supporting packages.

Download or clone this repository. Open a terminal in the repository root and create an isolated environment:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

These are Windows commands. Python 3.14 must already be installed for the first command. If you use another operating system, use its equivalent Python and virtual-environment commands; those environments have not been verified for this case study.

In VS Code:

1. Open the repository folder.
2. Open `scripts/pm25_starter.ipynb`.
3. Select the Python interpreter in this repository's `.venv` as the notebook kernel.
4. Restart the kernel and choose **Run All**.
5. Review the outputs and replace each **Your response** prompt with your own explanation.

The notebook accepts a working directory of either the repository root or `scripts/`. Its first code cell prints the active Python and package versions. It reads only the supplied CSV, displays figures and metrics, and does not require or create saved model files. Save your completed notebook after running it.

Every code cell was executed in order in an existing environment with the versions above; the model converged and both figures were inspected. A fresh installation from the requirements file has not been separately tested.

## Student deliverables

Submit a completed `.ipynb` notebook and a **2-3-page PDF briefing, including references**, following the student rubric. The briefing should explain the question, approach, results, recommendation, and limitations. Include both required plots, readable labels and units, sources, and the academic-use statement.

Your result does not need to meet the original project's performance target. Explain what your own computed comparison supports; do not equate percentage error reduction with prediction accuracy.

## Credits and source terms

The prepared data and starter code are adapted from EAZ Inc.'s [DS4002 Project 2](https://github.com/nguyena221/DS4002-project2). Original measurements come from EPA AirData and its reporting agencies. See the [data guide](data/README.md) for provenance and source terms, and the notebook for code attribution. Credit these sources, readings, and any assistance according to your course policy.
