# Infrastructure Maintenance Report — Online LVM Storage Expansion

**Date:** 2026-12-24  
**Host:** homelab-server  
**Platform:** Ubuntu Server 26.04.1 LTS / VMware  
**Change Type:** Storage Provisioning / Preventive Maintenance  
**Result:** Successful — All production containers healthy  

---

## 1. Objective

Reduce root filesystem utilization and provide additional storage capacity for Minecraft, Jellyfin, Uptime Kuma, and future application data without increasing the VMware virtual disk size.

### Maintenance Goals

- Reduce filesystem utilization below 55%.
- Expand the existing logical volume.
- Preserve existing application data.
- Validate automatic service recovery following a VM reboot.
- Perform online filesystem expansion.
- Retain unallocated LVM capacity for future expansion.
- Minimize production service interruptions.

---

## 2. Storage Architecture

### Before Expansion

```text
VMware Virtual Disk (sda): 50 GiB
├── sda1: 1 MiB
├── sda2: 2 GiB (/boot)
└── sda3: 48 GiB (Physical Volume)
    └── ubuntu-vg (Volume Group)
        ├── ubuntu-lv: 24 GiB (ext4, mounted at /)
        └── Unallocated Reserve: 24 GiB
```

### After Expansion

```text
VMware Virtual Disk (sda): 50 GiB
├── sda1: 1 MiB
├── sda2: 2 GiB (/boot)
└── sda3: 48 GiB (Physical Volume)
    └── ubuntu-vg (Volume Group)
        ├── ubuntu-lv: 40 GiB (ext4, mounted at /)
        └── Unallocated Reserve: 8 GiB
```

### LVM Terminology

| Component | Definition | Configuration |
|---|---|---|
| Physical Volume (PV) | Storage device or partition assigned to LVM | /dev/sda3 |
| Volume Group (VG) | Pool of available physical storage | ubuntu-vg |
| Logical Volume (LV) | Storage allocated from the volume group | ubuntu-lv |
| Filesystem | Structure used to store and organize files | ext4 |
| Mount Point | Directory where the filesystem is accessible | / |

LVM allows administrators to dynamically allocate storage without creating additional traditional partitions.

---

## 3. Storage Capacity Report

| Metric | Before | After |
|---|---:|---:|
| VMware Virtual Disk | 50 GiB | 50 GiB |
| Volume Group Capacity | 48 GiB | 48 GiB |
| Root Logical Volume | 24 GiB | 40 GiB |
| Used Filesystem Storage | 19 GiB | 19 GiB |
| Available Filesystem Storage | 4.1 GiB | 20 GiB |
| Filesystem Utilization | 82% | 49% |
| Unallocated LVM Reserve | 24 GiB | 8 GiB |

### Results

- Logical volume capacity increased by approximately 67%.
- Filesystem utilization decreased by 33 percentage points.
- Available filesystem storage increased approximately 4.9 times.
- No additional physical hardware was required.
- No container restart was observed during the expansion.

---

## 4. Maintenance Runbook

The following procedure includes commands executed during the operation and recommended preparation steps for future maintenance.

### Step 1 — Inspect Storage Capacity

```bash
lsblk
df -h
df -Th /
sudo lvs
sudo pvs
sudo vgs
```

| Command | Purpose |
|---|---|
| `lsblk` | Display disks, partitions, logical volumes and mount points |
| `df -h` | Display filesystem utilization |
| `df -Th /` | Verify root filesystem type and capacity |
| `sudo lvs` | Inspect logical volumes |
| `sudo pvs` | Inspect physical volumes |
| `sudo vgs` | Inspect volume groups and unallocated capacity |

### Confirmed Configuration

| Parameter | Value |
|---|---|
| Physical Volume | /dev/sda3 |
| Volume Group | ubuntu-vg |
| Logical Volume | ubuntu-lv |
| Filesystem | ext4 |
| Mount Point | / |
| Pre-expansion VG Reserve | 24 GiB |

### Optional — Investigate Storage Consumption

```bash
sudo docker system df
sudo docker ps -a --size
sudo du -xh --max-depth=1 / | sort -hr
sudo du -h --max-depth=1 /home/aden | sort -hr
sudo journalctl --disk-usage
```

| Command | Purpose |
|---|---|
| `docker system df` | Inspect Docker storage consumption |
| `docker ps -a --size` | Inspect container writable layer sizes |
| `du` | Identify directories consuming storage |
| `sort -hr` | Sort results by size in descending order |
| `journalctl --disk-usage` | Inspect system journal storage consumption |

---

### Step 2 — Verify Infrastructure Health

```bash
sudo docker ps
sudo docker stats --no-stream
free -h
uptime
tailscale status
```

| Command | Purpose |
|---|---|
| `docker ps` | Verify running containers and health |
| `docker stats --no-stream` | Capture container resource utilization |
| `free -h` | Inspect system memory utilization |
| `uptime` | Inspect system uptime and load averages |
| `tailscale status` | Verify Tailscale daemon and peer status |

---

### Step 3 — Verify Container Restart Policies

```bash
sudo docker inspect --format '{{.Name}}: {{.HostConfig.RestartPolicy.Name}}' $(sudo docker ps -aq)
```

### Restart Policy Report

| Container | Restart Policy | Expected Automatic Startup |
|---|---|---|
| uptime-kuma | unless-stopped | Yes |
| minecraft-test-minecraft-1 | unless-stopped | Yes |
| jellyfin | unless-stopped | Yes |
| minecraft-minecraft-1 | no | No |
| inspiring_turing | no | No |

### Restart Policy Reference

| Policy | Behavior |
|---|---|
| always | Automatically restart the container |
| unless-stopped | Automatically restart unless manually stopped |
| on-failure | Restart following qualifying application failures |
| no | Requires manual startup |

Verify Docker and Tailscale are enabled at boot:

```bash
systemctl is-enabled docker tailscaled
```

Expected output:

```text
enabled
enabled
```

Avoid manually stopping production containers configured with
`unless-stopped` before shutting down the VM.

---

### Step 4 — Verify Host Storage and Backup Readiness

On the Windows VMware host, run PowerShell:

```powershell
Get-PSDrive -PSProvider FileSystem
```

Verify:

- Sufficient physical SSD capacity.
- Sufficient capacity for VMware snapshot growth and consolidation.
- A recent, recoverable Minecraft backup.
- Independent backup storage, preferably outside the physical host.

### Snapshot vs. Backup

| Feature | Snapshot | Backup |
|---|---|---|
| Purpose | Short-term rollback | Disaster recovery |
| Depends on original virtual disk | Yes | No |
| Protects against physical SSD failure | No | If stored separately |
| Appropriate before infrastructure changes | Yes | Yes |
| Appropriate for long-term retention | No | Yes |

A VMware snapshot is not a substitute for an independent backup.

---

### Step 5 — Prepare Minecraft for Maintenance

Navigate to the Minecraft Compose directory:

```bash
cd ~/minecraft-test
```

Check connected players:

```bash
sudo docker compose exec minecraft rcon-cli list
```

If players are connected, notify them:

```bash
sudo docker compose exec minecraft rcon-cli say "Scheduled storage maintenance. Server will be temporarily unavailable."
```

Wait for players to disconnect.

Flush world data to disk:

```bash
sudo docker compose exec minecraft rcon-cli save-all flush
```

Keep players disconnected until maintenance and validation are
complete to prevent loss of progress if rollback is required.

---

### Step 6 — Gracefully Shut Down Ubuntu

```bash
sudo shutdown -h now
```

Alternative:

```bash
sudo poweroff
```

Only one shutdown command is necessary.

Ubuntu will initiate an orderly shutdown and Docker will attempt
to gracefully terminate running containers.

Do not force power off the VM through VMware.

---

### Step 7 — Create VMware Snapshot

Once the VM is completely powered off:

```text
VM > Snapshot > Take Snapshot
```

| Parameter | Value |
|---|---|
| Snapshot Name | Pre-LVM-Expansion |
| Description | Before expanding Ubuntu root LV from 24 GiB to 40 GiB |
| VM State | Powered Off |
| Purpose | Temporary maintenance rollback |
| Retention | Until successful post-maintenance validation |

Power the VM back on after creating the snapshot.

Snapshot creation and independent backup verification were not
independently confirmed in the recorded terminal output.

---

### Step 8 — Validate Automatic Service Recovery

After Ubuntu boots:

```bash
uptime
sudo docker ps
sudo docker ps -a
tailscale status
```

Wait for Minecraft to finish initializing.

### Observed Service Recovery

| Service | Automatic Startup | Health |
|---|---|---|
| Ubuntu | Successful | Operational |
| Docker Engine | Successful | Operational |
| Minecraft | Successful | Healthy |
| Jellyfin | Successful | Healthy |
| Uptime Kuma | Successful | Healthy |
| Tailscale | Successful | Running |

All three production containers restarted automatically without
manual intervention.

### Troubleshooting — Container Fails to Start

Inspect Minecraft logs:

```bash
cd ~/minecraft-test
sudo docker compose logs --tail 50 minecraft
```

If appropriate, manually start the service:

```bash
sudo docker compose up -d
```

Verify container health again:

```bash
sudo docker compose ps
```

---

### Step 9 — Perform Final LVM Pre-Checks

```bash
df -Th /
sudo lvs
sudo pvs
sudo vgs
```

Confirm:

- Correct target logical volume.
- Filesystem supports online expansion.
- Sufficient unallocated volume group capacity.
- Recovery procedures are available.
- Production services are healthy.

---

### Step 10 — Expand Logical Volume and Filesystem

Command executed on 2026-12-24:

```bash
sudo lvextend -r -L +16G /dev/ubuntu-vg/ubuntu-lv
```

### Command Syntax

| Argument | Purpose |
|---|---|
| `sudo` | Execute with administrative privileges |
| `lvextend` | Extend an existing logical volume |
| `-r` | Automatically resize the filesystem |
| `-L` | Specify logical volume size or increment |
| `+16G` | Add 16 GiB to existing capacity |
| `/dev/ubuntu-vg/ubuntu-lv` | Target logical volume |

### Operation Summary

The command performed two operations:

1. Allocated 16 GiB from the volume group to the logical volume.
2. Expanded the mounted ext4 filesystem using resize2fs.

### Observed Output

```text
Size of logical volume ubuntu-vg/ubuntu-lv changed
from <24.00 GiB (6143 extents)
to <40.00 GiB (10239 extents).

Filesystem is mounted on /; on-line resizing required.

resize2fs done

Extended file system ext4 on ubuntu-vg/ubuntu-lv.

Logical volume ubuntu-vg/ubuntu-lv successfully resized.
```

The operation allocated an additional 4,096 extents.

The filesystem remained mounted throughout the expansion.

No additional VM reboot or Docker restart was required.

---

### Step 11 — Validate Storage Expansion

```bash
df -Th /
sudo lvs
sudo vgs
sudo pvs
```

### Observed Results

```text
Filesystem                         Type  Size  Used  Avail  Use%
/dev/mapper/ubuntu--vg-ubuntu--lv    ext4   40G   19G    20G   49%
```

| Validation | Expected | Observed |
|---|---|---|
| Logical Volume Capacity | 40 GiB | 40 GiB |
| Filesystem Capacity | Approximately 40 GiB | 40 GiB |
| Filesystem Utilization | Below 55% | 49% |
| Remaining VG Capacity | 8 GiB | 8 GiB |
| Filesystem Type | ext4 | ext4 |
| Mount Point | / | / |

---

### Step 12 — Validate Docker Health

```bash
sudo docker ps
sudo docker stats --no-stream
```

### Post-Maintenance Container Health Report

| Service | Port | Status | CPU Usage | Memory Usage | Uptime |
|---|---:|---|---:|---:|---|
| Minecraft | 25565 | Healthy | 5.34% | 1.504 GiB | 8 min |
| Jellyfin | 8096 | Healthy | 0.02% | 430.8 MiB | 8 min |
| Uptime Kuma | 3001 | Healthy | 0.97% | 251.3 MiB | 8 min |

### Container Memory Report

| Service | Memory Usage | Reported Memory Percentage |
|---|---:|---:|
| Minecraft | 1.504 GiB | 28.73% |
| Jellyfin | 430.8 MiB | 8.04% |
| Uptime Kuma | 251.3 MiB | 4.69% |
| Combined | Approximately 2.17 GiB | Approximately 41.5% |

Reported memory limit: 5.235 GiB.

The memory limit represents shared VM capacity in this
configuration, not independent allocations for each container.

These readings represent an idle workload with no Minecraft
players connected.

---

### Step 13 — Validate Minecraft Application Health

```bash
cd ~/minecraft-test
sudo docker compose exec minecraft rcon-cli list
sudo docker compose exec minecraft rcon-cli tps
```

### Observed Player Count

```text
There are 0 out of maximum 20 players online.
```

### Observed TPS

```text
TPS from last 1m, 5m, 15m: 20.0, 20.0, 20.0
```

### Minecraft Health Report

| Metric | Target | Observed | Status |
|---|---|---|---|
| Container Health | Healthy | Healthy | PASS |
| RCON | Responsive | Responsive | PASS |
| Players During Validation | 0 | 0 | PASS |
| 1-Minute TPS | 20.0 | 20.0 | PASS |
| 5-Minute TPS | 20.0 | 20.0 | PASS |
| 15-Minute TPS | 20.0 | 20.0 | PASS |
| Container Restart During Expansion | None | None Observed | PASS |

---

### Step 14 — Validate Network Connectivity and Monitoring

```bash
tailscale status
```

From another authorized device, verify:

- Minecraft client connectivity.
- Jellyfin web interface accessibility.
- Uptime Kuma dashboard accessibility.
- Tailscale connectivity.

Review Uptime Kuma availability history for unexpected
service interruptions.

Note: Uptime Kuma is hosted on the same VM. It cannot
independently monitor the entire VM shutdown interval.

Continuous external availability was not confirmed by
the local terminal checks alone.

---

### Step 15 — Remove Temporary VMware Snapshot

After successful validation:

```text
VM > Snapshot > Snapshot Manager
```

Select the temporary pre-maintenance snapshot and delete it.

Allow VMware to complete snapshot consolidation.

Do not manually delete VMDK or snapshot files.

Verify physical host storage capacity again after consolidation.

---

## 5. Rollback Procedure

If the LVM expansion command fails, capture the error and inspect:

```bash
df -Th /
sudo lvs
sudo vgs
sudo pvs
```

Do not immediately rerun the expansion command.

The logical volume may have expanded successfully even if
the filesystem resize failed.

Do not attempt to shrink the mounted root filesystem.

### VMware Snapshot Rollback

If rollback is necessary and a verified snapshot exists:

1. Prevent additional user activity.
2. Preserve any required post-snapshot data separately.
3. Gracefully shut down Ubuntu.
4. Open VMware Snapshot Manager.
5. Revert to Pre-LVM-Expansion.
6. Power on Ubuntu.
7. Verify storage configuration.
8. Verify Docker container health.
9. Verify Minecraft application health.
10. Verify network connectivity.

Reverting a snapshot discards changes made after its creation.

If snapshot recovery is unavailable, use an independent backup
and the appropriate system recovery procedure.

---

## 6. Future Storage Expansion Reference

### Remaining Capacity

| Resource | Current Capacity |
|---|---:|
| VMware Virtual Disk | 50 GiB |
| Volume Group | 48 GiB |
| Root Logical Volume | 40 GiB |
| Available Filesystem Storage | 20 GiB |
| Unallocated LVM Reserve | 8 GiB |

### Future Expansion Syntax

```bash
sudo lvextend -r -L +<SIZE>G /dev/ubuntu-vg/ubuntu-lv
```

Replace `<SIZE>` with the desired additional capacity.

For example, adding another 4 GiB:

```bash
sudo lvextend -r -L +4G /dev/ubuntu-vg/ubuntu-lv
```

This is an example for future maintenance, not a command
executed during the December 24 operation.

### Expected Configuration After Hypothetical 4 GiB Expansion

| Resource | Capacity |
|---|---:|
| Root Logical Volume | 44 GiB |
| Unallocated LVM Reserve | 4 GiB |

### Important

Always run the following before another expansion:

```bash
df -Th /
sudo lvs
sudo pvs
sudo vgs
```

Do not blindly reuse the previous +16G command.

Only 8 GiB of unallocated volume group capacity remains
following the December 24 expansion.

Once the volume group reserve is exhausted, additional
storage will require a separate procedure involving virtual
disk expansion or an additional physical volume.

---

## 7. Ongoing Infrastructure Health Monitoring

### Storage Monitoring

```bash
df -h
sudo vgs
sudo docker system df
```

### System Resource Monitoring

```bash
free -h
uptime
top
```

### Docker Monitoring

```bash
sudo docker ps
sudo docker stats --no-stream
```

### Minecraft Monitoring

```bash
cd ~/minecraft-test
sudo docker compose exec minecraft rcon-cli list
sudo docker compose exec minecraft rcon-cli tps
sudo docker compose logs --tail 50 minecraft
```

### Network Monitoring

```bash
tailscale status
ip addr
ip route
```

### System Service Monitoring

```bash
systemctl --failed
systemctl status docker
systemctl status tailscaled
```

### Recommended Operational Thresholds

| Metric | Healthy Target | Investigate | Critical |
|---|---|---|---|
| Filesystem Utilization | Below 75% | 75–89% | 90% or higher |
| Available Memory | Above 25% | Below 25% | Below 10% with memory pressure |
| Minecraft TPS | 19–20 | 15–19 | Below 15 |
| Docker Health | Healthy | Starting unusually long | Unhealthy |
| Service Availability | Online | Intermittent | Offline |
| Backup Status | Current and verified | Overdue | Missing or unrecoverable |

These thresholds are operational guidelines rather than
universal limits. Evaluate resource usage under actual workloads.

---

## 8. Reusable Maintenance Checklist

### Pre-Maintenance

- [ ] Inspect filesystem utilization.
- [ ] Verify physical volume configuration.
- [ ] Verify volume group capacity.
- [ ] Verify logical volume configuration.
- [ ] Verify filesystem type.
- [ ] Verify Windows host SSD capacity.
- [ ] Verify independent backup.
- [ ] Verify container restart policies.
- [ ] Verify Docker and Tailscale boot configuration.
- [ ] Notify Minecraft players if necessary.
- [ ] Confirm no active players.
- [ ] Flush Minecraft world data.

### Recovery Preparation

- [ ] Gracefully shut down Ubuntu if taking a powered-off snapshot.
- [ ] Create VMware snapshot.
- [ ] Power Ubuntu back on.
- [ ] Verify automatic service recovery.
- [ ] Verify all production containers are healthy.

### Change Execution

- [ ] Confirm available LVM reserve.
- [ ] Select appropriate storage increment.
- [ ] Execute lvextend command.
- [ ] Confirm successful filesystem expansion.

### Post-Maintenance

- [ ] Verify filesystem capacity.
- [ ] Verify remaining volume group capacity.
- [ ] Verify Docker container health.
- [ ] Verify CPU and memory utilization.
- [ ] Verify Minecraft RCON responsiveness.
- [ ] Verify Minecraft TPS.
- [ ] Verify remote connectivity.
- [ ] Review Uptime Kuma monitoring history.
- [ ] Remove temporary VMware snapshot.
- [ ] Document maintenance results.

---

## 9. December 24 Maintenance Completion Report

- [x] Inspected LVM storage architecture.
- [x] Identified 24 GiB of unallocated storage.
- [x] Verified container restart policies.
- [x] Confirmed no active Minecraft players.
- [x] Completed VM shutdown and reboot.
- [x] Validated automatic container recovery.
- [x] Expanded logical volume by 16 GiB.
- [x] Expanded ext4 filesystem online.
- [x] Reduced filesystem utilization from 82% to 49%.
- [x] Preserved 8 GiB of unallocated LVM capacity.
- [x] Verified all three production containers healthy.
- [x] Verified Minecraft RCON responsiveness.
- [x] Verified Minecraft operating at 20 TPS.
- [ ] Confirm independent backup recoverability.
- [ ] Confirm physical host SSD capacity.
- [ ] Confirm VMware snapshot creation.
- [ ] Confirm remote connectivity.
- [ ] Review Uptime Kuma availability history.
- [ ] Confirm temporary snapshot removal.

Unchecked items were not confirmed in the recorded evidence
and may have been completed separately.

---

## 10. Future Improvements

- Automate Minecraft backups with retention policies.
- Store backups on independent physical storage.
- Perform periodic backup restoration tests.
- Implement storage utilization alerting.
- Implement external infrastructure monitoring.
- Establish routine Linux security patch maintenance.
- Investigate NAS integration for long-term storage.
- Monitor application storage growth.
- Preserve remaining LVM capacity until needed.

---

## 11. Technical Skills Demonstrated

- Linux system administration
- Logical Volume Management (LVM)
- Physical volume and volume group administration
- Online ext4 filesystem expansion
- Storage capacity planning
- Infrastructure change management
- VMware snapshot-based recovery planning
- Graceful system shutdown
- Docker restart policy management
- Automatic service recovery
- Container resource monitoring
- Application-level health validation
- Minecraft RCON administration
- Production infrastructure maintenance

---

## 12. Portfolio Summary

Performed online LVM and ext4 filesystem expansion on an Ubuntu
VM hosting three Dockerized production services.

Increased allocated storage capacity by approximately 67%,
reduced filesystem utilization from 82% to 49%, and increased
available filesystem storage from 4.1 GiB to 20 GiB.

Validated automatic service recovery following a planned VM
reboot, Docker container health, resource utilization, and
Minecraft application performance.

All three production containers remained healthy following
the online storage expansion, with no container restart
observed during the expansion itself.

---

**Maintenance Status:** Storage Expansion Successful  
**Production Services:** Operational  
**Remaining LVM Reserve:** 8 GiB  
**Current Filesystem Utilization:** 49%  
**Next Maintenance Priority:** Backup Automation and Storage Monitoring
