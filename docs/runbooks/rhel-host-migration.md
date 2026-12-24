# RHEL Host Update Checklist

**Status:** Pending verification on `ifrit-rhel`. The reorganized repository and revised snapshot helper have not been tested on the RHEL host.

[Project overview](../../README.md) | [Day 1 runbook](day-1-setup.md) | [sp-tri lab](../../labs/sp-tri/README.md)

## 1. Update the Repository

- [ ] Ensure the repository changes have been committed and made available to the RHEL host.
- [ ] On RHEL, inspect the existing checkout before updating it:

  ```bash
  cd ~/labs/eecc
  git status --short
  git --no-pager log -3 --oneline
  ```

- [ ] Preserve or reconcile any local work before pulling. If the branch has diverged or the update would overwrite local files, stop and resolve that first.
- [ ] Once the update is available and the checkout is ready, update using the appropriate branch. For a fast-forward update on the current tracking branch:

  ```bash
  git pull --ff-only
  ```

- [ ] Verify the new locations:

  ```bash
  ls -l ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml
  ls -l ~/labs/eecc/labs/sp-tri/configs/
  ls -l ~/labs/eecc/labs/smoke/smoke.clab.yml
  ```

The old topology and snapshot paths under `jncis-sp/` have moved. Existing local scripts and shell functions are not updated by pulling the repository.

## 2. Update Local Helpers

- [ ] Back up `~/.bashrc` locally before editing; it may contain sensitive lab settings.
- [ ] Replace the existing `lab-snap` function with the current definition in [Day 1 runbook section 3.3](day-1-setup.md#33-the-lab-snap-shell-function-bashrc). Reload the shell and verify the function definition with `type lab-snap`.
- [ ] Check `lab-ls`, `lab-ssh`, aliases, and any other local scripts for old `jncis-sp` paths. Update any affected references to the new lab locations. These helpers are local to the host and are not provided by the repository.
- [ ] Note that the documented replacement supports `sp-tri` only. It automatically commits changed snapshots; `--push` also pushes the current branch without a review pause.

## 3. Prepare SSH Access

- [ ] Confirm `sshpass` is installed with `command -v sshpass`.
- [ ] Set and export `SSHPASS` in the shell that will run snapshots. For an interactive shell:

  ```bash
  read -rs -p 'Lab password: ' SSHPASS
  echo
  export SSHPASS
  ```

  For unattended use, provision the variable securely in that environment. Do not commit credentials or paste them into public documentation.
- [ ] Verify each router's SSH host-key fingerprint through a trusted channel and add the verified key to the user's `known_hosts`. The updated helper enables strict host-key checking; unexpected or changed keys must be investigated before proceeding.

## 4. Verify the Lab and Snapshot Workflow

- [ ] Check the cold-storage mount without changing it:

  ```bash
  findmnt -no SOURCE,TARGET,FSTYPE,OPTIONS /mnt/eecc-cold
  ```

  Confirm it is the intended filesystem and mounted read-write. Follow the [Day 1 runbook](day-1-setup.md#22-repair-external-ext4-cold-storage-if-mounted-read-only) if it needs attention; its device and UUID examples are host-specific.
- [ ] Inspect the topology using its new path. Deploy it only if needed:

  ```bash
  sudo containerlab inspect --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml
  ```

  The saved `.set` files are redacted records, not startup configs automatically loaded by the topology.
- [ ] With all three routers running and SSH access verified, run `lab-snap sp-tri` **without `--push`** for the initial check. This still creates a local Git commit if the snapshot changed.
- [ ] Confirm all three routers were exported, inspect the filtered files in `labs/sp-tri/configs/`, and check the local and cold-storage snapshot directories. Keep raw exports private. Automated redaction is not exhaustive.
- [ ] Inspect `git status` and the new local commit before enabling `--push`. A push publishes all unpushed commits on the current branch. Cold-storage copying happens after Git operations, so a transfer failure can occur after a commit or push.

Record actual results or problems in the [sp-tri lab page](../../labs/sp-tri/README.md) once verified.
