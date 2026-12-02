# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, and unverified device behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add deterministic regression tests for bugs. Prefer fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, or emulator result is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, extending existing workflows rather than adding redundant jobs.
- When a change fixes an upstream defect, inspect the current upstream implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix or backport when useful. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
This repository generates and validates the I2SPI hub/node KiCad hardware, symbols, footprints, BOM, and manufacturing panel. The matching firmware repository defines the I2SPI wire protocol and cable pinout.

- Read `docs/BOARD-SPECS.md`, the firmware repo's `docs/I2SPI.md` and `docs/dev/HARDWARE-RJ45-SPI-BUS.md`, plus generator source before changing a net, footprint, connector, or power path.
- Treat generator inputs as source of truth and verify deterministic regeneration, symbol/footprint integrity, BOM consistency, board variants, ERC/DRC, and netlist connectivity. Run `./verify.sh` and the documented `gen/verify.py` checks after relevant edits.
- Do not invent pin assignments, current budgets, pull-up values, cable limits, or signal integrity conclusions. Every claim must be traceable to a datasheet, measured result, or clearly labeled engineering estimate.
- Firmware/QEMU tests can check protocol and control logic but cannot prove board routing, connector fit, cable integrity, voltage drop, EMC, thermal behavior, or fabrication quality. Keep bench validation items explicit and do not mark a design production-ready before those checks.
- Coordinate pinout/protocol/electrical changes with `SlimeVR-Tracker-ESP`; update the shared specification and handoff in the relevant repositories.

## Regular upstream and dependency review

This project vendors board-symbol/footprint libraries and shares hardware/protocol contracts with the SlimeVR firmware repositories.
- At the start of work touching an integration, check the authoritative upstream repository, supported development branch, recent commits, tags/releases, changelog, and relevant security advisories.
- While the integration remains active, repeat this review at least monthly and before releases or major integration milestones. Record the review date, exact upstream refs/versions, relevant changes, and whether each was adopted, deferred, or rejected with a reason.
- Check for upstream fixes to known local issues, API/ABI changes, compatibility breaks, and security fixes. Do not assume a locally pinned version is current merely because it builds.
- Compare changes before adopting them. Prefer narrow, reproducible updates or backports over blind merges. Preserve local modifications, patch provenance, hashes, attribution, and license notices.
- Run the upstream component's applicable tests and this repository's integration tests after updates. Keep version pins when a newer revision is not yet validated, and explain why.
- Contribute generally useful fixes to the project that owns the defect when appropriate; link the upstream issue, PR, or commit in the local progress/handoff record.
