# Azure DevOps Pipeline — CI/CD Setup

This document describes the full CI/CD pipeline configuration for the ASP.NET Core web application using Azure DevOps Pipelines.

---

## Pipeline File Location

```
pipelines/azure-pipelines.yml
```

---

## Prerequisites

| Requirement | Details |
|---|---|
| Azure DevOps Organization | https://dev.azure.com/<your-org> |
| GitHub Repository | Connected via Azure DevOps Service Connection |
| Azure Subscription | For App Service deployment |
| Service Connection | `azure-service-connection` (Azure Resource Manager) |

---

## Setting Up the Pipeline

### Step 1 — Create Service Connections

In Azure DevOps → Project Settings → Service Connections:

1. **GitHub Service Connection**
   - Type: GitHub
   - Name: `github-connection`
   - Authorize with OAuth or PAT

2. **Azure Resource Manager Service Connection**
   - Type: Azure Resource Manager
   - Name: `azure-service-connection`
   - Scope: Subscription or Resource Group level
   - Grant access to all pipelines: ✅

### Step 2 — Create the Pipeline

1. Go to **Pipelines → New Pipeline**
2. Select **GitHub** as source
3. Select your repository
4. Choose **Existing Azure Pipelines YAML file**
5. Path: `/pipelines/azure-pipelines.yml`
6. Save and Run

### Step 3 — Configure Pipeline Variables

In the pipeline settings, add these variables:

| Variable | Value | Secret |
|---|---|---|
| `AZURE_APP_NAME` | Your App Service name | No |
| `AZURE_RESOURCE_GROUP` | Your Resource Group | No |
| `AZURE_SUBSCRIPTION_ID` | Your Azure Subscription ID | No |

---

## Pipeline YAML — Full Reference

```yaml
# pipelines/azure-pipelines.yml

trigger:
  branches:
    include:
      - main
      - develop

pr:
  branches:
    include:
      - main
      - develop

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.x'
  appName: $(AZURE_APP_NAME)
  resourceGroup: $(AZURE_RESOURCE_GROUP)

stages:

# ─────────────────────────────────────────
# STAGE 1: BUILD
# ─────────────────────────────────────────
- stage: Build
  displayName: 'Build & Test'
  jobs:
  - job: BuildJob
    displayName: 'Build Application'
    pool:
      vmImage: 'windows-latest'
    steps:

    - task: UseDotNet@2
      displayName: 'Use .NET 8'
      inputs:
        packageType: 'sdk'
        version: $(dotnetVersion)

    - task: DotNetCoreCLI@2
      displayName: 'Restore packages'
      inputs:
        command: 'restore'
        projects: '**/*.csproj'

    - task: DotNetCoreCLI@2
      displayName: 'Build'
      inputs:
        command: 'build'
        projects: '**/*.csproj'
        arguments: '--configuration $(buildConfiguration) --no-restore'

    - task: DotNetCoreCLI@2
      displayName: 'Run Unit Tests'
      inputs:
        command: 'test'
        projects: '**/*.Tests.csproj'
        arguments: '--configuration $(buildConfiguration) --collect:"XPlat Code Coverage"'

    - task: PublishCodeCoverageResults@1
      displayName: 'Publish Code Coverage'
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: '$(Agent.TempDirectory)/**/coverage.cobertura.xml'

    - task: DotNetCoreCLI@2
      displayName: 'Publish App'
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'

    - task: PublishBuildArtifacts@1
      displayName: 'Upload Build Artifact'
      inputs:
        PathtoPublish: '$(Build.ArtifactStagingDirectory)'
        ArtifactName: 'webapp'

# ─────────────────────────────────────────
# STAGE 2: DEPLOY TO STAGING
# ─────────────────────────────────────────
- stage: DeployStaging
  displayName: 'Deploy to Staging'
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
  jobs:
  - deployment: DeployStaging
    displayName: 'Deploy to Staging Slot'
    environment: 'Staging'
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to Staging Slot'
            inputs:
              azureSubscription: 'azure-service-connection'
              appType: 'webApp'
              appName: $(appName)
              deployToSlotOrASE: true
              resourceGroupName: $(resourceGroup)
              slotName: 'staging'
              package: '$(Pipeline.Workspace)/webapp/**/*.zip'

# ─────────────────────────────────────────
# STAGE 3: DEPLOY TO PRODUCTION
# ─────────────────────────────────────────
- stage: DeployProduction
  displayName: 'Deploy to Production'
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProduction
    displayName: 'Deploy to Production'
    environment: 'Production'   # Manual approval gate configured on this environment
    pool:
      vmImage: 'windows-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to Production'
            inputs:
              azureSubscription: 'azure-service-connection'
              appType: 'webApp'
              appName: $(appName)
              package: '$(Pipeline.Workspace)/webapp/**/*.zip'
```

---

## Pipeline Triggers

| Trigger | Branch | Stages Run |
|---|---|---|
| Push to `develop` | `develop` | Build → Deploy Staging |
| Push to `main` | `main` | Build → Deploy Production (with approval) |
| Pull Request | `main` or `develop` | Build only |

---

## Setting Up Approval Gates

To require manual approval before production deploys:

1. Go to **Pipelines → Environments**
2. Select the **Production** environment
3. Click **Approvals and checks → + Add → Approvals**
4. Add the required approvers
5. Set timeout (e.g., 24 hours)

---

## Branch Strategy

```
main          ──────────────────────────────►  Production
                ↑ PR + Approval
develop       ──────────────────────────────►  Staging
                ↑ PR
feature/*     ──────────────────────────────►  (Build only)
```

---

## Viewing Pipeline Results

- **Pipeline runs:** Pipelines → Runs
- **Test results:** Each run → Tests tab
- **Code coverage:** Each run → Code Coverage tab
- **Deployment history:** Pipelines → Environments → select environment
