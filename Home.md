# deco project wiki

This wiki collects project-level release guidance, policy research, and readiness notes for [DevEcosystem Commander (`deco`)](https://github.com/Fettah010/deco). The source repository and its release artifacts remain the authoritative source for code, version metadata, and shipped behavior.

## Current status — checked 2026-12-07

- **Current release:** v0.7.0 is published. Repository acceptance notes record the clean-machine install, first-use, updater, and uninstall checks as passed.
- **WinGet:** PR [microsoft/winget-pkgs#498759](https://github.com/microsoft/winget-pkgs/pull/498759) has all 10 required validation checks and the `license/cla` check passing. The PR is still open and blocked on moderator approval, so WinGet is **not yet accepted or available from the default source**.
- **v0.8.0:** development may continue, but the milestone is not yet defined in the release plan. Agree its scope and acceptance gates before treating it as a committed release target.

## Pages

- [WinGet submission policy and PR #498759](WinGet-Submission-Policy)
- [v0.8.0 readiness](v0.8.0-Readiness)

## Operating principle

Automated validation, legal contribution requirements, and human moderation are separate gates. Record each as passed, pending, or unverified; never describe a pending external approval as a pass. Recheck live PR state before making a release decision.