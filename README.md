# CareerPulse — AI Job Market Explorer

CareerPulse is a Streamlit dashboard for exploring AI and machine-learning job-market data. It provides interactive market visualizations, job-search filters, salary comparisons across currencies, and CSV export of filtered job listings.

This repository is a continued and modified version of the original project by Mohammadreza Hendiani. Original project attribution and the MIT license are retained.

## Overview

The current dataset contains **15,000 job records and 20 columns**. CareerPulse helps explore:

- Salary patterns across experience levels and company locations
- Job titles and employment types
- Remote, hybrid, and on-site work distributions
- Required skills and industry information
- Job-posting dates and other job attributes

The dashboard uses the dataset stored at `data/ai_job_dataset.csv` by default.

## Features

- **Interactive dashboard:** Explore job-market information through Plotly visualizations.
- **Job search:** Filter job listings using the available search-page filters, including work type, experience level, company location, and other job attributes.
- **Currency selection:** View salary information in supported display currencies. Exchange rates are requested from ExchangeRate-API, with fallback rates available if the API cannot be reached.
- **CSV export:** Export filtered job listings from the Search Jobs page for further analysis.
- **Streamlit multi-page app:** Navigate between the Dashboard, Search Jobs, and About pages.

## Project structure

```text
CareerPulse/
├── Dashboard.py
├── pages/
│   ├── 01_Search_Jobs.py
│   └── 02_About.py
├── utils/
│   └── data_loader.py
├── data/
│   ├── ai_job_dataset.csv
│   └── legalcode.txt
├── .streamlit/
│   └── config.toml
├── ARCHITECTURE.md
├── DEPLOYMENT.md
├── KAGGLE_SETUP.md
├── README_KAGGLE_INTEGRATION.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Requirements

- Python with a version compatible with the packages listed in `requirements.txt`
- pip
- Git (if cloning the repository)

Check your Python and pip versions:

```powershell
python --version
python -m pip --version
```

## Installation

### 1. Clone this repository

```powershell
git clone https://github.com/Aryan-analytics-hub/CareerPulse.git
cd CareerPulse
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

### 2. Create and activate a virtual environment

Create the environment:

```powershell
python -m venv .venv
```

Activate it in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

## Run the application

From the project root, run:

```powershell
streamlit run Dashboard.py
```

Streamlit normally opens the application at:

```text
http://localhost:8501
```

## Application navigation

- **Dashboard:** Market overview and visual analysis.
- **Search Jobs:** Search and filter job listings, then export the filtered results.
- **About:** Project information and details about the data and application.

The sidebar provides the available display settings, including currency selection.

## Dataset

The application expects the CSV at:

```text
data/ai_job_dataset.csv
```

The current repository includes this file, so a normal local run or deployment can use the local copy without Kaggle credentials.

The dataset is also available from Kaggle:

[Global AI Job Market Trend 2025](https://www.kaggle.com/datasets/pratyushpuri/global-ai-job-market-trend-2025)

The loader in `utils/data_loader.py` checks for the local CSV first. If it is missing, it can attempt to download the configured Kaggle dataset using either Streamlit secrets or a local Kaggle credentials file. See [KAGGLE_SETUP.md](./KAGGLE_SETUP.md) and [README_KAGGLE_INTEGRATION.md](./README_KAGGLE_INTEGRATION.md) for details.

### Data preparation

The shared data loader performs these preparation steps:

- Reads the CSV using pandas.
- Converts `salary_usd` to a numeric value.
- Converts `posting_date` to a datetime value.
- Removes records missing `salary_usd` or `posting_date`.
- Derives `work_type` from `remote_ratio`:
  - `0` → `On-site`
  - `100` → `Remote`
  - Other values → `Hybrid`
  - Missing values → `Unknown`

### Main data fields

| Field | Description |
|---|---|
| `job_id` | Job record identifier |
| `job_title` | Position title |
| `salary_usd` | Salary value represented in USD |
| `salary_currency` | Currency field supplied in the dataset |
| `experience_level` | Experience category (EN, MI, SE, EX) |
| `employment_type` | Employment category (FT, PT, CT, FL) |
| `company_location` | Company location |
| `company_size` | Company size category |
| `employee_residence` | Employee residence location |
| `remote_ratio` | Remote-work percentage |
| `required_skills` | Skills listed for the job |
| `education_required` | Education requirement |
| `years_experience` | Years of experience |
| `industry` | Industry category |
| `posting_date` | Date the job was posted |
| `application_deadline` | Application deadline |
| `job_description_length` | Job-description length field |
| `benefits_score` | Benefits score field |
| `company_name` | Company name |
| `work_type` | Work arrangement derived by the loader |

## Currency conversion

CareerPulse uses ExchangeRate-API to obtain exchange-rate data for salary display. The application also has fallback rates for cases where the API is unavailable.

The conversion is based on the `salary_usd` field and the selected display currency. The API response is cached by the application to reduce repeated requests.

Supported display currencies in the current interface include:

| Currency | Code |
|---|---|
| US Dollar | USD |
| Euro | EUR |
| British Pound | GBP |
| Canadian Dollar | CAD |
| Australian Dollar | AUD |
| Indian Rupee | INR |
| Japanese Yen | JPY |

The displayed conversion is for analysis and comparison; the underlying dataset's original fields remain available in the exported job records.

## CSV export

The Search Jobs page provides an option to download filtered job records as a CSV file.

The export is intended to preserve the filtered job data for further analysis. It does not add the undocumented `salary_converted` or `converted_currency` columns described in older versions of this README.

## Technical stack

| Technology | Purpose |
|---|---|
| Python | Application programming language |
| Streamlit | Web application framework |
| Pandas | Data loading and manipulation |
| NumPy | Numerical computing |
| Plotly | Interactive charts and visualizations |
| Requests | HTTP requests for exchange-rate data |
| Kaggle API | Optional dataset download fallback |

See `requirements.txt` for the project's dependency list.

## Deployment

The application can be deployed to Streamlit Community Cloud from this repository.

- Repository: `Aryan-analytics-hub/CareerPulse`
- Branch: `main`
- Main file: `Dashboard.py`

Because the current repository includes `data/ai_job_dataset.csv`, Kaggle secrets are not required for the normal deployment. Kaggle credentials are only needed if the local CSV is absent and the loader must use its Kaggle fallback.

See [DEPLOYMENT.md](./DEPLOYMENT.md) for deployment instructions.

## Contributing

Suggestions and improvements are welcome. Before submitting changes:

1. Create a feature branch.
2. Make and test your changes.
3. Review the files staged for commit.
4. Include relevant documentation updates.

## Project team

- **Aryan Kumar** — Project Maintainer
- **Akash Paira** — Project Collaborator

## License and attribution

**Project code:** This repository retains the MIT License and original copyright notice for Mohammadreza Hendiani. See [LICENSE](./LICENSE).

**Original project:** [Man2Dev / Mohammadreza-Job-search](https://github.com/Man2Dev/streamlit-Job-search).

**Dataset:** The original project identifies the Kaggle dataset as CC0 1.0 Universal. Refer to the [Kaggle dataset page](https://www.kaggle.com/datasets/pratyushpuri/global-ai-job-market-trend-2025) for its current licensing and usage information.

## Acknowledgments

- Original project by Mohammadreza Hendiani.
- Dataset published by [Pratyush Puri on Kaggle](https://www.kaggle.com/pratyushpuri).
- [Streamlit](https://streamlit.io/) for the application framework.
- [Plotly](https://plotly.com/) for interactive visualizations.
- [ExchangeRate-API](https://www.exchangerate-api.com/) for exchange-rate data.
