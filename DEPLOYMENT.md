# Deployment Guide — CareerPulse

This guide describes how to deploy the current CareerPulse application to Streamlit Community Cloud.

## Prerequisites

- A GitHub account with access to the CareerPulse repository
- A Streamlit Community Cloud account
- The project files committed to the repository

A Kaggle account and API token are only needed if the local dataset file is missing and the application must use its Kaggle download fallback.

## 1. Confirm the repository

The current project repository is:

```text
https://github.com/Aryan-analytics-hub/CareerPulse
```

The main Streamlit entry point is:

```text
Dashboard.py
```

## 2. Understand the dataset requirement

The current repository tracks:

```text
data/ai_job_dataset.csv
```

The data loader in `utils/data_loader.py` checks for this file first. When it exists, the application uses the local CSV and does not need Kaggle credentials.

If the local CSV is absent, the loader attempts to download the configured Kaggle dataset:

```text
pratyushpuri/global-ai-job-market-trend-2025
```

For that fallback, it supports either:
- Streamlit secrets containing a `[kaggle]` section with `username` and `key`; or
- A local Kaggle credentials file at `~/.kaggle/kaggle.json`.

## 3. Test the application locally

From the project root, activate the project's virtual environment if needed, then run:

```powershell
streamlit run Dashboard.py
```

Check that the dashboard loads and that the pages work. With the committed local CSV present, this test does not require Kaggle credentials.

## 4. Review Git changes before pushing

Before deployment, inspect the files that are changed or staged:

```powershell
git status --short
git diff --check
```

Review the actual file list before staging. Add only the files you intend to publish, rather than automatically staging every change.

For example, to stage a specific documentation file:

```powershell
git add .\DEPLOYMENT.md
```

Then review the staged changes:

```powershell
git diff --cached --stat
git diff --cached
```

Commit and push only after you have checked the staged content:

```powershell
git commit -m "Update deployment documentation"
git push origin main
```

Do not commit `kaggle.json` or `.streamlit/secrets.toml`. The current `.gitignore` contains entries for these paths. Note that `.gitignore` does not remove files that are already tracked.

## 5. Create the Streamlit Community Cloud app

1. Open [Streamlit Community Cloud](https://share.streamlit.io/).
2. Sign in using the GitHub account that can access the repository.
3. Choose **New app**.
4. Select the repository `Aryan-analytics-hub/CareerPulse`.
5. Select the `main` branch.
6. Set **Main file path** to `Dashboard.py`.
7. Deploy the app.

Streamlit Community Cloud installs the Python dependencies declared in `requirements.txt` during deployment.

## 6. Configure Streamlit secrets only if required

Because the repository currently contains `data/ai_job_dataset.csv`, the deployed application can use that local file without Kaggle credentials.

If you later deploy without the CSV and need the Kaggle fallback:

1. Open the app's settings in Streamlit Community Cloud.
2. Open the **Secrets** section.
3. Add the following TOML structure with your own Kaggle values:

```toml
[kaggle]
username = "YOUR_KAGGLE_USERNAME"
key = "YOUR_KAGGLE_API_KEY"
```

4. Save the secrets and allow the app to restart.

Never put real credentials in source code, documentation, or a public Git repository. Do not paste API keys into chat.

See the [Streamlit secrets documentation](https://docs.streamlit.io/streamlit-community-cloud/get-started/deploy-an-app/connect-to-data-sources/secrets-management).

## 7. Verify the deployed application

After deployment:

- Open the app URL provided by Streamlit.
- Confirm the dashboard loads.
- Check the Search Jobs page and other navigation.
- Test the filters and CSV export.
- If the app fails, inspect the deployment logs in Streamlit Community Cloud.

The app's data loader displays an error in the app if loading or processing the dataset fails. The loader's Kaggle fallback is only used when the local CSV is not present.

## 8. Data caching and updates

The `load_dataset()` function uses:

```python
@st.cache_data(ttl=3600)
```

This caches the processed data for up to one hour. It does **not** mean that the app automatically downloads a new dataset from Kaggle every hour.

To update the dataset, replace `data/ai_job_dataset.csv` with a compatible updated CSV, test the application, and commit the data change if you intend to publish it. The loader expects the local file at that exact path.

## 9. Troubleshooting

### App cannot find or load the dataset

- Confirm that `data/ai_job_dataset.csv` exists in the deployed repository.
- Confirm the filename and directory are correct.
- Check the Streamlit app logs for the underlying error.
- If you intentionally deploy without the local CSV, configure Kaggle credentials as described in Section 6.

### Kaggle credentials are not found

This matters only when the local CSV is missing. Confirm that either:
- Streamlit secrets contain `[kaggle]`, `username`, and `key`; or
- The local environment has `~/.kaggle/kaggle.json`.

### Kaggle reports an authentication or permission error

- Confirm that the API token is valid.
- Confirm that the Kaggle account can access the configured dataset.
- If necessary, create a new token in Kaggle account settings.

### The app does not show updated data

The cache TTL is one hour, but the source CSV is not automatically refreshed. Replace the local CSV with the intended version and redeploy the change.

## 10. Security checklist

**Do:**
- Keep Kaggle credentials out of source code and Git.
- Use Streamlit secrets for Kaggle credentials in a cloud deployment when the fallback is needed.
- Review `git status --short` and staged changes before committing.
- Check whether sensitive files are tracked, not only whether they are ignored.

**Don't:**
- Commit `kaggle.json`.
- Commit `.streamlit/secrets.toml`.
- Hardcode API keys in Python files.
- Assume `.gitignore` removes files that have already been committed.

If a Kaggle API key is exposed, revoke it in Kaggle and create a replacement. Deleting the file in a later commit does not erase earlier Git history.

## 11. Cost and external services

The project uses GitHub for source control, Streamlit Community Cloud for hosting, and Kaggle as an optional dataset download source. Pricing, usage limits, and service availability can change; check each provider's current terms before deployment.

## Related files

- `Dashboard.py` — main Streamlit application.
- `utils/data_loader.py` — local CSV loading and Kaggle fallback.
- `requirements.txt` — Python dependencies.
- `KAGGLE_SETUP.md` — Kaggle setup reference.
- `README_KAGGLE_INTEGRATION.md` — details of dataset loading and credential handling.
