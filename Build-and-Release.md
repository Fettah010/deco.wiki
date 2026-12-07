# Build and release workflows

This guide gives a high-level path through `deco`'s build, validation, capture, and Store-preparation features. Exact command flags and effects can vary by workflow; always consult the command's current help before running it.

## 1. Check prerequisites

Run a scoped diagnostic for the work you plan to do:

```powershell
deco doctor --workflow build
deco doctor --workflow hyperv
deco doctor --workflow sandbox
deco doctor --workflow store-api
```

Only check the workflows you need. Hyper-V, Windows Sandbox, the Store Developer CLI, and portal sign-in are optional requirements for their respective workflows, not for basic `deco` use.

## 2. Build and validate an app

Start with command help, then use the command matching your package type:

```powershell
deco build msix --help
deco build velopack --help
deco smoke --help
deco wack --help
```

`deco build` creates local package artifacts. `deco smoke` exercises a managed local install/update test area. `deco wack` runs or parses Windows App Certification Kit results; its report is technical evidence, not Store certification.

For WACK reports, `required-only` is the default failure policy. `strict` fails on failed or unknown-result subtests, while `report-only` reports results without failing the command. See the [WACK section in the README](https://github.com/Fettah010/deco/blob/main/README.md#wack-policies).

## 3. Capture screenshots

Choose one supported capture backend:

- Hyper-V: configure the capture VM, then use the `deco vm` commands. Hyper-V configuration and some VM operations affect host or guest state.
- Windows Sandbox: use `deco sandbox` for disposable capture runs. Sandbox support and virtualization must be enabled on Windows.

Review the command-specific help and capture plan before provisioning, changing a VM, or launching a Sandbox. Use `deco sandbox status` to inspect a run and its evidence.

## 4. Prepare Store content

A typical local preparation flow uses:

```powershell
deco store listings --help
deco store shots --help
deco store review --help
deco store evidence --help
deco store plan --help
```

Validate listing content and screenshot evidence, review the prepared material, and keep the evidence in the app's approved release locations. Get the app owner's approval for product identity, package, locales, market availability, pricing, and audience before any submission or visibility change.

## 5. Submit and monitor

`deco` provides separate portal and API workflows. Use `deco doctor --workflow store-api` or `deco doctor --workflow store-portal` to check the selected path. Portal sign-in is explicit; Store API credentials are supplied through supported environment variables or explicit inputs. Never place credentials in the project manifest or logs.

Use `deco release store --help` to inspect its stages and options before orchestration. `deco store submit`, `deco msstore publish`, and portal actions can change external Store state. A successful upload is not proof of certification or publication; check the current status in Partner Center.

The full owner-controlled process is in the repository's [Microsoft Store release walkthrough](https://github.com/Fettah010/deco/blob/main/docs/STORE-RELEASE-WALKTHROUGH.md).