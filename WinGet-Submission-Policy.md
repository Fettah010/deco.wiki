# WinGet submission policy and current PR status

**Status checked:** 2026-12-07  
**Submission:** [microsoft/winget-pkgs#498759](https://github.com/microsoft/winget-pkgs/pull/498759)  
**Package:** `DevEcosystem.Deco`  
**Submitted version:** `0.7.0`

## Decision summary

**Automated validation and the CLA status check are passing. Moderator approval is still required.** The PR is open and GitHub reports `REVIEW_REQUIRED` / `BLOCKED`; therefore this is not an upstream acceptance, and the package must not yet be described as available in WinGet's default source.

## Gate review

| Gate | Observed state | Assessment |
|---|---|---|
| PR scope | Three manifest YAML files for `DevEcosystem.Deco` 0.7.0; no unrelated files | Pass; matches one-version, manifest-only guidance |
| Validation | Labels `Azure-Pipeline-Passed`, `Validation-Completed`, `New-Package`; 10 named validation checks succeeded | Pass; no failed checks observed |
| Skipped checks | 120 skipped entries in the live check-rollup | Not failures; the 10 validation gates and CLA status are green |
| Microsoft CLA | `license/cla` check succeeded; the earlier needs-CLA label is absent | Pass according to the current status check. The earlier comment saying “agree” is not itself proof of CLA completion |
| Moderator review | No review submitted; `REVIEW_REQUIRED`; merge blocked | Pending external approval; no author action shown as outstanding |
| Local install evidence | Project release notes report v0.6.1-to-v0.7.0 install/upgrade. The PR's explicit `winget install --manifest` checklist item is unchecked; package-ID correlation and ID-based uninstall are documented as unverified | Partial / ambiguous; do not claim the manifest-install checklist is fully verified |
| Issue link | No issue linked | Not a blocker for a routine manifest submission; the upstream first-contribution guide says a separate issue is not required |

## What the repository requires

The upstream [First-Time Contributor Checklist](https://github.com/microsoft/winget-pkgs/blob/master/doc/FirstContribution.md) calls for one package version per PR, manifest-only changes, a supported unattended installer, a multi-file manifest set with schema headers, a supported manifest schema, a stable version-specific installer URL, local `winget validate`, and local installation testing. The PR's validation results are green; the unchecked install item and the recorded package-ID limitation remain the manual evidence gap.

The Microsoft CLA is a separate merge gate. Use the actual `license/cla` check rather than interpreting a comment acknowledgement as completion. The current successful check is evidence the CLA gate is clear for this PR.

The upstream [Moderation guidance](https://github.com/microsoft/winget-pkgs/blob/master/doc/Moderation.md) explains that new packages receive closer identity, provenance, metadata, and policy review than routine updates. Ready new-package PRs are generally reviewed oldest first, but queue position is not guaranteed. It advises patience and checking for author feedback before asking for help.

## Recommended handling

1. Leave the PR open and wait for the required moderator approval; do not try to bypass the gate or add another contributor.
2. Recheck labels, comments, checks, and review state before acting. If a moderator requests changes, respond on the PR, update only the requested manifest details, and allow validation to rerun.
3. Keep the public claim precise: local validation and release-install evidence exist, but upstream acceptance and default-source discoverability do not yet exist.
4. Treat the install-checkbox/correlation gap as unverified evidence; do not silently relabel it as a pass.

## Sources

- [Live PR #498759](https://github.com/microsoft/winget-pkgs/pull/498759)
- [WinGet first-contribution checklist](https://github.com/microsoft/winget-pkgs/blob/master/doc/FirstContribution.md)
- [WinGet moderator guidance](https://github.com/microsoft/winget-pkgs/blob/master/doc/Moderation.md)
- [WinGet validation failure guide](https://github.com/microsoft/winget-pkgs/blob/master/doc/ValidationFailureGuide.md)
- Project evidence: [`docs/V0.7.0-PLAN.md`](https://github.com/Fettah010/deco/blob/main/docs/V0.7.0-PLAN.md) and [`docs/DEVCLI-PLAN.md`](https://github.com/Fettah010/deco/blob/main/docs/DEVCLI-PLAN.md)

External policies and PR state can change. Recheck the live PR and upstream guidance at the time of any release decision.