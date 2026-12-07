# Troubleshooting

Start with a read-only check and choose the narrowest diagnostic for the task. Avoid live portal checks unless you deliberately want to sign in.

| Symptom | Diagnostic | Suggested next step |
|---|---|---|
| `deco` is not recognized | `Get-Command deco`; `deco --version` | Open a new terminal after installation and check that the user install directory is on PATH. |
| Project is not configured or the app ID looks wrong | `deco info`; `deco doctor --workflow basic` | Check that the current directory is the intended app repository. Run `deco init --interactive` or supply the app ID explicitly. |
| The wizard shows several project files or proposes replacing files | `deco init --interactive` | Select the actual app project. Review every proposed file and cancel if anything is unexpected. Existing files require `--force` and confirmation to replace. |
| A build needs an SDK | `deco doctor --workflow build` | Install the .NET 10 SDK only for a source/app build. The self-contained `deco` installer does not need the SDK just to run. |
| Store API prerequisites are missing | `deco doctor --workflow store-api` | Configure required identity variables through an approved secret store. The report does not print secret values. |
| A portal profile is missing | `deco doctor --workflow store-portal` | Run `deco store portal-auth` only if you choose the browser-based workflow. Never paste credentials into chat or source files. |
| Hyper-V or Sandbox capture is unavailable | `deco doctor --workflow hyperv` or `deco doctor --workflow sandbox` | Check the relevant Windows feature, virtualization support, and configured VM. These backends are optional for other workflows. |
| Update behavior is unclear | `deco update --check` | This is read-only. Review `deco update --help` before choosing installation options. |
| A local Store command succeeds but the app is not certified or visible | Check submission state in Partner Center | Local validation and upload do not certify or publish an app. Review any action requested by Microsoft. |

## General checks

- Run `deco <command> --help` to see current options and side effects.
- Use `--dry-run` when the selected mutating command supports it.
- Use `--format json` when a script needs structured output.
- For a repository other than the current directory, pass `--project PATH`.
- Check the [Command Reference](Command-Reference) and the repository's [full troubleshooting guide](https://github.com/Fettah010/deco/blob/main/docs/TROUBLESHOOTING.md) for additional detail.

`deco onboard` is read-only and does not sign in or contact Partner Center. `deco doctor` defaults to the `basic` workflow; use `--full` only when intentionally starting a live portal check.