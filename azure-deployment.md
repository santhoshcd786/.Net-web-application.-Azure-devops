# Azure Deployment — App Service Setup

This document covers provisioning and deploying the ASP.NET Core application to Azure App Service.

---

## Architecture Overview

```
GitHub (Source)
    │
    ▼
Azure DevOps Pipeline
    │
    ├──► Azure App Service (Staging Slot)   [develop branch]
    │
    └──► Azure App Service (Production)     [main branch + approval]
```

---

## Prerequisites

- Azure Subscription (Contributor or Owner role)
- Azure CLI installed locally
- Azure DevOps Service Connection configured (`azure-service-connection`)

---

## Step 1 — Provision Azure Resources

### Option A — Azure CLI (Recommended)

```bash
# Login to Azure
az login

# Set your subscription
az account set --subscription "<your-subscription-id>"

# Create Resource Group
az group create \
  --name rg-webapp-prod \
  --location eastus

# Create App Service Plan (Standard S1 supports deployment slots)
az appservice plan create \
  --name asp-webapp-prod \
  --resource-group rg-webapp-prod \
  --sku S1 \
  --is-linux false

# Create the Web App
az webapp create \
  --name <your-app-name> \
  --resource-group rg-webapp-prod \
  --plan asp-webapp-prod \
  --runtime "DOTNET|8.0"

# Create the Staging Deployment Slot
az webapp deployment slot create \
  --name <your-app-name> \
  --resource-group rg-webapp-prod \
  --slot staging
```

### Option B — Azure Portal

1. Go to [portal.azure.com](https://portal.azure.com)
2. Create → **Web App**
3. Fill in the basics:

| Setting | Value |
|---|---|
| Subscription | Your subscription |
| Resource Group | `rg-webapp-prod` (create new) |
| Name | `<your-app-name>` (must be globally unique) |
| Publish | Code |
| Runtime Stack | .NET 8 (LTS) |
| OS | Windows |
| Region | East US (or nearest) |
| Pricing Plan | Standard S1 (minimum for deployment slots) |

4. Review + Create → **Create**
5. After creation → Go to resource → **Deployment Slots → Add Slot**
6. Name: `staging`, Clone settings from: production slot

---

## Step 2 — Configure App Settings

In Azure Portal → Your App Service → **Configuration → Application Settings**:

| Setting Name | Value | Notes |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` | Set to `Staging` on the staging slot |
| `ConnectionStrings__DefaultConnection` | `<db-connection-string>` | Use Key Vault reference in production |
| `WEBSITE_RUN_FROM_PACKAGE` | `1` | Recommended for performance |

**Staging Slot Settings** (slot-specific, not swapped):

| Setting | Production | Staging |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` | `Staging` |
| `ConnectionStrings__DefaultConnection` | Production DB | Staging DB |

Mark these settings as **Deployment Slot Setting** ✅ so they stay per-slot on swap.

---

## Step 3 — Enable Managed Identity (Recommended)

Instead of storing connection strings directly, use Managed Identity with Azure Key Vault:

```bash
# Enable System-Assigned Managed Identity
az webapp identity assign \
  --name <your-app-name> \
  --resource-group rg-webapp-prod

# Note the principalId from output, then grant Key Vault access
az keyvault set-policy \
  --name <your-keyvault-name> \
  --object-id <principalId> \
  --secret-permissions get list
```

In `appsettings.json`, reference secrets as:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/<secret>/)"
  }
}
```

---

## Step 4 — Zero-Downtime Deployment with Slot Swap

The pipeline deploys to the **staging slot** first, then swaps with production:

```bash
# Manual slot swap (pipeline does this automatically)
az webapp deployment slot swap \
  --name <your-app-name> \
  --resource-group rg-webapp-prod \
  --slot staging \
  --target-slot production
```

**How slot swap works:**
1. Staging warms up (health checks pass)
2. Traffic routes from production → staging (zero downtime)
3. Old production becomes the staging slot
4. If issues arise, swap back instantly

---

## Deployment URLs

| Environment | URL |
|---|---|
| Production | `https://<your-app-name>.azurewebsites.net` |
| Staging | `https://<your-app-name>-staging.azurewebsites.net` |

---

## Monitoring & Diagnostics

### Enable Application Insights

```bash
az monitor app-insights component create \
  --app ai-webapp-prod \
  --location eastus \
  --resource-group rg-webapp-prod \
  --application-type web

# Connect to App Service
az webapp config appsettings set \
  --name <your-app-name> \
  --resource-group rg-webapp-prod \
  --settings APPINSIGHTS_INSTRUMENTATIONKEY="<instrumentation-key>"
```

### Useful Diagnostic Checks

| Check | Location |
|---|---|
| Live logs | App Service → Log stream |
| Deployment history | App Service → Deployment Center |
| Performance metrics | App Service → Metrics |
| App Insights | Application Insights → Overview |
| Health check | App Service → Health check (configure endpoint) |

---

## Scaling

For production workloads, configure auto-scaling:

1. App Service → **Scale out (App Service plan)**
2. Choose **Custom autoscale**
3. Example rule: Scale out when CPU > 70% for 5 minutes
4. Scale in when CPU < 30% for 10 minutes
5. Min instances: 1, Max instances: 5

---

## Cost Estimate

| Resource | Tier | Approx. Monthly Cost |
|---|---|---|
| App Service Plan (S1) | Standard | ~$75/month |
| Application Insights | Pay-as-you-go | ~$5–20/month |
| Azure DevOps | Free tier (5 users) | $0 |
| Total (approx.) | | ~$80–100/month |

> Tip: Use **Dev/Test pricing** for non-production environments to reduce cost.
