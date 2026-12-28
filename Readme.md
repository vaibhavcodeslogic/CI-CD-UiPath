# UiPath CI/CD Pipeline with GitHub Actions

A step-by-step guide to automating the packaging, publishing, and deployment of a standalone **UiPath Studio** project to **UiPath Orchestrator** whenever changes are pushed or merged to the `main` branch.

## Overview

When code inside your UiPath project directory (or the workflow file itself) is pushed to `main`, GitHub Actions automatically:

1. Auto-detects the remote repository's hash algorithm (**SHA-1** or **SHA-256**) and checks out `main`.
2. Extracts the latest commit message to use as package release notes.
3. Sets up **Node.js**, **.NET 8**, and the **UiPath CLI (`@uipath/cli`)**.
4. Authenticates to UiPath Cloud using a Confidential External Application.
5. Packs the UiPath project into a `.nupkg` package with an auto-incrementing version (`1.0.<run_number>`).
6. Publishes the package to Orchestrator.
7. Checks whether the target process already exists in the configured folder:
   - If it exists, updates the process version via `uip or processes update-version`.
   - If it does not exist, creates the process binding via `uip or processes create`.

## Prerequisites

* **GitHub Account & Repository** (public or private) linked to your UiPath project.
* **UiPath Cloud Account** with access to:
  * **Admin Center** (to create External Applications)
  * **Orchestrator** (target tenant and folder, e.g., `Shared`)
* **UiPath Studio** project stored in a subfolder inside the repository (e.g., `./CICD_Practice`).

### Pipeline Runtime Dependencies (Installed Automatically)

You do **not** need to install these manually on your runner; the workflow installs them automatically on GitHub's `windows-latest` runner:

| Dependency | Version (Default) | Purpose |
| :--- | :--- | :--- |
| **Windows Runner** | `windows-latest` | Required for building/packing Windows UiPath Studio projects |
| **Node.js** | `22` | Runtime required by `@uipath/cli` |
| **.NET SDK** | `8.0.x` | Build/packaging runtime for modern UiPath Studio projects |
| **UiPath CLI** | `>=1.205.0` (`rpa` tool) | Packs, publishes, and deploys/updates processes in Orchestrator |

## Step-by-Step Setup

### 1. Create & Link Your GitHub Repository

1. Create a new GitHub repository if you don't already have one.
2. Link your local UiPath project folder to the repository and push it to `main`.

> **SHA-1 & SHA-256 Compatibility:** The checkout step probes the remote `HEAD` OID length via `git ls-remote` (40 hex characters = `sha1`, 64 hex characters = `sha256`) and initializes the runner repository with the matching object format. You can inspect a local clone's format with:
>
> ```powershell
> git rev-parse --show-object-format
> ```

### 2. Create the Workflow File (`deploy.yaml`)

In the **root of your repository** (the same directory that contains the hidden `.git` folder), create:

```text
.github/workflows/deploy.yaml
```

Add the following configuration:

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
  FOLDER_PATH: "Shared"

jobs:
  deploy:
    runs-on: windows-latest

    steps:
      - name: Checkout (Auto SHA-1 / SHA-256)
        shell: pwsh
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          $repoDir = "${{ github.workspace }}"
          $remoteUrl = "https://x-access-token:${env:GH_TOKEN}@github.com/${{ github.repository }}.git"

          if (Test-Path "$repoDir\.git") {
            Remove-Item -Recurse -Force "$repoDir\.git"
          }

          $lsOut = git ls-remote "$remoteUrl" HEAD 2>$null
          $oid = ($lsOut -split '\s+' | Select-Object -First 1)

          $objectFormat = "sha1"
          if ($oid -match '^[0-9a-fA-F]{64}$') {
            $objectFormat = "sha256"
          } elseif ($oid -match '^[0-9a-fA-F]{40}$') {
            $objectFormat = "sha1"
          }

          Write-Host "Detected remote object format: $objectFormat (OID: $oid)"

          if ($objectFormat -eq "sha256") {
            git init --object-format=sha256 "$repoDir"
          } else {
            git init "$repoDir"
          }

          git -C "$repoDir" remote add origin "$remoteUrl"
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

      - name: Deploy or Update Process in Orchestrator
        shell: pwsh
        run: |
          $processName = "${{ env.PACKAGE_NAME }}"
          $version = "${{ env.VERSION }}"
          $folderPath = "${{ env.FOLDER_PATH }}"

          Write-Host "Checking existing processes in '$folderPath'..."
          $listRaw = uip or processes list --folder-path "$folderPath" --output json 2>&1
          $listExit = $LASTEXITCODE
          $listText = ($listRaw | Out-String).Trim()

          $matchedKey = $null

          if ($listExit -eq 0 -and -not [string]::IsNullOrWhiteSpace($listText)) {
            try {
              $parsed = $listText | ConvertFrom-Json -ErrorAction Stop
              $items = if ($parsed -is [System.Array]) {
                $parsed
              } elseif ($parsed.Data) {
                @($parsed.Data)
              } elseif ($parsed.value) {
                @($parsed.value)
              } elseif ($parsed.items) {
                @($parsed.items)
              } else {
                @($parsed)
              }

              foreach ($item in $items) {
                $candidates = @(
                  $item.Name, $item.name,
                  $item.Title, $item.title,
                  $item.ProcessKey, $item.processKey,
                  $item.PackageKey, $item.packageKey
                ) | Where-Object { -not [string]::IsNullOrWhiteSpace($_) }

                if ($candidates -contains $processName -or ($candidates | Where-Object { $_ -ieq $processName })) {
                  $matchedKey = ($item.Key, $item.key, $item.Id, $item.id, $item.ReleaseKey) |
                    Where-Object { -not [string]::IsNullOrWhiteSpace($_) } |
                    Select-Object -First 1
                  break
                }
              }
            } catch {
              Write-Warning "Failed to parse processes list JSON: $_"
            }
          } else {
            Write-Warning "processes list exited with $listExit. Output: $listText"
          }

          if ($matchedKey) {
            Write-Host "Found existing process '$processName' (key: $matchedKey) in '$folderPath'. Updating version to $version..."
            $updateOut = uip or processes update-version "$matchedKey" `
              --package-version "$version" `
              --folder-path "$folderPath" 2>&1
            $updateExit = $LASTEXITCODE
            Write-Host ($updateOut | Out-String)
            if ($updateExit -ne 0) {
              exit $updateExit
            }
          } else {
            Write-Host "Process '$processName' not found in '$folderPath'. Creating..."
            $createOut = uip or processes create `
              --name "$processName" `
              --package-key "$processName" `
              --package-version "$version" `
              --folder-path "$folderPath" `
              --entry-point "Main.xaml" 2>&1
            $createExit = $LASTEXITCODE
            Write-Host ($createOut | Out-String)
            if ($createExit -ne 0) {
              exit $createExit
            }
          }
```

### 3. Configure UiPath Cloud External Application

1. Log in to **UiPath Automation Cloud**.
2. Go to **Admin Center → External Applications**.
3. Create a **Confidential application** and add the following **Application Scopes**:
   * **Orchestrator:** `OR.Execution`, `OR.Folders`, `OR.Jobs`, `OR.Machines`, `OR.Queues`, `OR.Robots`
   * **Solutions Management:** `Solutions.Deployments`, `Solutions.Packages`
4. Save the application and copy the **App ID (Client ID)** and **App Secret (Client Secret)**.

#### Assign Tenant Roles in Orchestrator

In the target **Orchestrator Tenant**, assign the External Application the following roles:

* `Automation Publisher`
* `Orchestrator Administrator`
* `Folder Administrator`
* `Automation User`
* `Automation Developer`

### 4. Configure GitHub Secrets & Variables

In your GitHub repository, navigate to:
**Settings → Secrets and variables → Actions**

1. Under **Secrets**, add:
   * `UIPATH_CLIENT_ID`
   * `UIPATH_CLIENT_SECRET`
2. Under **Variables**, add:
   * `UIPATH_TENANT` (for example, `DefaultTenant`)

## How the Pipeline Triggers

With the default `deploy.yaml` configuration, the pipeline runs automatically **only when**:

* Changes are pushed or merged to the `main` branch, **AND**
* The commit modifies files inside `CICD_Practice/**` or `.github/workflows/deploy.yaml`.

## YAML Configuration Reference (How to Customize)

| Section / Key | Default Value | Description & How to Tweak |
| :--- | :--- | :--- |
| `on.push.branches` | `[ main ]` | Change to another branch (e.g., `[ release ]` or `[ main, develop ]`) to control which branch triggers deployments. |
| `on.push.paths` | `CICD_Practice/**`, `.github/workflows/deploy.yaml` | Update `CICD_Practice/**` to match your UiPath project folder name so unrelated commits don't trigger builds. |
| `env.NODE_VERSION` | `"22"` | Node.js version used to run `@uipath/cli`. |
| `env.UIP_CLI_VERSION` | `">=1.205.0"` | Version constraint for `@uipath/cli`. Pin to a specific version for maximum stability. |
| `env.PROJECT_DIR` | `"./CICD_Practice"` | Relative path to the folder containing your UiPath `project.json`. |
| `env.PACKAGE_NAME` | `"CICD_Practice"` | Package name/key and process name used for lookup, creation, and version updates. |
| `env.VERSION` | `"1.0.${{ github.run_number }}"` | Package version scheme. `github.run_number` auto-increments on every workflow run. |
| `env.FOLDER_PATH` | `"Shared"` | Target Orchestrator folder queried for existing processes and passed to `create` / `update-version`. |
| `dotnet-version` | `"8.0.x"` | .NET SDK version required to compile/pack your project. |
| `--entry-point` | `"Main.xaml"` | Startup workflow file used when creating a new process binding. |
| `--release-notes` | `"$env:RELEASE_NOTES"` | Automatically populated from the latest Git commit message (`git log -1 --pretty=%B`). |

## Optional Best Practices

* **Protect `deploy.yaml` from unintended edits:** Add `.github/CODEOWNERS` mapping `/.github/workflows/deploy.yaml` to approved maintainers, then require PRs and Code Owner reviews on `main`.
* **Private Repository Usage:** On GitHub Free, **public** repositories have unlimited free minutes on standard hosted runners, while **private** repositories draw from the monthly included compute allowance (Windows runners consume allowance faster than Linux runners).
