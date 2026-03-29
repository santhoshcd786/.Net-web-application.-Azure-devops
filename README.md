# 🌐 ASP.NET Core Web Application

> A production-ready ASP.NET Core web application integrated with Azure DevOps for CI/CD, Azure Boards for project management, and deployed to Azure App Service.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Azure DevOps Setup](#azure-devops-setup)
- [CI/CD Pipeline](#cicd-pipeline)
- [Azure Deployment](#azure-deployment)
- [Azure Boards](#azure-boards)
- [Documentation](#documentation)
- [Contributing](#contributing)

---

## Project Overview

This project is a general-purpose ASP.NET Core web application built with modern DevOps practices. It uses:

- **Azure DevOps Pipelines** for automated build, test, and deployment
- **Azure App Service** for cloud hosting
- **Azure Boards** for agile work item tracking and sprint management

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core 8 |
| Language | C# |
| Cloud | Microsoft Azure |
| CI/CD | Azure DevOps Pipelines |
| Hosting | Azure App Service |
| Project Mgmt | Azure Boards |
| Source Control | GitHub |

---

## Project Structure

```
/
├── src/
│   ├── WebApp/
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── Views/
│   │   ├── wwwroot/
│   │   ├── appsettings.json
│   │   └── Program.cs
│   └── WebApp.Tests/
│       └── UnitTests/
├── docs/
│   ├── azure-devops-pipeline.md
│   ├── azure-deployment.md
│   └── azure-boards.md
├── pipelines/
│   └── azure-pipelines.yml
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/)
- Azure Subscription
- Azure DevOps Organization

### Local Development

```bash
# Clone the repository
git clone https://github.com/<your-org>/<your-repo>.git
cd <your-repo>

# Restore dependencies
dotnet restore

# Build the project
dotnet build

# Run tests
dotnet test

# Run the app locally
dotnet run --project src/WebApp
```

App will be available at `https://localhost:5001`

---

## Azure DevOps Setup

1. Create a new project in [Azure DevOps](https://dev.azure.com)
2. Connect your GitHub repository as the source
3. Import `pipelines/azure-pipelines.yml` as a new pipeline
4. Configure the required service connections (see [CI/CD Pipeline docs](docs/azure-devops-pipeline.md))

---

## CI/CD Pipeline

The pipeline is defined in `pipelines/azure-pipelines.yml` and runs on every push to `main` and `develop`.

**Pipeline Stages:**
1. ✅ **Build** — Restore, build, and publish the app
2. 🧪 **Test** — Run unit and integration tests
3. 🚀 **Deploy to Staging** — Auto-deploy to staging slot on `develop`
4. 🌐 **Deploy to Production** — Manual approval gate → deploy to production on `main`

See full details → [docs/azure-devops-pipeline.md](docs/azure-devops-pipeline.md)

---

## Azure Deployment

The application is hosted on **Azure App Service**.

- **Staging URL:** `https://<app-name>-staging.azurewebsites.net`
- **Production URL:** `https://<app-name>.azurewebsites.net`

Deployment uses deployment slots with slot-swap for zero-downtime releases.

See full details → [docs/azure-deployment.md](docs/azure-deployment.md)

---

## Azure Boards

Work is tracked using Azure Boards with an Agile process template:

- **Epics** → High-level features
- **User Stories** → Functional requirements
- **Tasks** → Development work items
- **Bugs** → Defect tracking

See full details → [docs/azure-boards.md](docs/azure-boards.md)

---

## Documentation

| Document | Description |
|---|---|
| [Azure DevOps Pipeline](docs/azure-devops-pipeline.md) | Full CI/CD pipeline setup and YAML reference |
| [Azure Deployment](docs/azure-deployment.md) | App Service provisioning and deployment steps |
| [Azure Boards](docs/azure-boards.md) | Work item structure, sprints, and team workflow |

---

## Contributing

1. Pick a work item from the Azure Boards backlog
2. Create a feature branch: `feature/<story-id>-short-description`
3. Commit changes and push to GitHub
4. Open a Pull Request targeting `develop`
5. Pipeline runs automatically — all checks must pass
6. Get a code review approval
7. Merge → auto-deploys to staging

---

> 📁 Full project documentation is in the [`/docs`](./docs) folder.
