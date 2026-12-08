# Kaggle Dataset Setup Guide

This guide explains how CareerPulse loads its job-market dataset and how to configure Kaggle access when the local CSV is unavailable.

## 1. How CareerPulse currently loads data

CareerPulse uses the shared loader in `utils/data_loader.py`.

The loader follows this order:

1. It checks for `data/ai_job_dataset.csv`.
2. If that file exists, it uses the local CSV. Kaggle authentication is not required.
3. If the file is missing, it attempts to download the dataset from Kaggle using configured credentials.
4. It reads the CSV and prepares the data for the dashboard.

The configured Kaggle dataset is:

```text
pratyushpuri/global-ai-job-market-trend-2025
```

**Important:** The repository currently contains `data/ai_job_dataset.csv`. Therefore, a normal run uses the committed local dataset rather than downloading it from Kaggle.

## 2. Run CareerPulse locally

From the project root, activate your virtual environment if it is not already active, then run:

```powershell
streamlit run Dashboard.py
```

If `data/ai_job_dataset.csv` exists, no Kaggle token is needed for this run.

## 3. Configure Kaggle credentials (fallback only)

Configure credentials if you remove or do not have the local CSV and want the loader to retrieve it from Kaggle.

You need a Kaggle account and an API token. On Kaggle, open **Settings** and create a new API token. Kaggle downloads a file named `kaggle.json`.

Do not share the contents of `kaggle.json` or paste your API key into source code.

### Option A: Kaggle's local credentials file

On Windows, place `kaggle.json` in:

```text
%USERPROFILE%\.kaggle\kaggle.json
```

For example, if the file is in your Downloads folder, you can use PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.kaggle"
Copy-Item "$env:USERPROFILE\Downloads\kaggle.json" "$env:USERPROFILE\.kaggle\kaggle.json"
```

The loader checks this location when Streamlit secrets are not configured.

### Option B: Streamlit secrets

The loader also supports Streamlit secrets. Create a local file at:

```text
.streamlit/secrets.toml
```

Add your own Kaggle credentials in this format:

```toml
[kaggle]
username = "YOUR_KAGGLE_USERNAME"
key = "YOUR_KAGGLE_API_KEY"
```

Replace the placeholders with your own values. Do not commit this file.

The repository's `.gitignore` includes `.streamlit/secrets.toml` and `kaggle.json`. However, `.gitignore` does not remove a secret file that has already been committed, so always check Git status before publishing changes.

## 4. Deploying on Streamlit Community Cloud

The repository to select for this project is:

```text
https://github.com/Aryan-analytics-hub/CareerPulse
```

Use `Dashboard.py` as the app's main file.

The current repository includes `data/ai_job_dataset.csv`, so the deployed app can load that local file without Kaggle credentials. If you later deploy a version without the CSV, add the Kaggle credentials through the app's Streamlit Community Cloud **Secrets** settings using the same TOML structure:

```toml
[kaggle]
username = "YOUR_KAGGLE_USERNAME"
key = "YOUR_KAGGLE_API_KEY"
```

Do not put credentials in `Dashboard.py`, another tracked source file, or a public repository.

For deployment-specific instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md) and the [Streamlit secrets documentation](https://docs.streamlit.io/streamlit-community-cloud/get-started/deploy-an-app/connect-to-data-sources/secrets-management).

## 5. Dataset and Git notes

The current repository tracks these files:

- `data/ai_job_dataset.csv`
- `data/legalcode.txt`

The CSV is therefore part of the repository; it is not automatically excluded by the current `.gitignore`.

Before committing or pushing, review the exact files that Git will include:

```powershell
git status --short
git ls-files .\data\
```

Do not assume that a file is ignored just because it contains data or credentials. Check it explicitly:

```powershell
git check-ignore -v .\path\to\file
```

Also remember that adding a path to `.gitignore` does not untrack a file that is already committed.

## 6. Updating or replacing the dataset

The loader does not automatically download a fresh Kaggle dataset every hour.

`load_dataset()` uses Streamlit's `@st.cache_data(ttl=3600)` decorator. This means the cached, processed result expires after one hour. It does **not** mean that the Kaggle source dataset is downloaded again every hour. The loader checks for the local CSV first each time it needs to load the source file.

To update the dataset, replace `data/ai_job_dataset.csv` with the updated CSV, keeping the expected filename and compatible columns. Review the changes before committing them.

If you intentionally want to test the Kaggle fallback, temporarily move the local CSV out of `data/` and make sure one of the credential methods in Section 3 is configured. Restore the CSV after the test if you still want to keep using the repository's local copy.

## 7. Troubleshooting

### The dashboard cannot find the dataset

- Confirm that `data/ai_job_dataset.csv` exists.
- Check that the filename and folder match exactly.
- If you are deliberately using the Kaggle fallback, confirm that your credentials are configured in one of the supported locations.

### Kaggle authentication fails

- Confirm that `kaggle.json` is in `%USERPROFILE%\.kaggle\`.
- Or confirm that `.streamlit/secrets.toml` contains a `[kaggle]` section with `username` and `key`.
- Check that the Kaggle token is valid and that you have access to the specified dataset.

### The app continues to use the local CSV

That is expected when `data/ai_job_dataset.csv` exists. The loader checks for this file before attempting Kaggle authentication.

### The data does not appear to refresh

The one-hour cache applies to the processed data returned by `load_dataset()`. It is not a scheduled Kaggle download. Replace the local CSV if you need to use a newer dataset.

## 8. Additional resources

- [Deployment guide](./DEPLOYMENT.md)
- [Kaggle API documentation](https://www.kaggle.com/docs/api)
- [Streamlit secrets documentation](https://docs.streamlit.io/streamlit-community-cloud/get-started/deploy-an-app/connect-to-data-sources/secrets-management)

---

**Need help?** Review `utils/data_loader.py` to see the exact dataset-loading and credential-handling logic.
