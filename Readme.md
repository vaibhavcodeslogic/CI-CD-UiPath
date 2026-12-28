# UiPath CI/CD Pipeline with GitHub Actions

A step-by-step guide to automating the packaging, publishing, and deployment of a standalone **UiPath Studio** project to **UiPath Orchestrator** whenever changes are pushed or merged to the `main` branch.

---

## Overview

When code inside your UiPath project directory (or the workflow file itself) is pushed to `main`, GitHub Actions automatically:

1. Checks out the repository (including support for **SHA-256** Git repositories).
2. Extracts the latest commit message to use as package release notes.
3. Sets up **Node.js**, **.NET 8**, and the **UiPath CLI (`@uipath/cli`)**.
4. Authenticates to UiPath Cloud using a Confidential External Application.
5. Packs the UiPath project into a `.nupkg` package with an auto-incrementing version (`1.0.<run_number>`).
6. Publishes the package to Orchestrator.
7. Creates/deploys the process in the target Orchestrator folder.

---

## Prerequisites

- **GitHub Account & Repository** (public or private) linked to your UiPath project.
- **UiPath Cloud Account** with access to:
  - **Admin Center** (to create External Applications)
  - **Orchestrator** (target tenant and folder, e.g., `Shared`)
- **UiPath Studio** project stored in a subfolder inside the repository (e.g., `./CICD_Practice`).

### Pipeline Runtime Dependencies (Installed Automatically)

You do **not** need to install these manually on your runner; the workflow installs them automatically on GitHub's `windows-latest` runner:

| Dependency | Version (Default) | Purpose |
| :--- | :--- | :--- |
| **Windows Runner** | `windows-latest` | Required for building/packing Windows UiPath Studio projects |
| **Node.js** | `22` | Runtime required by `@uipath/cli` |
| **.NET SDK** | `8.0.x` | Build/packaging runtime for modern UiPath Studio projects |
| **UiPath CLI** | `>=1.205.0` (`rpa` tool) | Packs, publishes, and deploys projects to Orchestrator |

---

## Step-by-Step Setup

### 1. Create & Link Your GitHub Repository

1. Create a new GitHub repository if you don't already have one.
2. Link your local UiPath project folder to the repository and push it to `main`.

> **Tip (SHA-256 Repositories):** Some GitHub repositories are initialized with the `sha256` object format instead of `sha1`. The workflow below includes a custom checkout step using `git init --object-format=sha256` so it works seamlessly without hitting `mismatched algorithms` errors in `actions/checkout@v4`.
> You can check your repo's format locally by running:
> ```powershell
> git rev-parse --show-object-format
> ```

---

### 2. Create the Workflow File (`deploy.yaml`)

In the **root of your repository** (the same directory that contains the hidden `.git` folder), create:

```text
.github/workflows/deploy.yaml
```

Add the following configuration (with corrected YAML indentation):

```yaml
name: Deploy UiPath Standalone Process

on:
  push:
    branches: [ main ]
    paths:
      - "CICD_Practice/**"
      - ".github/workflows/deploy.yaml"

env:
  NODE_VERSION: "22"
  UIP_CLI_VERSION: ">=1.205.0"
  PROJECT_DIR: "./CICD_Practice"
  PACKAGE_NAME: "CICD_Practice"
  VERSION: "1.0.${{ github.run_number }}"

jobs:
  deploy:
    runs-on: windows-latest

    steps:
      - name: Checkout (SHA-256)
        shell: pwsh
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          $repoDir = "${{ github.workspace }}"
          if (Test-Path "$repoDir\.git") {
            Remove-Item -Recurse -Force "$repoDir\.git"
          }
          git init --object-format=sha256 "$repoDir"
          git -C "$repoDir" remote add origin "https://x-access-token:${env:GH_TOKEN}@github.com/${{ github.repository }}.git"
          git -C "$repoDir" fetch --depth=1 origin main
          git -C "$repoDir" checkout -B main FETCH_HEAD

      - name: Extract Release Notes from Latest Commit
        shell: pwsh
        run: |
          $msg = (git log -1 --pretty=%B).Trim()
          if ([string]::IsNullOrWhiteSpace($msg)) {
            $msg = "Deployed commit ${{ github.sha }}"
          }
          Set-Content -Path "./release-notes.txt" -Value $msg -Encoding UTF8

          $delimiter = "EOF_" + [guid]::NewGuid().ToString("N")
          "RELEASE_NOTES<<$delimiter" | Out-File -FilePath $env:GITHUB_ENV -Append -Encoding UTF8
          $msg | Out-File -FilePath $env:GITHUB_ENV -Append -Encoding UTF8
          $delimiter | Out-File -FilePath $env:GITHUB_ENV -Append -Encoding UTF8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Setup .NET 8
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "8.0.x"

      - name: Install uip CLI
        shell: pwsh
        run: |
          npm install -g "@uipath/cli@${{ env.UIP_CLI_VERSION }}"
          uip tools install rpa

      - name: Login to UiPath
        shell: pwsh
        env:
          UIPATH_CLIENT_ID: ${{ secrets.UIPATH_CLIENT_ID }}
          UIPATH_CLIENT_SECRET: ${{ secrets.UIPATH_CLIENT_SECRET }}
        run: |
          uip login `
            --client-id $env:UIPATH_CLIENT_ID `
            --client-secret $env:UIPATH_CLIENT_SECRET `
            --tenant "${{ vars.UIPATH_TENANT }}"

      - name: Pack Project
        shell: pwsh
        run: |
          uip rpa pack "${{ env.PROJECT_DIR }}" ./dist `
            --package-version "${{ env.VERSION }}" `
            --release-notes "$env:RELEASE_NOTES"

      - name: Publish Package
        shell: pwsh
        run: |
          $nupkg = Get-ChildItem ./dist/*.nupkg | Select-Object -First 1
          uip rpa publish $nupkg.FullName

      - name: Deploy Process to Orchestrator
        shell: pwsh
        run: |
          $version = "${{ env.VERSION }}"
          uip or processes create `
            --name "${{ env.PACKAGE_NAME }}" `
            --package-key "${{ env.PACKAGE_NAME }}" `
            --package-version "$version" `
            --folder-path "Shared" `
            --entry-point "Main.xaml"
```

---

### 3. Configure UiPath Cloud External Application

1. Log in to **UiPath Automation Cloud**.
2. Go to **Admin Center → External Applications**.
3. Create a **Confidential application** and add the following **Application Scopes**:
   - **Orchestrator:**
     - `OR.Execution`
     - `OR.Folders`
     - `OR.Jobs`
     - `OR.Machines`
     - `OR.Queues`
     - `OR.Robots`
   - **Solutions Management:**
     - `Solutions.Deployments`
     - `Solutions.Packages`
4. Save the application and copy the **App ID (Client ID)** and **App Secret (Client Secret)**.

#### Assign Tenant Roles in Orchestrator
In the target **Orchestrator Tenant**, assign the External Application the following roles:
- `Automation Publisher`
- `Orchestrator Administrator`
- `Folder Administrator`
- `Automation User`
- `Automation Developer`

---

### 4. Configure GitHub Secrets & Variables

In your GitHub repository, navigate to:
**Settings → Secrets and variables → Actions**

1. Under the **Secrets** tab, add:
   - `UIPATH_CLIENT_ID` — Client ID from the UiPath External Application
   - `UIPATH_CLIENT_SECRET` — Client Secret from the UiPath External Application
2. Under the **Variables** tab, add:
   - `UIPATH_TENANT` — Exact name of your target Orchestrator tenant (e.g., `DefaultTenant`)

---

## How the Pipeline Triggers

With the default `deploy.yaml` configuration, the pipeline runs automatically **only when**:
- Changes are pushed or merged to the `main` branch, **AND**
- The commit modifies files inside `CICD_Practice/**` or `.github/workflows/deploy.yaml`.

Changes to unrelated files (such as `README.md`) will **not** trigger the workflow, helping conserve runner minutes on private repositories.

---

## YAML Configuration Reference (How to Customize)

Use the table below to adapt `deploy.yaml` to your own project and environment:

| Section / Key | Default Value | Description & How to Tweak |
| :--- | :--- | :--- |
| `on.push.branches` | `[ main ]` | Change to another branch (e.g., `[ release ]` or `[ main, develop ]`) to control which branch triggers deployments. |
| `on.push.paths` | `CICD_Practice/**`, `.github/workflows/deploy.yaml` | Update `CICD_Practice/**` to match your UiPath project folder name so unrelated commits don't trigger builds. |
| `env.NODE_VERSION` | `"22"` | Node.js version used to run `@uipath/cli`. |
| `env.UIP_CLI_VERSION` | `">=1.205.0"` | Version constraint for `@uipath/cli`. Pin to a specific version (e.g., `"1.205.0"`) for maximum stability. |
| `env.PROJECT_DIR` | `"./CICD_Practice"` | Relative path to the folder containing your UiPath `project.json`. |
| `env.PACKAGE_NAME` | `"CICD_Practice"` | Name and package key used when creating the Orchestrator process. |
| `env.VERSION` | `"1.0.${{ github.run_number }}"` | Package version scheme. `github.run_number` auto-increments on every workflow run. |
| `dotnet-version` | `"8.0.x"` | .NET SDK version required to compile/pack your project. Align this with your Studio project's target framework. |
| `--folder-path` | `"Shared"` | Target Orchestrator folder where the process is created. Change to your desired folder (or nested path like `"Finance/AP"`). |
| `--entry-point` | `"Main.xaml"` | Startup workflow file for the deployed process. |
| `--release-notes` | `"$env:RELEASE_NOTES"` | Automatically populated from the latest Git commit message (`git log -1 --pretty=%B`). |

---

## Optional Best Practices

- **Protect `deploy.yaml` from unintended edits:** Create a `.github/CODEOWNERS` file mapping `/.github/workflows/deploy.yaml` to approved maintainers, then enable **Require a pull request before merging** and **Require review from Code Owners** in your branch protection/ruleset settings for `main`.
- **Standard SHA-1 repositories:** If `git rev-parse --show-object-format` outputs `sha1` for your repository, you can optionally replace the custom **Checkout (SHA-256)** step with the standard `uses: actions/checkout@v4`.
- **Private Repository Usage:** On GitHub Free, **public** repositories have unlimited free minutes on standard hosted runners, while **private** repositories draw from the monthly included compute allowance (Windows runners consume allowance faster than Linux runners).
