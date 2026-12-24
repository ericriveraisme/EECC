# JNCIS-SP Lab Runbook: Day 1 Spin-Up, Snapshotting, and Cold Storage

**Repository:** `ericriveraisme/EECC` (`~/labs/eecc`)\
**Host OS:** Red Hat Enterprise Linux 10.3 (`ifrit-rhel`, dual-booted with Ubuntu)\
**Objective:** Build and operate a repeatable, version-controlled `vJunos-router` lab environment for JNCIS-SP study using Containerlab and Podman, with automated redaction and persistent read-write cold storage for raw backups.

[Project overview](../../README.md) | [sp-tri lab](../../labs/sp-tri/README.md)

---

## 1. Architecture Overview

The lab separates **ephemeral lab runtime**, **public version control**, and **private cold storage** into distinct layers:

* **Container Runtime:** Rootful **Podman** (`sudo podman`) to manage Containerlab network namespaces, veth pairs, and `vrnetlab` QEMU/KVM wrappers.
* **Topology Orchestration:** **Containerlab** (`--runtime podman`) deploying `sp-tri.clab.yml`, wiring point-to-point links, and assigning management IPv4 addressing on `172.20.20.0/24`.
* **Virtual Routers:** `vrnetlab` `juniper_vjunos-router` (e.g., `26.2R1.7`), hosting a virtualized Junos VM inside a container wrapper.
* **End Hosts (Optional):** Alpine Linux containers for edge/LAN reachability, ECMP, and policy validation.
* **Version Control (Public GitHub):** `~/labs/eecc` (`git@github.com:ericriveraisme/EECC.git`) tracks `.clab.yml` topologies, `.gitignore`, and **redacted** Junos `.set` exports.
* **Cold Storage (External ext4):** Partition `/dev/sda1` labeled `EECC-COLD` (`UUID=258a0721-092d-4be6-8fc3-139304d5d658`), mounted persistently as read-write at `/mnt/eecc-cold`, storing timestamped **raw** snapshot bundles (unredacted `.set` exports and optional container tarballs).

### Storage & Repository Flow

1. `lab-snap` connects to each running router via SSH (`sshpass`).
2. **Raw** Junos `.set` configs are written to `~/lab-snapshots/<lab>-<timestamp>/`.
3. Filtered `.set` configs are written to `~/labs/eecc/labs/<lab>/configs/`.
4. A guard checks for some Junos hashes before automatically committing and optionally pushing. Neither the filter nor the guard catches every possible secret; review exports and Git history before publishing.
5. If `/mnt/eecc-cold` is verified as mounted `rw`, the raw timestamped bundle is copied to `/mnt/eecc-cold/lab-snapshots/<lab>/`.

---

## 2. Day 1 Prerequisites & Environment Setup

### 2.1 Install `sshpass` Directly

Do not rely on RHEL's on-demand `command-not-found` / PackageKit prompt during automated exports. Interactive package-install messages will pollute redirected stdout and end up written into `.set` files.

```bash
sudo dnf install -y sshpass
command -v sshpass
```

Expected output: `/usr/bin/sshpass`.

The topology uses a locally built `localhost/vrnetlab/juniper_vjunos-router:26.2R1.7` image; obtain the Junos image through the appropriate Juniper channels and build it with vrnetlab before deploying. KVM, Podman, and Containerlab must also be available on the host.

The snapshot example below reads the lab password from the exported `SSHPASS` environment variable rather than embedding it in the command. Set it in the local environment using your preferred secure method. For an interactive shell, `read -rs -p 'Lab password: ' SSHPASS; echo; export SSHPASS` prompts once; unattended shells need their own provisioned environment. Before running unattended snapshots, verify each router's SSH host-key fingerprint through a trusted channel and add it to your user's `known_hosts`; host-key checking remains enabled. Key-based authentication is preferable when configured.

### 2.2 Repair External `ext4` Cold Storage (If Mounted Read-Only)

**Host-specific example:** The device, UUID, and mount paths below belong to this lab host. Do not copy them to another system without identifying and verifying its storage device and mount points. Filesystem repair requires the target filesystem to be unmounted.

If `/dev/sda1` (`EECC-COLD`) falls back to read-only (`ro`) after a power event or dual-boot switch, unmount **every** mount point referencing the partition before running `e2fsck`:

```bash
sudo umount /mnt/eecc-cold /mnt/sda1 2>/dev/null || true
sudo e2fsck -pf /dev/sda1
sudo mount -t ext4 -o rw,defaults,nofail UUID=258a0721-092d-4be6-8fc3-139304d5d658 /mnt/eecc-cold
findmnt -no TARGET,FSTYPE,OPTIONS /dev/sda1
```

Expected output: `/mnt/eecc-cold ext4 rw,relatime,seclabel`.

### 2.3 Persist `/mnt/eecc-cold` in `/etc/fstab`

Target the partition **UUID** (not the raw disk device) and always include `nofail` plus a `systemd` timeout so an unplugged drive never drops RHEL into emergency mode during boot.

```bash
# Back up fstab and verify partition UUID
sudo cp /etc/fstab /etc/fstab.bak.$(date +%Y%m%d-%H%M%S)
blkid /dev/sda1

# Append entry only if not already present
grep -n '/mnt/eecc-cold' /etc/fstab || \
  echo 'UUID=258a0721-092d-4be6-8fc3-139304d5d658 /mnt/eecc-cold ext4 defaults,nofail,x-systemd.device-timeout=15s 0 2' | sudo tee -a /etc/fstab

# Reload systemd and dry-run the fstab generator
sudo systemctl daemon-reload
TMP_GEN=$(mktemp -d)
/usr/lib/systemd/system-generators/systemd-fstab-generator "$TMP_GEN" "$TMP_GEN" "$TMP_GEN"
ls -la "$TMP_GEN"/*eecc* 2>/dev/null || true
rm -rf "$TMP_GEN"

# Mount and verify
sudo mount -a
findmnt -no SOURCE,TARGET,FSTYPE,OPTIONS /mnt/eecc-cold
```

Verify the generated unit is non-blocking on boot:

```bash
systemctl show -p Wants,Before,Requires mnt-eecc\x2dcold.mount
```

### 2.4 Check for Duplicate Mounts or Snapshots

To inspect active mount points under `/mnt` and verify no duplicate targets exist in `/etc/fstab`:

```bash
findmnt -R /mnt -o TARGET,SOURCE,FSTYPE,OPTIONS
grep -nE '/mnt' /etc/fstab
awk '$2 ~ /^\/mnt/ {print $2}' /etc/fstab | sort | uniq -d
```

To check **only** `/mnt/eecc-cold` for byte-identical snapshot files (avoiding Steam/Proton prefix duplicates on other mounts):

```bash
find /mnt/eecc-cold -type f -printf '%s\t%p\n' 2>/dev/null \
  | sort -n \
  | awk -F'\t' 'seen[$1]++ {if (seen[$1]==2) print prev[$1]; print $0} {prev[$1]=$0}' \
  | cut -f2- \
  | xargs -r sha256sum \
  | sort \
  | uniq -w64 -D
```

---

## 3. Repository Hygiene & Secret Redaction

### 3.1 Align the Canonical Git Remote

If GitHub reports a repository rename/case change, align `origin` to the canonical URL:

```bash
git -C ~/labs/eecc remote set-url origin git@github.com:ericriveraisme/EECC.git
git -C ~/labs/eecc remote -v
```

### 3.2 Why `.gitignore` Alone Is Not Enough

The repository `.gitignore` properly blocks:

* Containerlab runtime state (`clab-*/`, `*.clab.yml.bak`, `*.clab.yml.annotations.json`)
* Private keys and certs (`*.key`, `*.pem`, `*.crt`, `id_rsa*`, `authorized_keys`)
* Environment files and vaults (`.env`, `secrets.yml`, `vault_pass*`)
* Junos licenses/archives (`license.key`, `*.lic`, `*.conf.gz`)
* VM disk images and container tarballs (`*.qcow2`, `*.img`, `*.tar*`, `vrnetlab/`)

However, **tracked `.set` files bypass `.gitignore`**, and filename patterns cannot match inline Junos credentials such as:

* `set system root-authentication encrypted-password "$6$..."`
* `authentication-key`, `pre-shared-key`, `secret`
* `snmp community` strings

*Note:* Always ensure comment headers in `.gitignore` begin with `#` (e.g., `# --- Containerlab Runtime & Generated State ---`).

### 3.3 The `lab-snap` Shell Function (`~/.bashrc`)

After moving to this repository layout, update the existing local `lab-snap` function as shown below. This example targets `sp-tri` and keeps the existing automatic commit and optional `--push` behavior. Confirm that all expected routers were exported. **It can publish without a review pause:** its filters and hash check are not comprehensive, so inspect exports and history before enabling `--push`. A push publishes the current branch's unpushed commits, not just the snapshot. Raw snapshots and image archives may contain credentials; restrict access to both local and cold-storage copies.

The repository is assumed to be at `~/labs/eecc`. The separately defined local `lab-ls` and `lab-ssh` helpers are not supplied by this repository. Replace the old function in `~/.bashrc` with the definition below and reload the shell before using it. Update any other local helper paths after moving the files; editing this runbook does not change `~/.bashrc` on the RHEL host.

The cold-storage copy is attempted after Git operations. A failed or unavailable cold-storage transfer therefore reports an error even if the snapshot was already committed or pushed.

```bash
lab-snap() {
  local lab="${1:?Usage: lab-snap <lab-name> [--images] [--push]}"
  shift
  if [[ "$lab" != "sp-tri" ]]; then
    echo "ERROR: This example supports sp-tri only." >&2
    return 1
  fi
  local do_images=0 do_push=0
  local arg
  for arg in "$@"; do
    case "$arg" in
      --images) do_images=1 ;;
      --push) do_push=1 ;;
      *) echo "ERROR: Unknown option: $arg" >&2; return 1 ;;
    esac
  done

  local ts
  ts="$(date +%Y%m%d-%H%M%S)"
  local repo="$HOME/labs/eecc"
  local lab_dir="${repo}/labs/${lab}"
  local topology="${lab_dir}/${lab}.clab.yml"
  local repo_cfg="${lab_dir}/configs"
  local snap_dir="$HOME/lab-snapshots/${lab}-${ts}"
  local cold_dir="/mnt/eecc-cold/lab-snapshots/${lab}"

  [[ -f "$topology" ]] || { echo "ERROR: Topology not found: $topology" >&2; return 1; }
  [[ -n "${SSHPASS:-}" ]] || { echo "ERROR: Set SSHPASS locally before running lab-snap." >&2; return 1; }
  mkdir -p "$repo_cfg" "$snap_dir" || return 1
  cp -a "$topology" "$snap_dir/" || return 1

  # Discover running nodes for this lab
  local nodes
  nodes=$(sudo containerlab inspect --runtime podman -t "$topology" --format json \
    | grep -oE '"name": "clab-[^"]+"' | sed -E "s/.*clab-${lab}-([^\"]+)\"/\1/" | sort -u)

  if [[ -z "$nodes" ]]; then
    echo "ERROR: No running nodes found for lab '${lab}'."
    return 1
  fi

  local node ip saved=0
  for node in $nodes; do
    [[ "$node" == host* ]] && continue
    ip=$(sudo containerlab inspect --runtime podman -t "$topology" --format json \
      | grep -A 6 "\"name\": \"clab-${lab}-${node}\"" | grep '"ipv4_address"' | head -n 1 | cut -d'"' -f4 | cut -d'/' -f1)
    if [[ -n "$ip" ]]; then
      local raw_file="${snap_dir}/${node}.set"
      local git_file="${repo_cfg}/${node}.set"
      if sshpass -e ssh -o StrictHostKeyChecking=yes \
           "admin@${ip}" "show configuration | display set" > "$raw_file"; then
        # Redact common Junos secrets before writing to the public Git repo
        sed -E \
          -e 's/(encrypted-password ).*/\1"<REDACTED>"/' \
          -e 's/(authentication-key ).*/\1"<REDACTED>"/' \
          -e 's/(pre-shared-key ).*/\1"<REDACTED>"/' \
          -e 's/(secret ).*/\1"<REDACTED>"/' \
          -e 's/(snmp community )[^ ]+/\1"<REDACTED>"/' \
          "$raw_file" > "$git_file" || return 1
        echo "OK: Exported ${node} (raw -> snapshot, redacted -> repo)"
        saved=1
      else
        rm -f "$raw_file"
        echo "ERROR: Could not SSH/export config from ${node} (${ip})" >&2
        return 1
      fi
    else
      echo "ERROR: No management address found for ${node}." >&2
      return 1
    fi
  done
  [[ "$saved" -eq 1 ]] || { echo "ERROR: No router configurations exported." >&2; return 1; }

  if [[ "$do_images" -eq 1 ]]; then
    for node in $nodes; do
      local cname="clab-${lab}-${node}"
      local tag="localhost/vrnetlab/vjunos-snap:${lab}-${node}-${ts}"
      sudo podman commit "$cname" "$tag" >/dev/null || return 1
      sudo podman save -o "${snap_dir}/${node}.tar" "$tag" || return 1
      echo "OK: Committed & saved image ${tag} -> ${snap_dir}/${node}.tar"
    done
  fi

  # Pre-commit guard: block Git commit if a Junos $6$ / $9$ hash slipped through
  if grep -rnE '\$[69]\$' "$repo_cfg"; then
    echo "BLOCKED: Unredacted Junos hash detected in ${repo_cfg}! Aborting Git commit." >&2
    return 1
  else
    local grep_status=$?
    if [[ "$grep_status" -ne 1 ]]; then
      echo "ERROR: Unable to scan exports for hashes." >&2
      return 1
    fi
  fi
  local cfg_path="labs/${lab}/configs" topology_path="labs/${lab}/${lab}.clab.yml"
  git -C "$repo" add -- "$cfg_path" "$topology_path" || return 1
  if ! git -C "$repo" diff --cached --quiet -- "$cfg_path" "$topology_path"; then
    git -C "$repo" commit -m "lab-snap: ${lab} ${ts}" -- "$cfg_path" "$topology_path" || return 1
    echo "OK: Committed filtered configs to EECC git repo."
  else
    echo "INFO: No config diffs to commit."
  fi
  if [[ "$do_push" -eq 1 ]]; then
    git -C "$repo" push || return 1
    echo "OK: Pushed current branch to GitHub."
  fi

  # Cold storage transfer (receives raw snapshot)
  if mountpoint -q /mnt/eecc-cold && findmnt -no OPTIONS /mnt/eecc-cold | grep -qvE '(^|,)ro(,|$)'; then
    mkdir -p "$cold_dir" || return 1
    cp -a "$snap_dir" "${cold_dir}/" || return 1
    echo "CONFIRMED: Raw snapshot transferred to cold storage (${cold_dir}/${lab}-${ts})."
  else
    echo "SKIPPED COLD XFER: /mnt/eecc-cold is not mounted read-write. Local snapshot kept at: ${snap_dir}"
    return 1
  fi
}
```

### 3.4 Auditing `origin/main` Without Paging

When verifying what reached GitHub, use `--no-pager` so `git show` does not pause inside `less` (press `q` if it does):

```bash
git -C ~/labs/eecc fetch origin
git -C ~/labs/eecc --no-pager show --stat origin/main
git -C ~/labs/eecc --no-pager show origin/main -- labs/sp-tri/configs/*.set
git -C ~/labs/eecc grep -nE '(encrypted-password|secret|authentication-key|community)' || true
```

---

## 4. Spinning Up a Topology (`sp-tri`)

### 4.1 Deploy & Inspect

```bash
sudo containerlab deploy --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml
sudo containerlab inspect --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml
```

### 4.2 Verify Data-Plane Interfaces

Containerlab wires point-to-point links without assigning Junos `inet` addresses. Use the management address from the inspect output to connect. Replace `ROUTER_MANAGEMENT_IP` below with the address, and verify the host-key fingerprint through a trusted channel:

```bash
ssh admin@ROUTER_MANAGEMENT_IP
```

```text
show interfaces terse | match ge-0/0
```

### 4.3 Assign Point-to-Point `/30` Test Addresses

Configure link addressing (example for `r1` <-> `r2`) and test reachability before layering loopbacks (`lo0.0`), OSPF/IS-IS, or Alpine hosts:

```text
configure
set interfaces ge-0/0/0 unit 0 family inet address 10.0.12.1/30
commit
```

```text
ping 10.0.12.2 rapid count 5
```

---

## 5. Routine Operations: Snapshot, Tear-Down, and Reboot

### 5.1 Routine Snapshot & Push

```bash
lab-snap sp-tri --push
```

Verify both destinations:

```bash
grep -n "encrypted-password" ~/labs/eecc/labs/sp-tri/configs/r1.set
ls -la /mnt/eecc-cold/lab-snapshots/sp-tri/
```

### 5.2 Clean Tear-Down (Before Dual-Boot Switch to Ubuntu)

```bash
lab-snap sp-tri --push
sudo containerlab destroy --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml --cleanup
sudo podman ps -a --filter "name=clab-sp-tri"
ip netns list | grep -E 'clab|sp-tri' || true
sync
sudo systemctl reboot
```

### 5.3 Post-Reboot Verification (Back in RHEL 10.3)

```bash
findmnt -no SOURCE,TARGET,OPTIONS /mnt/eecc-cold
ls -la /mnt/eecc-cold/lab-snapshots/sp-tri/
sudo containerlab deploy --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml
```