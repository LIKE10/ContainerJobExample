# ContainerJobExample

A collection of .NET Worker Services packaged as Docker containers and deployed to **Azure Container Apps Jobs**. Each example demonstrates a different job trigger type and ships structured logs to **Application Insights** via Serilog.

| Example | Trigger | Description |
|---------|---------|-------------|
| **ManualExample** | Manual | Triggered on-demand via the Azure Portal or CLI |
| **ScheduledExample** | Schedule (cron) | Triggered automatically on a recurring cron schedule |

---

## Project Structure

```
ContainerJobExample/
├── ContainerJobExample.slnx         # Solution file
├── DEPLOYMENT-GUIDE.md              # Layered Bicep deployment steps and required permissions
├── deploymentartifacts.md           # Azure resources and deployment topology
├── infra/
│   ├── acr.bicep                    # Azure Container Registry and its resource group
│   ├── prereqs.bicep                # Managed identity, AcrPull role, Log Analytics, App Insights, Container Apps Env
│   ├── container-job.bicep          # A single Container App Job (used by CI/CD)
│   ├── main.bicep                   # All-in-one alternative – monitoring, Container Apps Env, both Jobs
│   ├── *.bicepparam                 # Parameter files (shared values in global/dev-defaults/prod-defaults)
│   └── modules/                     # Modules used by the templates above
├── src/
│   ├── ManualExample/
│   │   ├── ManualExample.csproj     # .NET 10 Worker Service project
│   │   ├── Dockerfile               # Multi-stage Docker build for ManualExample
│   │   ├── Program.cs               # Host setup with Serilog + Application Insights
│   │   └── Worker.cs                # BackgroundService that runs the manual job logic
│   └── ScheduledExample/
│       ├── ScheduledExample.csproj  # .NET 10 Worker Service project
│       ├── Dockerfile               # Multi-stage Docker build for ScheduledExample
│       ├── Program.cs               # Host setup with Serilog + Application Insights
│       └── Worker.cs                # BackgroundService that runs the scheduled job logic
└── .github/
    └── workflows/
        ├── deploy.yml               # CI/CD: build → containerize → deploy (both examples)
        └── validate-bicep.yml       # Bicep lint and build on infra/ changes
```

---

## Prerequisites

| Tool | Minimum version |
|------|----------------|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0 |
| [Docker](https://www.docker.com/) | any recent version |
| [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) | 2.60+ |
| [Bicep CLI](https://learn.microsoft.com/azure/azure-resource-manager/bicep/install) | 0.27+ |

An **Azure subscription** is also required. You can deploy the Azure Container Registry and its dedicated resource group with [infra/acr.bicep](infra/acr.bicep).

---

## Configuration

### Bicep parameters (`infra/main.bicepparam`)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `appName` | `containerjobexample` | Base name used to derive all Azure resource names |
| `location` | `canadacentral` | Azure region for all resources |
| `scheduledJobCron` | `0 0 * * *` | Cron expression for the scheduled job (default: daily at midnight UTC) |

`location` and the required `environmentTags` come from `infra/global.bicepparam`. The following parameters are **not** stored in the param file and must be supplied at deploy time:

| Parameter | Description |
|-----------|-------------|
| `manualContainerImage` | Full image reference for the manual job, e.g. `myacr.azurecr.io/manualexample:run-123` |
| `scheduledContainerImage` | Full image reference for the scheduled job, e.g. `myacr.azurecr.io/scheduledexample:run-123` |
| `containerRegistryServer` | ACR login server, e.g. `myacr.azurecr.io` |
| `managedIdentityResourceId` | Full resource ID of a pre-existing user-assigned managed identity that has `acrPull` permissions on the registry |

### Optional: select a specific user-assigned managed identity

The worker apps support an optional `AZURE_CLIENT_ID` environment variable:

- If `AZURE_CLIENT_ID` is not set, the app uses the default runtime managed identity.
- If `AZURE_CLIENT_ID` is set, the app authenticates with that specific user-assigned managed identity.

Jobs deployed with `container-job.bicep` (including by CI/CD) set this automatically. Jobs deployed with `main.bicep` do not; set it on both if you need to pin the identity explicitly:

```bash
az containerapp job update \
  --name <appName>-manual-job \
  --resource-group <your-resource-group> \
  --set-env-vars AZURE_CLIENT_ID=<user-assigned-managed-identity-client-id>

az containerapp job update \
  --name <appName>-scheduled-job \
  --resource-group <your-resource-group> \
  --set-env-vars AZURE_CLIENT_ID=<user-assigned-managed-identity-client-id>
```

### GitHub Actions secrets

Configure the following secrets in **Settings → Secrets and variables → Actions** on the repository:

| Secret | Description |
|--------|-------------|
| `AZURE_CLIENT_ID` | Client ID of the identity used by `azure/login` (OIDC) |
| `AZURE_TENANT_ID` | Azure tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `AZURE_RESOURCE_GROUP` | Target resource group name |
| `ACR_NAME` | ACR resource name (without `.azurecr.io`) |
| `ACR_LOGIN_SERVER` | ACR login server, e.g. `myacr.azurecr.io` |
| `CONTAINER_APPS_ENVIRONMENT_ID` | Full resource ID of the Container Apps Environment |
| `APP_INSIGHTS_CONNECTION_STRING` | Application Insights connection string |

The deploy job runs in the `production` GitHub environment. The managed identity name (`containerjobexampler-id`) and job names are set directly in `deploy.yml`.

---

## Local Development

```bash
# Restore and run ManualExample locally
dotnet restore src/ManualExample/ManualExample.csproj
dotnet run --project src/ManualExample/ManualExample.csproj

# Restore and run ScheduledExample locally
dotnet restore src/ScheduledExample/ScheduledExample.csproj
dotnet run --project src/ScheduledExample/ScheduledExample.csproj
```

### Build & run the Docker images locally

```bash
# ManualExample
docker build --tag manualexample:local src/ManualExample
docker run --rm manualexample:local

# ScheduledExample
docker build --tag scheduledexample:local src/ScheduledExample
docker run --rm scheduledexample:local
```

---

## Infrastructure Deployment (manual)

Create the dedicated ACR resource group and registry first:

```powershell
az deployment sub create `
  --location canadacentral `
  --template-file infra/acr.bicep `
  --parameters infra/acr.bicepparam
```

Then deploy prerequisites (managed identity, role assignment, and shared resources):

```powershell
az deployment sub create `
  --location canadacentral `
  --template-file infra/prereqs.bicep `
  --parameters infra/prereqs.bicepparam `
```

Then push your images and deploy each job with `infra/container-job.bicep` (see [Deploying the images](#deploying-the-images) and [DEPLOYMENT-GUIDE.md](DEPLOYMENT-GUIDE.md)).

Alternatively, `infra/main.bicep` deploys its own monitoring resources, environment, and both jobs into an existing resource group:

```powershell
az deployment group create `
  --resource-group <your-resource-group> `
  --template-file infra/main.bicep `
  --parameters infra/main.bicepparam `
  --parameters `
      manualContainerImage="<acr>.azurecr.io/manualexample:<tag>" `
      scheduledContainerImage="<acr>.azurecr.io/scheduledexample:<tag>" `
      containerRegistryServer="<acr>.azurecr.io" `
      managedIdentityResourceId="<managed-identity-resource-id>" `
```

---

## CI/CD Pipeline

The workflow at `.github/workflows/deploy.yml` is triggered manually (`workflow_dispatch`) and runs three sequential jobs:

1. **Build** – restores and publishes both .NET projects, uploads the artifacts.
2. **Containerize** – builds Docker images for both examples (tagged with the GitHub run ID) and saves them as artifacts.
3. **Deploy** – logs in to Azure and ACR, pushes both images, deploys `infra/container-job.bicep` once per job (`manualcontainer-job` and `scheduledcontainer-job`), then updates both Container App Jobs to use the new images.

A separate workflow, `validate-bicep.yml`, lints and builds the Bicep templates on pushes and pull requests that change `infra/`.

---

## Deploying the images

# Login to ACR
```powershell
az acr login --name containerjobtstacr --resource-group containerjobtstacr-rg
```

# Build and push images
```powershell
docker build -t containerjobtstacr.azurecr.io/manualexample:latest src/ManualExample
docker build -t containerjobtstacr.azurecr.io/scheduledexample:latest src/ScheduledExample
docker push containerjobtstacr.azurecr.io/manualexample:latest
docker push containerjobtstacr.azurecr.io/scheduledexample:latest
```

# Deploy jobs

`container-job.bicepparam` contains placeholders for the environment ID and connection string, so set them first:

```powershell
$ContainerAppsEnvironmentId = "<container-apps-environment-resource-id>"
$AppInsightsConnString      = "<application-insights-connection-string>"

az deployment group create `
  --resource-group containerjobtst-rg `
  --template-file infra/container-job.bicep `
  --parameters infra/container-job.bicepparam `
  --parameters containerImage='containerjobtstacr.azurecr.io/manualexample:latest' `
  --parameters jobName='containermanual-job' `
  --parameters containerName='manualcontainer' `
  --parameters containerAppsEnvironmentId="$ContainerAppsEnvironmentId" `
  --parameters appInsightsConnectionString="$AppInsightsConnString" `

az deployment group create `
  --resource-group containerjobexampler-rg `
  --template-file infra/container-job.bicep `
  --parameters infra/container-job.bicepparam `
  --parameters containerImage='containerjobexampleacr.azurecr.io/scheduledexample:latest' `
  --parameters triggerType='Schedule' `
  --parameters jobName='containerscheduled-job' `
  --parameters containerName='scheduledcontainer' `
  --parameters containerAppsEnvironmentId="$ContainerAppsEnvironmentId" `
  --parameters appInsightsConnectionString="$AppInsightsConnString" `

```

## Running the Jobs

The commands below use the `main.bicep` job names. Substitute your own names if you used `container-job.bicep` (CI/CD uses `manualcontainer-job` and `scheduledcontainer-job`).

### ManualExample

After deployment, trigger the manual job from the Azure Portal or via the Azure CLI:

```powershell
az containerapp job start `
  --name <appName>-manual-job `
  --resource-group <your-resource-group> `
```

### ScheduledExample

The scheduled job runs automatically according to the `scheduledJobCron` parameter (default: daily at midnight UTC). You can also trigger it manually:

```powershell
az containerapp job start `
  --name <appName>-scheduled-job `
  --resource-group <your-resource-group> `
```