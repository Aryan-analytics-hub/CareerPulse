# Kaggle Integration and Dataset Loading

This guide documents how the current CareerPulse code loads its dataset and how to configure Kaggle credentials if the local dataset file is unavailable.

## 1. Current project behaviour

CareerPulse loads data through `utils/data_loader.py`.

The loader follows this order:

1. Checks whether `data/ai_job_dataset.csv` exists.
2. If the file exists, returns its path and uses the local CSV. Kaggle authentication is not needed.
3. If the file is missing, tries Kaggle credentials from Streamlit secrets.
4. If Streamlit secrets are not configured, checks for a local Kaggle token at `~/.kaggle/kaggle.json`.
5. If credentials are available, downloads and extracts the configured dataset into `data/`.

The configured Kaggle dataset ID is:

```text
pratyushpuri/global-ai-job-market-trend-2025
```

**Current repository note:** `data/ai_job_dataset.csv` is already tracked in this repository. As long as that file is present, the loader uses it instead of contacting Kaggle.

## 2. Run the application locally

From the project root, run:

```powershell
streamlit run Dashboard.py
```

The local CSV is sufficient for the normal run. You do not need to create Kaggle credentials or a secrets file while the CSV is present.

## 3. Configure Kaggle credentials for fallback downloads

Use this section only if the local CSV is missing and you want the application to download the dataset from Kaggle.

First, create an API token from your Kaggle account settings. Kaggle provides a `kaggle.json` file containing your username and API key. Keep this file private.

### Option A: Local Kaggle token file

The loader checks this path:

```text
~/.kaggle/kaggle.json
```

On Windows, this normally resolves to:

```text
%USERPROFILE%\.kaggle\kaggle.json
```

If `kaggle.json` is in your Downloads folder, use PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.kaggle"
Copy-Item "$env:USERPROFILE\Downloads\kaggle.json" "$env:USERPROFILE\.kaggle\kaggle.json"
```

### Option B: Streamlit secrets

The loader also supports a Streamlit secrets file at:

```text
.streamlit/secrets.toml
```

Create the file yourself and add:

```toml
[kaggle]
username = "YOUR_KAGGLE_USERNAME"
key = "YOUR_KAGGLE_API_KEY"
```

Replace the placeholders with your own credentials. Do not commit this file or share its contents.

The current `.gitignore` includes entries for `kaggle.json` and `.streamlit/secrets.toml`. This helps prevent untracked local credential files from being added accidentally. It does not remove a file that has already been committed.

## 4. Deploy on Streamlit Community Cloud

The current GitHub repository for this project is:

```text
https://github.com/Aryan-analytics-hub/CareerPulse
```

When creating the Streamlit app, select that repository, use the `main` branch, and set the main file path to:

```text
Dashboard.py
```

The repository currently contains `data/ai_job_dataset.csv`, so the deployed app can use that file without Kaggle credentials.

If you later deploy a version that does not include the CSV, add Kaggle credentials through the Streamlit Community Cloud app's **Secrets** settings, using the same TOML structure:

```toml
[kaggle]
username = "YOUR_KAGGLE_USERNAME"
key = "YOUR_KAGGLE_API_KEY"
```

Do not put real credentials in Python source files, documentation, or a public GitHub repository.

Useful documentation:
- [Streamlit Community Cloud secrets](https://docs.streamlit.io/streamlit-community-cloud/get-started/deploy-an-app/connect-to-data-sources/secrets-management)
- [Kaggle API documentation](https://www.kaggle.com/docs/api)

## 5. What the loader does after obtaining the CSV

After the CSV is available, `load_dataset()`:

- Reads the CSV with pandas.
- Converts `salary_usd` to a numeric value.
- Converts `posting_date` to a datetime value.
- Drops rows where `salary_usd` or `posting_date` is missing.
- Derives `work_type` from `remote_ratio`:
  - `0` → `On-site`
  - `100` → `Remote`
  - Other values → `Hybrid`
  - Missing values → `Unknown`

The loaded dataset is cached using:

```python
@st.cache_data(ttl=3600)
```

The one-hour TTL applies to the cached result of `load_dataset()`. It does **not** mean that Kaggle is automatically contacted to download a fresh CSV every hour.

## 6. Dataset and Git tracking

The current repository tracks these data files:

```text
data/ai_job_dataset.csv
data/legalcode.txt
```

The current `.gitignore` does not ignore the entire `data/` directory or all CSV files. The CSV is intentionally present in the repository at this point.

To inspect tracked data files:

```powershell
git ls-files .\data\
```

To inspect whether a particular file is ignored:

```powershell
git check-ignore -v .\path\to\file
```

Remember:
- `.gitignore` affects files that are not already tracked.
- Adding a tracked file to `.gitignore` does not remove it from Git history or stop tracking it.
- Review `git status --short` before committing.
- Prefer adding only the files you intend to commit rather than using `git add .` without reviewing the changes.

If a Kaggle API key is ever committed or exposed, revoke that token in Kaggle and create a new one. Removing the file in a later commit does not erase it from earlier Git history.

## 7. Updating the dataset

The loader does not schedule automatic Kaggle downloads.

To update the data, replace `data/ai_job_dataset.csv` with a newer compatible CSV, keeping the expected path and filename. Check that the replacement has the columns expected by the dashboard, then test the app.

If you specifically want to test the Kaggle fallback, move the local CSV out of `data/` and ensure one of the credential methods in Section 3 is configured. Restore the local file afterwards if you want to continue using the repository copy.

## 8. Troubleshooting

### Dataset file is missing

- Check that `data/ai_job_dataset.csv` exists.
- Check that you launched Streamlit from the project root.
- If you intend to use Kaggle fallback, configure credentials using Section 3.

### Kaggle credentials are not found

- For the local token option, check `%USERPROFILE%\.kaggle\kaggle.json`.
- For Streamlit secrets, check `.streamlit/secrets.toml` and confirm it has a `[kaggle]` section with `username` and `key`.
- Do not paste your API key into chat, source code, or public documentation.

### Kaggle reports an authentication or permission error

- Confirm that the Kaggle token is valid.
- Confirm that the Kaggle account can access the configured dataset.
- If necessary, create a new API token in Kaggle account settings.

### The app keeps using the local CSV

That is expected. The loader checks for `data/ai_job_dataset.csv` before attempting Kaggle authentication. To exercise the fallback path, temporarily move the local CSV and configure credentials.

### The dataset does not refresh after one hour

The one-hour setting is a Streamlit cache TTL, not a download schedule. Replace the local CSV when you want to use an updated dataset.

## 9. Related project files

- `utils/data_loader.py` — dataset loading, Kaggle fallback, and data preparation.
- `KAGGLE_SETUP.md` — quick setup instructions.
- `DEPLOYMENT.md` — deployment guidance.

**Note:** This repository does not currently contain `setup_secrets.py`, `verify_setup.py`, or `.streamlit/secrets.toml.example`. This guide does not rely on those files.
