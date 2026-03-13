# Troubleshooting Log — All Phases

Every problem encountered and resolved during the homelab build.

## Phase 2

### 1. Ubuntu Subnet Format Error
- **Phase:** 2F (SOC-01 build)
- **Symptom:** Ubuntu installer error: `192.168.58.60 is not contained in 255.255.255.0/24`
- **Root cause:** Used subnet mask format instead of CIDR network notation
- **Fix:** Enter `192.168.58.0/24` (not `255.255.255.0/24`)
- **Skill demonstrated:** CIDR notation understanding

### 2. QEMU Guest Agent Scary Output
- **Phase:** 2F (SOC-01 build)
- **Symptom:** `systemctl enable --now qemu-guest-agent` showed warnings
- **Root cause:** Normal startup output, not an actual failure
- **Fix:** Verified with `systemctl status qemu-guest-agent` — showed `active (running)`
- **Skill demonstrated:** Check actual state, don't panic at stderr

## Phase 3

### 3. Wrong Velociraptor Download (repo URL)
- **Phase:** 3C (Velociraptor install)
- **Symptom:** Downloaded file contained HTML, not a binary
- **Root cause:** Used GitHub repo URL instead of Releases page binary
- **Fix:** Downloaded correct binary from GitHub Releases → Assets → Linux AMD64
- **Skill demonstrated:** Software distribution and supply chain awareness

### 4. Wrong Velociraptor Download (.sig file)
- **Phase:** 3C (Velociraptor install)
- **Symptom:** Downloaded file was tiny and `file` command showed "data"
- **Root cause:** Downloaded the `.sig` signature file, not the executable
- **Fix:** Selected the correct asset (binary without .sig extension)
- **Skill demonstrated:** File verification, understanding release artifacts

### 5. Velociraptor GUI Bound to 127.0.0.1
- **Phase:** 3C (Velociraptor install)
- **Symptom:** Could not access Velociraptor GUI from main PC
- **Root cause:** Config wizard set GUI bind address to `127.0.0.1:8889`
- **Fix:** Edited config to use `0.0.0.0:8889`
- **Skill demonstrated:** Network binding, service accessibility debugging

### 6. BookStack APP_KEY Missing
- **Phase:** 3D (BookStack install)
- **Symptom:** Container logs: `The application key is missing, halting init!`
- **Root cause:** Laravel requires APP_KEY for encryption; Docker compose didn't generate it
- **Fix:** Generated key via container exec, added to .env, restarted stack
- **Skill demonstrated:** Container troubleshooting, application configuration

## Phase 4

### 7. Thin Pool Overprovisioning
- **Phase:** 4L (VICTIM-01 snapshot)
- **Symptom:** Warnings about thin volume sizes exceeding pool and VG
- **Root cause:** RAM-included snapshots + pre-Phase-3 snapshots consumed real space
- **Fix:** Deleted RAM states, removed stale snapshots, pool dropped from 83% to 65%
- **Skill demonstrated:** Linux storage management, LVM thin provisioning

### 8. SSH Timeout to Proxmox
- **Phase:** 4 (storage investigation)
- **Symptom:** `ssh root@192.168.58.50` connection timed out
- **Root cause:** Proxmox IP was 192.168.58.29, not .50
- **Fix:** Used Proxmox web UI node shell instead
- **Skill demonstrated:** Basic network troubleshooting, using alternative access methods

### 9. .gitignore Named Incorrectly (.gitignore.md)
- **Phase:** 4 (GitHub push)
- **Symptom:** `git status` showed Lab-Secrets-OFFLINE.txt staged for commit
- **Root cause:** File was named `.gitignore.md` instead of `.gitignore`
- **Fix:** Renamed to `.gitignore` (no extension), unstaged all files, re-added
- **Skill demonstrated:** Git security hygiene, credential protection
- **Lesson:** Git only recognizes the exact filename `.gitignore` — no extensions

### 10. Thin Pool Full — Snapshot Creation Failed
- **Phase:** 4V (VICTIM-02 snapshot)
- **Symptom:** `Cannot create new thin volume, free space in thin pool pve/data reached threshold`
- **Root cause:** VICTIM-02 Windows install filled remaining thin pool space; pool at ~100%
- **Fix:** Extended thin pool with remaining 16 GiB PV reserve: `lvextend -l +100%FREE pve/data`
- **Prevention:** ATK-01 and all future VMs will use HDD storage instead of NVMe thin pool
- **Skill demonstrated:** LVM thin pool management, capacity planning, emergency storage response
- **Lesson:** Always track actual vs. provisioned space; thin provisioning hides real usage
