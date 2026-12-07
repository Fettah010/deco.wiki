# deco documentation

**DevEcosystem Commander (`deco`)** is a Windows command-line toolkit for building, validating, and preparing desktop-app releases. It brings project setup, packaging, Windows VM and Sandbox capture, Microsoft Store workflows, and release evidence into one CLI.

## Start here

1. [Install and run deco](Getting-Started).
2. [Set up an app repository](Project-Setup).
3. Browse the [command guide](Command-Reference) or run `deco <command> --help` for exact options.
4. Use [Troubleshooting](Troubleshooting) when a command or prerequisite fails.

## Guides

- [Getting started](Getting-Started) — installation, requirements, first commands, and first app-repository setup.
- [Project setup and configuration](Project-Setup) — `.devcli.json`, `init`, `info`, and scoped `doctor` checks.
- [Command reference](Command-Reference) — command areas, global options, and links to the full reference.
- [Build and release workflows](Build-and-Release) — build, validate, capture, and prepare Store submissions.
- [Troubleshooting](Troubleshooting) — common symptoms and the narrowest useful diagnostic.

## What deco helps with

| Area | Examples |
|---|---|
| Project setup | Initialize app configuration, inspect resolved settings, check prerequisites |
| Build and validation | Package MSIX or Velopack builds, run smoke checks, report WACK results |
| Capture | Capture app screenshots using Hyper-V or Windows Sandbox |
| Store preparation | Validate listings and screenshots, assemble evidence, stage submission work |
| Release operations | Run staged Store workflows and integrate with supported release tools |

## Requirements

- Supported Windows 11 x64, version 24H2 (build 26100) or later, within Microsoft's current .NET 10 support matrix.
- The published direct installer is self-contained; it does not require the .NET runtime or SDK to run.
- The .NET 10 SDK is needed to install from source or develop `deco`.
- Hyper-V and Windows Sandbox are optional and required only for their respective capture workflows.

## Documentation sources

This wiki is a user guide. The repository's [README](https://github.com/Fettah010/deco/blob/main/README.md), [`docs/`](https://github.com/Fettah010/deco/tree/main/docs), and command-specific `--help` output remain the detailed source of truth. See the [complete command guide](https://github.com/Fettah010/deco/blob/main/docs/COMMANDS.md), [getting-started guide](https://github.com/Fettah010/deco/blob/main/docs/GETTING-STARTED.md), [Store walkthrough](https://github.com/Fettah010/deco/blob/main/docs/STORE-RELEASE-WALKTHROUGH.md), and [troubleshooting guide](https://github.com/Fettah010/deco/blob/main/docs/TROUBLESHOOTING.md).