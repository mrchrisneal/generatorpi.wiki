# Self Updater

GeneratorPi contains an integrated update mechanism to download and apply software updates directly from GitHub.

The two-stage flow surfaces in the Web UI as a staged/verified prompt (nothing changed yet) and, after applying, a completion modal:

<p align="center">
  <img src="https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/updater-staged.png" alt="Update modal — staged and verified, ready to apply" width="380">
  <img src="https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/updater-complete.png" alt="Update modal — update completed successfully" width="380">
</p>

## Update Architecture

The updater executes updates in two distinct stages to protect system integrity and prevent service downtime:

### Stage 1: Preparation (Non-Destructive)
1. **Dependency Check**: `manifest.json` declares the runtime dependencies the release needs (import
   module, apt package, whether it's required, and the feature it enables). The updater checks each
   against the device and lists anything missing along with a copy-able one-liner, e.g.
   `sudo apt install -y python3-py-vapid python3-http-ece`. **It never installs anything itself** — auto-running
   `apt` on a headless box would need broad privileged access and could hang the update over a flaky
   link — it only tells you what to run. A missing *required* dependency is logged as an error; a missing
   *optional* one (e.g. a Web Push library) is a warning and just means that feature stays off until you
   install it and restart. This is why an in-app update never installs new apt packages on its own: file
   swap + restart only. Run the printed command (or `./setup.sh reinstall`, which installs all
   dependencies) afterward to pick up anything new.
2. **Download and Staging**: Files are downloaded to the temporary `.update_staging` directory. The running installation remains untouched.
3. **Integrity Validation**: The SHA-256 hash of each staged file is verified against the checksums inside the repository's `manifest.json`.
4. **Local Backup**: A ZIP archive snapshot of the running installation is written to the `backups/` directory before any file modification.
5. **Decision Pause**: The updater blocks and enters the `staged` status. If local modifications or warnings are present, the updater waits for user instructions. If you click `REVERT`, the staged files are cleaned up and the update cancels safely without modifications.

### Stage 2: Application (Destructive)
Once the user confirms the update by clicking `UPDATE` (or sending a `proceed` choice to the API):
1. **File Swap**: The application overwrites its files with the staged versions.
2. **Service Reload**: The application restarts the background process. On managed systemd setups, this triggers a systemd service restart.
3. **Rollback Safety**: If an unrecoverable failure occurs during Stage 2, the updater falls back, restores files from the Stage 1 ZIP backup, and returns to the previous version.

### Per-Stage Warning/Error Summary
At the end of each stage, if any warnings or errors were logged during that stage, the update log ends
with a colored count line — a yellow `[WARNING] Stage N: X warnings encountered` and/or a red
`[ERROR] Stage N: Y errors encountered` — so problems (like the dependency check above) can't be missed
by scrolling past them. A clean stage adds no line. This is purely additive to the existing warning
banner.

### Manifest Forward-Compatibility
The updater only reads the manifest keys it understands and ignores anything else, so a future release
can add new manifest fields (as this release did with `dependencies`) without breaking older installs
checking for updates.

---

## Endpoint Sequence

The Web UI drives updates through these endpoints:

### GET `/api/check-update`
Compares the local version string against the remote version published at `https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/VERSION`. Results are cached for five minutes to avoid hitting GitHub API limit ceilings during active browsing. Passing `?fresh=1` forces a live check.

### GET `/api/update/changelog`
Fetches the release notes or recent commit changelogs for display in the update prompt modal.

### POST `/api/update/start`
Spawns a background thread to begin the download and validation processes.

### GET `/api/update/status`
Returns live progress updates of the installation thread (`checking`, `downloading`, `verifying`, `backing_up`, `staged`, `restarting`, `failed`).

### POST `/api/update/decide`
Sends user confirmation to proceed or cancel. Payload takes `{"choice": "proceed"}` or `{"choice": "revert"}`.

### GET `/api/update/result`
On restart, the client queries this endpoint to fetch the exit code and logs of the last swap.

### POST `/api/update/result/ack`
Acknowledges the results and clears the temporary outcome files from disk.

---

## Command Line Updates

Updates can also be run via shell scripts:

### Standard Update script
Run the update script in the application folder:
```bash
~/generatorpi/update.sh
```

### Remote Update command
Run the script over SSH from a workstation:
```bash
ssh pi@generatorpi "~/generatorpi/update.sh"
```
