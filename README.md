# AlcorUpdates

**The centralized update channel for Alcor GNU/Linux.**

AlcorUpdates is the release-driven update source used by Alcor's built-in `alcor-update` command. It provides a centralized way to announce system updates and define the exact actions required to apply each release.

This repository is not the AlcorLinux source tree and it is not the AlcorLAND project. It coordinates updates for the entire Alcor system.

## Vision

Alcor should have one update entry point, regardless of how many components it contains.

Users simply run:

```bash
alcor-update
```

The update manager checks this repository for the latest published release, displays its release notes and link, asks the user for confirmation, and executes the update script belonging to that exact release.

The central manager does not need to know how every Alcor component is installed. Each release defines its own update procedure.

## How It Works

1. **Release Detection** — `alcor-update` queries the GitHub Releases API and identifies the latest published stable release.
2. **Release Information** — It retrieves the `README.md` associated with that exact release tag and displays it in the terminal.
3. **User Confirmation** — The user decides whether to proceed.
4. **Update Execution** — After confirmation, the manager downloads and executes that release's `update.sh`.
5. **Update History** — Successfully applied releases are recorded locally to prevent duplicate execution.

The manager retrieves files using immutable release tags. It does not execute changing files from the `main` branch.

## Repository Structure

The root of this repository contains the files used to prepare the next update:

```text
AlcorUpdates/
├── README.md
└── update.sh
```

Each published release must contain:

```text
README.md       # Release notes displayed to the user
update.sh       # Instructions executed when the user accepts
```

Each release tag preserves its own version of these files.

For example, the files under `v1.1` remain associated with `v1.1`, even after the `main` branch changes.

## Publishing Updates

1. Update the root-level `README.md` with the changes included in the next update.
2. Write the corresponding update procedure in `update.sh`.
3. Test the update procedure on a suitable Alcor installation.
4. Commit both files to the `main` branch.
5. Open **Releases → Draft a new release**.
6. Create a new tag, such as `v1.1`, targeting the tested `main` commit.
7. Publish the release as a stable release.

**Important:** Pushing changes to `main` does not publish an update. Only a published GitHub Release makes an update available to the update manager.

Never reuse or move a previously published release tag.

## Responsibilities

### alcor-update — Central Update Manager

The ISO includes the permanent `alcor-update` command.

It is responsible for:

- Checking the latest published release.
- Displaying the release URL and notes.
- Asking for explicit `y/N` confirmation.
- Downloading and executing the update script associated with the exact release tag.
- Recording installed releases and update history.

The manager remains generic and does not contain component-specific installation logic.

### Release update.sh — Update Procedure

Each release defines its own update operations.

An update may modify:

- AlcorLAND
- Alcor core components
- Algol environment
- Pacman configuration
- System services
- Other Alcor-maintained components

Each update script is responsible for:

- Checking prerequisites.
- Backing up existing files before modifications.
- Downloading files from official Alcor sources.
- Verifying downloaded files.
- Applying changes safely.
- Restoring backups when a recoverable operation fails.
- Returning a non-zero exit status if the update fails.

Update scripts should support every system version they claim to support. Dependencies on previous migrations must be checked explicitly.

## Local Update State

The update manager stores its local state under:

```text
/var/lib/alcor-update/
├── applied/       # Successfully installed release markers
├── releases/      # Saved release notes and update scripts
└── history.log    # Update attempt history
```

This state belongs to the installed system, not the ISO build environment.

## Security

Release update scripts execute with administrative privileges because system updates may need to modify protected files and services.

Therefore:

- Review and test every update script before publishing.
- Download components only from trusted Alcor-controlled sources.
- Verify downloaded archives and checksums.
- Never publish credentials, access tokens, or private keys.
- Do not publish experimental changes as stable releases.

Release notes describe the update, but they are not a substitute for reviewing its script.

## Project Status

AlcorUpdates defines the centralized, release-based update architecture for Alcor GNU/Linux.

The update manager and release procedures should be tested together on a disposable Alcor installation before production use.

---

**One command. One update entry point. Release-specific procedures.**

**Alcor GNU/Linux**
