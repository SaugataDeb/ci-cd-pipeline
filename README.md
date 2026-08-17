# Simple GDA Databricks CI/CD Project

This learning project trains a small GDA engagement model, logs it with MLflow,
registers it in Unity Catalog, optionally deploys it to Model Serving, and promotes
the same Databricks job through dev, stage and prod using GitHub Actions and a
Service Principal.

## Project flow

```text
Git push -> GitHub Actions -> pytest -> bundle validate -> bundle deploy
-> Databricks Job -> MLflow -> Unity Catalog -> Model Serving
```

## Files

```text
.
├── .github/workflows/deploy.yml
├── resources/gda_job.yml
├── src/train_and_deploy.py
├── tests/test_model.py
├── databricks.yml
└── requirements.txt
```

## 1. Test locally

### VS Code setup

1. Extract the project and open VS Code.
2. Select **File > Open Folder** and choose `simple-gda-databricks-cicd`.
3. Install the extensions recommended by VS Code.
4. Open **Terminal > New Terminal**.
5. Run:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

On Windows PowerShell, activate with:

```powershell
.venv\Scripts\Activate.ps1
```

If VS Code does not select the environment automatically:

1. Press `Cmd+Shift+P` on macOS or `Ctrl+Shift+P` on Windows.
2. Select **Python: Select Interpreter**.
3. Choose `.venv/bin/python` on macOS/Linux or `.venv\Scripts\python.exe` on Windows.

### Run through VS Code

- Press `Cmd+Shift+P` / `Ctrl+Shift+P`.
- Select **Tasks: Run Task**.
- Run `GDA: Run tests`.
- Run `GDA: Train locally`.
- Run `GDA: Start MLflow UI`.
- Open `http://127.0.0.1:5000`.

To debug training, open **Run and Debug** and select `GDA: Train locally`.

Run the complete training flow locally:

```bash
python src/train_and_deploy.py \
  --mode local \
  --catalog local \
  --schema models \
  --endpoint-name local-not-used \
  --deploy-endpoint false
```

Open the local MLflow UI:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
```

Then visit `http://127.0.0.1:5000`. You will see the run, parameters,
`training_roc_auc`, model input example and model artifact. Local mode deliberately
does not register a Unity Catalog model or create a serving endpoint because those
features require an Azure Databricks workspace.

## 2. Create Azure Databricks resources

Create these once:

1. Three workspaces or three deployment targets: dev, stage and prod.
2. Unity Catalog catalogs: `gda_dev`, `gda_stage`, `gda_prod`.
3. A `models` schema in each catalog.
4. A cluster that the deployment SPN can use.
5. A Databricks Service Principal present in all environments.

Example SQL:

```sql
CREATE CATALOG IF NOT EXISTS gda_dev;
CREATE SCHEMA IF NOT EXISTS gda_dev.models;
```

Grant the SPN only the permissions it requires: workspace access, cluster use,
job management, `USE CATALOG`, `USE SCHEMA` and model creation/management.

## 3. Configure GitHub environments

Create GitHub environments named:

- `dev`
- `stage`
- `prod`

Add these secrets to each environment:

```text
DATABRICKS_HOST
DATABRICKS_CLIENT_ID
DATABRICKS_CLIENT_SECRET
DATABRICKS_CLUSTER_ID
```

Add these environment variables:

| Environment | `DATABRICKS_CATALOG` | `DATABRICKS_SCHEMA` | `MODEL_ENDPOINT` |
|---|---|---|---|
| dev | `gda_dev` | `models` | `gda-engagement-dev` |
| stage | `gda_stage` | `models` | `gda-engagement-stage` |
| prod | `gda_prod` | `models` | `gda-engagement-prod` |

Protect the prod environment with a required reviewer.

## 4. Branch promotion

```text
develop branch -> dev
stage branch   -> stage
main branch    -> prod after approval
```

## 5. Run Bundle commands manually

```bash
databricks bundle validate -t dev \
  --var="cluster_id=<cluster-id>" \
  --var="catalog=gda_dev" \
  --var="schema=models" \
  --var="endpoint_name=gda-engagement-dev"

databricks bundle deploy -t dev \
  --var="cluster_id=<cluster-id>" \
  --var="catalog=gda_dev" \
  --var="schema=models" \
  --var="endpoint_name=gda-engagement-dev"

databricks bundle run -t dev gda_model_pipeline
```

## 6. Enable Model Serving

The job defaults to registering the model without creating a serving endpoint.
After you have reviewed Azure Model Serving cost, change this bundle variable:

```yaml
deploy_endpoint: "true"
```

For the first learning run, keep it `false`, verify the MLflow run and Unity
Catalog model, and create the endpoint manually from the Databricks Serving UI.

## Interview explanation

> GitHub Actions runs tests and validates the Declarative Automation Bundle. It
> authenticates using a Service Principal rather than a user token. The same bundle
> is deployed across dev, stage and prod using environment-specific catalog, schema,
> cluster and endpoint values. The Databricks Job logs the model and metrics in
> MLflow, registers a version in Unity Catalog and optionally updates a Model Serving
> endpoint. GitHub environment approval protects the production deployment.

Databricks Asset Bundles are now named Declarative Automation Bundles, but the
CLI still uses `databricks bundle`.
# ci-cd-pipeline
# ci-cd-pipeline
