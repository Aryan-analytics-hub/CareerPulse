# Architecture: CareerPulse Data Loading and Application Flow

This document describes the implementation currently present in the
CareerPulse repository.

## 1. Repository Structure

``` text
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
├── requirements.txt
├── .gitignore
├── README.md
├── ARCHITECTURE.md
├── KAGGLE_SETUP.md
├── README_KAGGLE_INTEGRATION.md
├── DEPLOYMENT.md
└── LICENSE
```

The repository also contains Git metadata and the local Python virtual
environment on the developer's machine. The virtual environment is
excluded from Git.

### Important repository facts

-   `data/ai_job_dataset.csv` is committed to the repository.
-   `data/legalcode.txt` is also committed to the repository.
-   `.streamlit/config.toml` contains Streamlit theme and server
    configuration.
-   The repository does not currently contain `setup_secrets.py`,
    `verify_setup.py`, or `.streamlit/secrets.toml.example`.
-   The current `.gitignore` excludes `kaggle.json` and
    `.streamlit/secrets.toml`, but it does **not** exclude the lowercase
    `data/` directory.

## 2. Application Components

### `Dashboard.py`

The main Streamlit dashboard. It loads the dataset through the shared
data-loading utility and presents dashboard visualizations.

### `pages/01_Search_Jobs.py`

The Search Jobs page. It uses the shared data loader and provides
job-search filters and CSV export.

### `pages/02_About.py`

The About page. It describes CareerPulse, the dataset, and the project.

### `utils/data_loader.py`

The shared data-loading module. It checks for a local CSV first. If the
CSV is not available, it attempts to retrieve the dataset from Kaggle
using configured credentials.

### `data/ai_job_dataset.csv`

The dataset currently used by the application. It is committed to the
Git repository, so it is available when the repository is deployed.

### `.streamlit/config.toml`

Contains the Streamlit theme and server settings. It does not contain
Kaggle credentials.

## 3. Data Loading Architecture

CareerPulse uses a **local-CSV-first, Kaggle-fallback** approach.

``` text
                 CareerPulse starts
                         |
                         v
             Dashboard / Search Jobs page
                         |
                         v
             utils/data_loader.py
                         |
                         v
          Check data/ai_job_dataset.csv
                  /             \
              Exists           Missing
                |                 |
                v                 v
         Return local path   Check credentials
                |             /          \
                |       Streamlit       ~/.kaggle/
                |        secrets        kaggle.json
                |             \          /
                |              v        v
                |             Authenticate
                |                   |
                |                   v
                |            Download dataset
                |              and unzip it
                |                   |
                +-------------------+
                         |
                         v
                  Read CSV file
                         |
                         v
                Prepare and clean data
                         |
                         v
                 Cache loaded data
                         |
                         v
                 Return DataFrame
```

### Loading sequence

1.  A page calls `load_dataset()` from `utils/data_loader.py`.
2.  The loader checks whether `data/ai_job_dataset.csv` exists.
3.  If the file exists, the loader returns its path and does not make a
    Kaggle API request.
4.  If the file is missing, the loader checks for Kaggle credentials.
5.  If Streamlit secrets contain a `[kaggle]` section, the loader reads
    the username and key from that section.
6.  Otherwise, it checks for `~/.kaggle/kaggle.json`.
7.  If credentials are available, the Kaggle API authenticates and
    downloads the configured dataset into `data/`, extracting the
    downloaded archive.
8.  The CSV is read into a Pandas DataFrame and prepared for use by the
    application.

**Current deployment implication:** because `data/ai_job_dataset.csv` is
committed to the repository, the normal application startup can use that
file directly. Kaggle authentication is only needed if the local CSV is
absent.

## 4. Kaggle Configuration

The configured dataset identifier is:

``` text
pratyushpuri/global-ai-job-market-trend-2025
```

The data loader supports two credential locations.

### Option A: Streamlit secrets

The data loader reads these values when a `kaggle` section is available
in `st.secrets`:

``` toml
[kaggle]
username = "your_kaggle_username"
key = "your_kaggle_api_key"
```

For a hosted Streamlit deployment, configure the values through the
app's Secrets settings. Do not commit actual credentials to GitHub.

### Option B: Local Kaggle credentials

For local development, the data loader checks for:

``` text
~/.kaggle/kaggle.json
```

The file must be created using Kaggle's account/API instructions. The
project does not currently include an automated `setup_secrets.py`
helper.

### Credential handling note

When Streamlit secrets are used, the current loader assigns the username
and key to the `KAGGLE_USERNAME` and `KAGGLE_KEY` environment variables
for Kaggle API authentication. The code does not explicitly remove those
environment variables after the download. Do not describe them as being
automatically cleared.

## 5. Data Preparation

After the CSV is loaded, the data loader performs the following
preparation:

-   Converts `salary_usd` to a numeric value.
-   Converts `posting_date` to a datetime value.
-   Drops rows that are missing `salary_usd` or `posting_date`.
-   Creates `work_type` from `remote_ratio` when that field is
    available:
    -   `0` → `On-site`
    -   `100` → `Remote`
    -   Other values → `Hybrid`
    -   Missing values → `Unknown`
-   If `remote_ratio` is not available, `work_type` is set to `Unknown`.

The prepared DataFrame is returned to the dashboard and Search Jobs
page.

## 6. Caching

The `load_dataset()` function uses Streamlit's data cache:

``` python
@st.cache_data(ttl=3600)
```

The cache time-to-live is 3,600 seconds (one hour). This caches the
result of the data-loading function. It does not mean that Kaggle is
contacted every hour: when the local CSV exists, the loader uses the
local file path rather than downloading from Kaggle.

## 7. Git and Configuration

The current `.gitignore` includes exclusions for:

``` gitignore
kaggle.json
.streamlit/secrets.toml
.venv
__pycache__/
```

It also contains the entry `Data/archive.zip` with an uppercase `D`.

The current repository tracks these files:

``` text
data/ai_job_dataset.csv
data/legalcode.txt
```

Therefore, the statement that `.gitignore` excludes the entire lowercase
`data/` directory would be incorrect.

A `.gitignore` rule only prevents untracked matching files from being
added; it does not automatically remove files that are already tracked
by Git.

## 8. Security Notes

The project uses the following practices:

-   Kaggle credentials are not hardcoded in the data-loading source
    code.
-   The `.gitignore` excludes the expected local Kaggle credential file
    and Streamlit secrets file.
-   The Streamlit configuration file contains presentation and server
    settings, not Kaggle credentials.
-   The application uses the Kaggle API's authentication mechanism when
    it needs to download the dataset.

These points describe the repository and code configuration. They should
not be interpreted as a guarantee that every secret is encrypted, that
credentials are never present in process memory, or that environment
variables are cleared after use.

Before publishing changes, review Git status and ensure that no
credential files or secret values are staged.

## 9. Error Handling

The data loader handles exceptions during the Kaggle
download/authentication path by displaying an error and setup guidance
in the Streamlit app, then returning `None`.

If the dataset path is available, `load_dataset()` attempts to read and
prepare the CSV. If loading or preparation fails, it displays an error
and returns `None`.

The current implementation does not provide a separate
setup-verification script or an automated secrets-generation script.

## 10. Running CareerPulse Locally

Activate the project's virtual environment, then run:

``` powershell
streamlit run Dashboard.py
```

The application opens in the browser using Streamlit's local server.

## 11. Summary

The current CareerPulse implementation has these characteristics:

-   The dashboard and Search Jobs page share `utils/data_loader.py`.
-   The loader checks the local CSV before attempting Kaggle
    authentication.
-   The CSV is currently committed to the repository.
-   Kaggle API download is a fallback for when the local CSV is
    unavailable.
-   The loader prepares selected columns and caches the resulting
    DataFrame for one hour.
-   Kaggle credentials can be supplied through Streamlit secrets or the
    local `~/.kaggle/kaggle.json` file.
-   The architecture documentation reflects the current repository
    rather than describing setup scripts or security behaviour that are
    not implemented.

------------------------------------------------------------------------

*Architecture documentation for CareerPulse.*
