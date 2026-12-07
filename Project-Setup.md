# Project setup and configuration

`deco` reads an optional `.devcli.json` from an app repository. The file identifies the project and can define paths, locales, Store identifiers, and capture settings.

## Initialize a project

Interactive setup:

```powershell
deco init --interactive
```

Scriptable setup:

```powershell
deco init --app-id MyApp --locales en-US,de-DE
```

Preview without writing:

```powershell
deco init --app-id MyApp --dry-run
```

The interactive wizard shows candidate project files when there are several, previews the proposed manifest and files, and asks before writing. Existing files are protected. Replacing them requires `--force` and confirmation; review the exact paths before accepting.

## Configuration fields

Only `appId` is required. Add optional values only when the app owner has confirmed them.

```json
{
  "appId": "MyApp",
  "locales": ["en-US"],
  "storeAppId": "9ABCDEF12345",
  "paths": {
    "msixDir": "Releases/Msix",
    "storeDir": "Releases/Store",
    "listingSourceDir": "Store/ListingSource"
  },
  "capture": {
    "vmName": "MyApp-Capture",
    "vmUser": "capture"
  }
}
```

The generated project manifest intentionally has no public JSON Schema URL. For supported project keys and current behavior, inspect the repository's [Project configuration guide](https://github.com/Fettah010/deco/blob/main/README.md#project-configuration) and run `deco init --help`.

## Settings precedence

For project settings, explicit command-line flags take precedence over values in `.devcli.json`, which take precedence over built-in defaults. Use `deco info` to inspect the resolved project information:

```powershell
deco info
```

When running from outside the app repository, point to it explicitly with the global option:

```powershell
deco --project C:\src\MyApp info
```

## Check prerequisites

`deco doctor` defaults to the `basic` workflow, which checks project configuration only. Choose a workflow for the task you plan to do:

```powershell
deco doctor --workflow build
deco doctor --workflow store-portal
deco doctor --workflow store-api
deco doctor --workflow hyperv
deco doctor --workflow sandbox
deco doctor --workflow all
```

Use `--full` only with `store-portal` or `all` when you deliberately want a live portal-login check. Optional Hyper-V, Sandbox, and Store prerequisites should not prevent unrelated CLI workflows.

## Credentials and sensitive values

Do not put credentials in `.devcli.json`, source files, or command history. Store API credentials are supplied through supported environment variables or explicit inputs. Diagnostic output reports readiness without printing secret values. See [Troubleshooting](Troubleshooting) for safe next steps.