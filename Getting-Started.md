# Getting started

This guide takes you from installing `deco` to inspecting and configuring an app repository.

## Requirements

- Supported Windows 11 x64, version 24H2 (build 26100) or later, within Microsoft's current [.NET 10 support matrix](https://learn.microsoft.com/en-us/dotnet/core/install/windows).
- The published direct installer is self-contained and does not need the .NET runtime or SDK.
- The .NET 10 SDK is required only when installing from source or developing `deco`.
- Hyper-V and Windows Sandbox are optional; each is needed only for its corresponding capture workflow.

## Install the released CLI

1. Download the latest Windows x64 setup from [GitHub Releases](https://github.com/Fettah010/deco/releases/latest).
2. Download the matching `.sha256` sidecar and compare it with the installer before running it. This detects file corruption; it does not authenticate the publisher. The published installer is unsigned.
3. Run the per-user setup wizard. Choose an install folder and whether to add `deco` to your current-user PATH or enable PowerShell completions.
4. Open a new PowerShell terminal and verify:

```powershell
deco --version
deco --help
```

## Inspect an app repository

Open PowerShell in the repository you want to work with, then run:

```powershell
deco onboard
deco doctor --workflow basic
```

`deco onboard` is read-only: it explains the project setup and Store path without probing tools, opening a browser, signing in, or contacting Partner Center. The default `basic` doctor workflow checks project configuration only.

## Initialize configuration

For an interactive setup:

```powershell
deco init --interactive
deco info
```

The wizard previews the proposed files and asks before writing. Existing files are protected; replacement requires `--force` and confirmation. For scripts and CI, use explicit options instead:

```powershell
deco init --app-id MyApp --locales en-US,de-DE
deco info
```

Review the generated `.devcli.json` and change optional values only when the app owner has confirmed them. See [Project Setup](Project-Setup) for configuration fields and precedence.

## Source installation (maintainers)

A source checkout needs the .NET 10 SDK. From PowerShell:

```powershell
git clone https://github.com/Fettah010/deco.git
Set-Location deco
.\packaging\install.ps1
```

The script installs a single-file `deco.exe` under the current user's local programs directory, updates the user PATH, and configures shell completions. Run it again from the checkout to rebuild/update the local installation.

## Continue with a task-specific guide

- [Project setup and configuration](Project-Setup)
- [Command reference](Command-Reference)
- [Build and release workflows](Build-and-Release)
- [Troubleshooting](Troubleshooting)

For exact option names, defaults, and side effects, use `deco <command> --help`.