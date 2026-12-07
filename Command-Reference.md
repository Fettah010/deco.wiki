# Command reference

`deco` groups project setup, build, capture, Store, and release tools into one command-line interface. Use the executable's help for current options, defaults, and examples:

```powershell
deco --help
deco <command> --help
deco <group> <command> --help
```

The repository's [full command reference](https://github.com/Fettah010/deco/blob/main/docs/COMMANDS.md) lists command purposes and side effects.

## Global options

| Option | Use |
|---|---|
| `--project PATH` | Select an app repository when the current directory is elsewhere |
| `--format table|json` | Choose human-readable or machine-readable output |
| `--verbosity quiet|minimal|normal|detailed` | Control output detail |
| `--no-ansi` | Disable ANSI styling |
| `--dry-run` | Preview a mutation when the specific command supports it |

Check a command's help before relying on an option or assuming that a command is read-only.

## Command areas

| Area | Common commands | Typical use |
|---|---|---|
| Project | `init`, `info`, `onboard`, `doctor` | Configure a repository and inspect settings or prerequisites |
| Build and validation | `build msix`, `build velopack`, `smoke`, `test`, `wack` | Package and validate app builds |
| Capture | `vm`, `sandbox` | Prepare capture environments and take screenshots |
| Store content | `store listings`, `store shots`, `store review`, `store evidence` | Validate content and prepare review artifacts |
| Store operations | `store portal`, `store pricing`, `store submit`, `store cert-watch` | Perform explicitly selected submission tasks |
| Integrations | `msstore`, `github`, `version`, `scaffold`, `update` | Use supporting release and project tools |

## Examples

```powershell
# Inspect the available commands
deco --help

# Read options before building
deco build msix --help

# Inspect prerequisites for one workflow
deco doctor --workflow build

# Use JSON when a script needs structured output
deco doctor --workflow basic --format json
```

For Windows App Certification Kit reports, the `required-only` failure policy is the default. `strict` fails on any failed or unknown-result subtest; `report-only` reports results without failing the command. Read `deco wack --help` for supported options.

## Understand side effects

Some commands only inspect local configuration; others write files, change Windows or VM state, launch a browser, contact a service, or submit release data. Review command help and the proposed action before proceeding. Use `--dry-run` where available. Do not treat a successful local command as approval to change an app's visibility, pricing, or publication state.