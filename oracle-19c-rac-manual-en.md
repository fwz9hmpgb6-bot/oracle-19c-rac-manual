# Oracle 19c RAC (2-Node) Installation Field Manual — VirtualBox / Oracle Linux 8.10

> A battle-tested manual documenting every error encountered and resolved during a real hands-on installation.
> Structure: **Part 1 Clean-Install Runbook** · **Part 2 Error Catalog** · **Part 3 Concept Notes** · **Part 4 Daily Health Checks**
>
> Environment: VirtualBox + Oracle Linux 8.10, Oracle Grid Infrastructure & Database 19.3 (19c)
> Written: 2026-07

---

## Table of Contents

- [Environment Summary](#environment-summary)
- [Part 1 — Clean-Install Runbook](#part-1--clean-install-runbook)
- [Part 2 — Error Catalog](#part-2--error-catalog)
- [Part 3 — Concept Notes](#part-3--concept-notes)
- [Part 4 — Daily Health Checks](#part-4--daily-health-checks)

---

## Environment Summary

| Item | Value |
|------|-------|
| Hypervisor | VirtualBox (NAT Network + Host-only) |
| OS | Oracle Linux 8.10 |
| Nodes | rac1, rac2 (7.5 GB RAM, 4 vCPU each) |
| Domain | racdomain.com |
| Public network | enp0s3, 10.10.20.0/24 |
| Private (interconnect) | enp0s8, 10.10.30.0/24 |
| DNS | BIND on rac1 (10.10.20.111) |
| Install media | LINUX.X64_193000_grid_home.zip / LINUX.X64_193000_db_home.zip |
| Client tool | MobaXterm (SSH + X11 forwarding) |

### IP Layout

```
rac1  public  10.10.20.111    private 10.10.30.111
rac2  public  10.10.20.112    private 10.10.30.112
rac1-vip      10.10.20.113
rac2-vip      10.10.20.114
SCAN (x3)     10.10.20.115 / .116 / .117
```

### Disk Layout (identical on both nodes)

```
sda   25G   OS      (sda1 = /boot 500M ← later filled up and caused an outage!)
sdb   40G   LVM     → VG db / LV u01 → /u01 (xfs)
--- Shared disks (VirtualBox Shareable) ---
sdc1   5G   ASM     → CRS diskgroup (OCR + Voting Disk)
sdd1  20G   ASM     → DATA diskgroup
sde1  15G   ASM     → FRA diskgroup
```

### Users / Directories

```
grid   → Grid Infrastructure owner
oracle → Database owner (role separation)
admin  → general login user

GRID_HOME   = /u01/19c/grid/grid_home
GRID_BASE   = /u01/19c/grid/grid_base   (must live OUTSIDE the HOME!)
ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1
ORACLE_BASE = /u01/app/oracle
```

---

# Part 1 — Clean-Install Runbook

> "The exact order I would follow if starting over." Each step notes **why it matters** and **which error you get if you skip it**.

## 1. VM & Network Preparation

Two NICs per node in VirtualBox:

- **Adapter 1 (enp0s3)** → NAT Network, 10.10.20.0/24 → Public
- **Adapter 2 (enp0s8)** → Host-only, 10.10.30.0/24 → Private (interconnect)

Create the three shared disks (sdc/sdd/sde) as **fixed-size** VDIs, mark them **Shareable**, and attach to both VMs.

**Why:** RAC requires physically separated public (client access) and private (heartbeat / Cache Fusion) networks, and ASM disks must be simultaneously accessible from both nodes.

## 2. /etc/hosts (identical on both nodes)

```
10.10.20.111  rac1.racdomain.com   rac1
10.10.20.112  rac2.racdomain.com   rac2
10.10.20.113  rac1-vip.racdomain.com  rac1-vip
10.10.20.114  rac2-vip.racdomain.com  rac2-vip
10.10.30.111  rac1-priv
10.10.30.112  rac2-priv
10.10.20.115  rac-scan.racdomain.com  rac-scan
10.10.20.116  rac-scan.racdomain.com  rac-scan
10.10.20.117  rac-scan.racdomain.com  rac-scan
```

Properly, SCAN should resolve via DNS to three round-robin IPs; this lab runs BIND on rac1 for that purpose.

**⚠️ It is NORMAL that VIPs and SCAN IPs do NOT respond to ping before installation.** Clusterware brings these IPs up itself after install. Only name resolution must work beforehand. (→ Part 3)

## 3. OS Pre-Configuration ⭐ Skipping this WILL cause failures

As root on both nodes:

```bash
# (1) Firewall OFF — otherwise runcluvfy/installer hang silently (Error E-01)
systemctl stop firewalld
systemctl disable firewalld

# (2) SELinux permissive
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# (3) Remove external DNS (8.8.8.8) from resolv.conf — causes lookup timeouts on a closed network
sed -i '/8.8.8.8/d' /etc/resolv.conf
# Permanent: nmcli connection modify enp0s3 ipv4.dns "10.10.20.111"
#            nmcli connection modify enp0s3 ipv4.ignore-auto-dns yes

# (4) Timezone (if needed)
timedatectl set-timezone America/Los_Angeles

# (5) Preinstall package (handles kernel params, users, limits)
dnf install -y oracle-database-preinstall-19c
```

**Time sync:** OL8 has no ntpd; it uses chronyd. In a lab, either disable chronyd so Clusterware's CTSS runs in Active mode, or keep chronyd in slew mode (`OPTIONS="-x"` in /etc/sysconfig/chronyd). Post-install CVU will report "ntpd not running (PRVF-7590)" — safe to ignore (→ E-10).

## 4. /u01 Filesystem (both nodes)

```bash
fdisk /dev/sdb        # n → p → whole disk → t → 8e (Linux LVM) → w
pvcreate /dev/sdb1
vgcreate db /dev/sdb1
lvcreate -l 100%FREE -n u01 db
mkfs -t xfs /dev/mapper/db-u01
mkdir /u01
echo "/dev/mapper/db-u01 /u01 xfs defaults 0 0" >> /etc/fstab
mount -a
```

## 5. Shared-Disk Partitions + UDEV Rules ⭐ (AFD does NOT work on OL8.10)

The AFD (ASM Filter Driver) shipped in 19.3 media does not support the OL8.10 kernel and throws **INS-41223** (→ E-03). Use **UDEV** instead.

```bash
# (1) Partition on ONE node only
fdisk /dev/sdc   # n, p, whole, w  → sdc1
fdisk /dev/sdd   # → sdd1
fdisk /dev/sde   # → sde1
# On the other node: partprobe

# (2) Get each disk's scsi_id
/usr/lib/udev/scsi_id -g -u -d /dev/sdc
/usr/lib/udev/scsi_id -g -u -d /dev/sdd
/usr/lib/udev/scsi_id -g -u -d /dev/sde
```

`/etc/udev/rules.d/99-oracle-asmdevices.rules` (identical on both nodes; use YOUR scsi_id values):

```
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB4360b284-025ed507", SYMLINK+="asm-crs1",  OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB5f60dec3-5fa6512f", SYMLINK+="asm-data1", OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB081f5a1c-85406b4d", SYMLINK+="asm-fra1",  OWNER="grid", GROUP="asmadmin", MODE="0660"
```

```bash
udevadm control --reload-rules
udevadm trigger
ls -l /dev/asm-*        # symlinks exist
ls -l /dev/sdc1         # must be brw-rw---- grid asmadmin
```

**Note:** The symlink itself showing `lrwxrwxrwx root root` is normal — permissions on a symlink are meaningless; what matters is the ownership of the target device (sdc1) being grid:asmadmin.

## 6. Users / Groups / sudoers

The preinstall RPM creates oracle and its groups. For role separation, add the grid user and asmadmin/asmdba/asmoper groups:

```bash
# grid:   oinstall (primary), asmadmin, asmdba, asmoper, dba
# oracle: oinstall (primary), dba, oper, asmdba  ← missing asmdba is a suspect for DBCA StorageUtil errors (E-08)
id grid
id oracle
```

sudoers must be edited via visudo (both nodes):

```bash
visudo -f /etc/sudoers.d/oracle
#   grid   ALL=(ALL) NOPASSWD: ALL
#   oracle ALL=(ALL) NOPASSWD: ALL
chmod 440 /etc/sudoers.d/oracle
visudo -c   # syntax check
```

## 7. SSH Trust ⭐ Four directions INCLUDING self

Configure separately for grid AND oracle. If you set up only the cross directions and **omit self-SSH (rac1→rac1, rac2→rac2), runcluvfy silently hangs** (→ E-01).

```bash
# Both nodes, as grid
ssh-keygen -t rsa                    # accept all defaults

# Cross registration
ssh-copy-id grid@rac2.racdomain.com  # from rac1
ssh-copy-id grid@rac1.racdomain.com  # from rac2

# Self registration (on EACH node) ⭐
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys

# Verify — all 8 combinations must return a date with no password
# (this also pre-answers the first-time yes/no prompts)
ssh grid@rac1 date; ssh grid@rac2 date
ssh grid@rac1.racdomain.com date; ssh grid@rac2.racdomain.com date
```

Repeat identically for the oracle user.

### scp Wrapper (prevents INS-06006; as root, both nodes)

Modern OpenSSH changed scp behavior in a way that breaks the 19c installer:

```bash
cp -p /usr/bin/scp /usr/bin/scp.bkp
echo "/usr/bin/scp.bkp -T \$*" > /usr/bin/scp
chmod +x /usr/bin/scp
# Restore after all installs finish: mv /usr/bin/scp.bkp /usr/bin/scp
```

## 8. Unzip Grid Software ⭐ NEVER unzip as root

```bash
# Create directories (root)
mkdir -p /u01/19c/grid/grid_home /u01/19c/grid/grid_base
chown -R grid:oinstall /u01/19c
chmod -R 775 /u01

# Give the zip to grid, then unzip AS grid
chown grid:oinstall LINUX.X64_193000_grid_home.zip
su - grid -c "unzip -q /path/LINUX.X64_193000_grid_home.zip -d /u01/19c/grid/grid_home"
```

**Why:** Unzipping as root makes every file root-owned, causing endless permission errors during install. **Do NOT unzip grid on rac2** — the installer copies it automatically.

**Structure rule:** ORACLE_BASE (grid_base) must be **outside** ORACLE_HOME (grid_home). Violating this triggers INS-32026/40109 (→ E-04).

## 9. runcluvfy Pre-Check

```bash
# As grid, on rac1. On OL8 you MUST set:
export CV_ASSUME_DISTID=OL7        # otherwise INS-08101 (→ E-02)

/u01/19c/grid/grid_home/runcluvfy.sh stage -pre crsinst -n rac1,rac2 \
  -networks enp0s3:10.10.20.0:PUBLIC/enp0s8:10.10.30.0:cluster_interconnect \
  -verbose
```

**Key points:**
- `-networks` takes **subnets (ending in .0), not individual node IPs**.
- With `-method root` it asks for the root password; typing shows nothing on screen — that's normal.
- If nothing prints for a while, the java process (CluvfyDriver) may still be working in the background. Check with `ps -ef | grep CluvfyDriver` and `top`. Repeated invocations leave zombies: clean with `pkill -9 -f CluvfyDriver`.
- Running in the background with output to a file is more comfortable:
  ```bash
  .../runcluvfy.sh ... -verbose > /tmp/cvu_result.txt 2>&1 &
  tail -f /tmp/cvu_result.txt
  ```

**Ignorable failures:** Physical Memory (7.5 GB < 8 GB), ntpd/chrony items, resolv.conf Integrity (if names actually resolve).

## 10. Grid Installation (gridSetup.sh)

```bash
# SSH in DIRECTLY as grid (not via su! avoids X11 issues → E-13)
export CV_ASSUME_DISTID=OL7
export DISPLAY=localhost:10.0        # MobaXterm sets this automatically; verify with echo $DISPLAY
cd /u01/19c/grid/grid_home
./gridSetup.sh
```

GUI walkthrough highlights:

1. **Configure Grid Infrastructure for a New Cluster** → Standalone Cluster
2. SCAN name: rac-scan (must match hosts/DNS)
3. **Node screen: rac2 does NOT appear automatically. Add it manually with the Add button** (including rac2-vip). No auto-discovery is by design.
4. SSH connectivity test — if INS-06009 (slow) appears, answer Yes and proceed (common in VMs)
5. **Network Interface Usage:** enp0s3 = Public, enp0s8 = **ASM & Private** (Flex ASM shares the ASM network with the interconnect)
6. **Create ASM Disk Group:** name CRS, External Redundancy, change Discovery Path to `/dev/asm-*`, select `/dev/asm-crs1`. **UNCHECK "Configure Oracle ASM Filter Driver"** ⭐ (AFD unsupported on OL8.10 → E-03)
7. Disks must appear as Candidate. If not, leftovers from a previous attempt — zero the headers with dd (→ E-05)
8. Prerequisite Checks — ignorable: Physical Memory, some RPMs. **Do NOT ignore a failed "Device Checks for ASM"** — verify disk permissions and the cvuqdisk RPM (`rpm -q cvuqdisk`; install from cv/rpm in the media)
9. **Do not enable automatic root-script execution — run them manually**

### Running root.sh ⭐ Order is critical

```bash
# (1) On rac1 as root: orainstRoot.sh, then root.sh
/u01/app/oraInventory/orainstRoot.sh
/u01/19c/grid/grid_home/root.sh

# (2) Only after rac1 fully succeeds (CLSRSC-325), run on rac2.
#     NEVER run both in parallel!
```

Monitoring:

```bash
find /u01 -name "rootcrs*log" 2>/dev/null
tail -f /u01/app/grid/crsdata/rac1/crsconfig/rootcrs_rac1_*.log

watch /u01/19c/grid/grid_home/bin/crsctl stat res -t -init
```

Success marker: `CLSRSC-325: Configure Oracle Grid Infrastructure for a Cluster ... succeeded`

### Finishing screens

On the config-tools page, Root Scripts / Update Inventory / NetCA / ASMCA show Succeeded; **only CVU shows Failed**. If the sole cause is PRVF-7590 (ntpd), ignore and close (→ E-10).

### Verify

```bash
/u01/19c/grid/grid_home/bin/crsctl stat res -t
# asm, LISTENER, VIPs, SCANs ONLINE on both nodes
# "3 OFFLINE" under ora.asmgroup is NORMAL (Flex ASM cardinality 3, only 2 nodes → Part 3)
```

## 11. Database Software Installation

```bash
# SSH in directly as oracle
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1   # owned by oracle
chown oracle:oinstall LINUX.X64_193000_db_home.zip
su - oracle -c "unzip -q /path/LINUX.X64_193000_db_home.zip -d /u01/app/oracle/product/19.0.0/dbhome_1"

export CV_ASSUME_DISTID=OL7
cd /u01/app/oracle/product/19.0.0/dbhome_1
./runInstaller
```

- **Set Up Software Only** → **Oracle RAC database installation** → select both nodes
- Prereq: **compat-libcap1 warning is ignorable** — the package simply doesn't exist in OL8 repos (→ E-11)
- Run root.sh on both nodes when prompted

## 12. Create DATA / FRA Diskgroups (asmca)

```bash
# As grid
export ORACLE_HOME=/u01/19c/grid/grid_home
export ORACLE_SID=+ASM1
$ORACLE_HOME/bin/asmca
```

Create DATA (/dev/asm-data1) and FRA (/dev/asm-fra1), External Redundancy. Verify:

```bash
$ORACLE_HOME/bin/asmcmd lsdg    # CRS, DATA, FRA all MOUNTED
```

## 13. DBCA — Create the Database

```bash
# As oracle
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
dbca
```

Key choices:

- **Create Database** → Advanced → RAC, Admin-Managed, both nodes
- **Global database name:** `orcl` (or orcl.racdomain.com — which splits into DB_NAME=orcl + DB_DOMAIN=racdomain.com)
- **SID Prefix:** `orcl` (WITHOUT domain!) → instances become orcl1, orcl2
- CDB enabled + a PDB name (e.g., orclpdb1)
- Storage: +DATA, Recovery: +FRA
- Memory: ~SGA 2294 MB / PGA 765 MB (appropriate for 7.5 GB nodes)

**Warnings you may click through:** INS-06005 (SSH details), StorageUtil initialization warnings, INS-08109. But if Clusterware is unhealthy, StorageUtil becomes a real blocker (→ E-08). Always confirm `crsctl check crs` before starting DBCA.

## 14. Final Verification

```bash
crsctl stat res -t                      # everything ONLINE including ora.orcl.db
srvctl status database -d orcl          # both instances running
srvctl config database -d orcl
sqlplus / as sysdba
  SELECT inst_id, instance_name, status FROM gv$instance;
```

---

# Part 2 — Error Catalog

> Format: **Symptom → Cause → Fix → Lesson**. Every one of these was actually hit during this installation.

## E-01. runcluvfy hangs with no output ⭐ Biggest obstacle

**Symptom:** `runcluvfy.sh` prints nothing. Same with or without `-method root`. Appears frozen after `Enter "ROOT" password:`.

**Diagnostic sequence (highly reusable):**
```bash
ps -ef | grep CluvfyDriver | grep -v grep   # java alive, CPU time increasing → not frozen, waiting on something
top -b -n 1 | grep java
strace -f -p <PID> 2>&1 | grep -i timed     # → endless ETIMEDOUT (Connection timed out)
ss -tnp state syn-sent                       # which IP:port it can't reach
```

**Causes (compound):**
1. **firewalld active on rac2** — SSH (22) and ICMP were allowed, so ping/ssh worked, but CVU's other ports were silently DROPped → infinite timeouts
2. **Second nameserver 8.8.8.8 in resolv.conf** — unreachable on a closed network → extra timeout per DNS lookup
3. **Self-SSH (rac1→rac1, rac2→rac2) not registered** — CVU SSHes to the local node too, and waited for a password
4. Multiple re-runs left three zombie CluvfyDriver processes fighting over output

**Fix:**
```bash
# Both nodes, root
systemctl stop firewalld; systemctl disable firewalld
sed -i '/8.8.8.8/d' /etc/resolv.conf
setenforce 0
# Both nodes, grid — self-SSH
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
# Clean zombies
pkill -9 -f CluvfyDriver
```

**Lesson:** "ping and ssh work, so the network is fine" is a false conclusion — firewalls block per port. Repeating `Connection timed out` is the classic signature of firewall DROP. And an apparent hang deserves `ps`/`top`/`strace` before assumptions.

## E-02. INS-08101: unexpected error in supportedOSCheck

**Symptom:** INS-08101 right after starting gridSetup/runInstaller.

**Cause:** The 19.3 installer predates OL8 and doesn't recognize it.

**Fix:** In the **same terminal** that launches the installer:
```bash
export CV_ASSUME_DISTID=OL7
```
Per-terminal, so putting it in `.bash_profile` is safest.

## E-03. INS-41223: ASM Filter Driver not supported on this platform

**Symptom:** INS-41223 on the Create ASM Disk Group screen.

**Cause:** AFD in 19.3 media doesn't support the OL8.10 kernel.

**Fix:** Switch to **UDEV** (Part 1, step 5). Uncheck "Configure Oracle ASM Filter Driver" and set the Discovery Path to `/dev/asm-*`.

**Lesson:** With OL8.10 + 19.3 base media, UDEV is the answer. (A gold image with a recent RU merged might support AFD, but not base media.)

## E-04. INS-32026 / INS-40109 / INS-44002 / INS-32070: directory-structure violations

**Symptom:** A cascade of errors on the BASE/HOME location screens.

**Causes:**
- ORACLE_BASE (grid_base) placed inside / conflicting with ORACLE_HOME (grid_home)
- Leftover files from a prior attempt on rac2 (INS-40109)
- Renaming directories mid-install (grid_base→grid_base1) made things worse

**Fix:** Full cleanup and reinstall (procedure in E-05). Keep BASE outside HOME and follow standard OFA.

**Lesson:** Renaming directories in the middle of an install is the worst move. When wedged, a clean wipe-and-retry is faster.

## E-05. root.sh stuck at 32% + full cleanup procedure

**Symptom:** First attempt: root.sh froze at 32%. OHASD/CSSD/EVMD came up, but CRSD failed with CRS-4535. The gridSetup window died.

**Cause:** Partial install caused by the structure problems in E-04.

**Fix — 9-step clean reinstall:**
```bash
# 1. Deconfig on rac2
/u01/19c/grid/grid_home/crs/install/rootcrs.sh -deconfig -force
# 2. Deconfig on rac1 as last node
/u01/19c/grid/grid_home/crs/install/rootcrs.sh -deconfig -force -lastnode
# 3. Zero the ASM disk headers (shared disks; run on one node)
dd if=/dev/zero of=/dev/sdc1 bs=1M count=100
dd if=/dev/zero of=/dev/sdd1 bs=1M count=100
dd if=/dev/zero of=/dev/sde1 bs=1M count=100
# 4. Remove leftovers (both nodes)
rm -rf /etc/oracle /etc/oraInst.loc /opt/ORCLfmap
rm -rf /var/tmp/.oracle /tmp/.oracle
rm -f /etc/init.d/init.ohasd /etc/init.d/ohasd 2>/dev/null
# 5. Remove install trees (both nodes)
rm -rf /u01/19c /u01/app/oraInventory
# 6. Recreate directories + ownership
mkdir -p /u01/19c/grid/grid_home /u01/19c/grid/grid_base
chown -R grid:oinstall /u01/19c
# 7. Re-verify OS pre-config (firewall/SELinux/DNS)
# 8. Unzip as grid (rac1 only)
# 9. Reinstall
```

**Lesson:** Don't force through a partial install. Deconfig → zero disk headers → remove leftovers → reinstall is the canonical path. If you skip the dd, disks won't show as Candidate on the retry.

## E-06. INS-06006: Passwordless SSH connectivity not set up

**Symptom:** Installer reports INS-06006 even though SSH is perfectly configured.

**Cause:** Modern OpenSSH scp protocol change; the 19c installer expects legacy scp behavior.

**Fix:** scp wrapper (Part 1, step 7). As root, **both nodes**. Restore afterward.

## E-07. INS-06009 / INS-06005: slow SSH validation / detail warnings

**Symptom:** Warnings about slow node SSH checks or validation detail popups.

**Fix:** Common VM performance artifacts. Safe to proceed (Yes/Ignore) as long as manual 8-way SSH is verified.

## E-08. DBCA: "Could not initialize class ...StorageUtil"

**Symptom:** Repeated StorageUtil initialization failures during DBCA.

**Candidate causes:**
1. **Clusterware (especially CRSD) unhealthy** — with CRSD down, storage queries cannot work (confirmed in practice: running DBCA during the outage produced this)
2. oracle user missing the asmdba group (check with `id oracle`)

**Fix:** First confirm the stack with `crsctl check crs`. If the group is missing: `usermod -aG asmdba oracle` and re-login.

**Lesson:** A DBCA error is not necessarily DBCA's fault. Check the layers underneath (Clusterware/ASM) first.

## E-09. INS-08109: ConfigurationParams validation failure

**Symptom:** INS-08109 on DBCA memory/parameter screens.

**Fix:** SGA 2294 MB / PGA 765 MB is fine for 7.5 GB nodes. Usually click-through-able; if blocked, nudge the values slightly.

## E-10. PRVF-7590: "ntpd" not running (post-install CVU Failed)

**Symptom:** Final CVU step shows Failed; details reveal only the ntpd check.

**Cause:** OL8 replaced ntpd with chronyd; CVU checks for ntpd.

**Fix:** **Ignore.** Clusterware's CTSS handles time sync. Verify:
```bash
crsctl check ctss    # shows Observer or Active mode
```
CTSS is Observer (watch only) when chronyd runs, Active (syncs itself) when it doesn't.

## E-11. compat-libcap1 missing (DB install prereq warning)

**Symptom:** DB prereq flags compat-libcap1 as missing.

**Cause:** The package does not exist in OL8 repos at all (`dnf search` shows only libcap/libcap-ng).

**Fix:** Warning-level — proceed. The OL7 RPM from yum.oracle.com can be manually installed if ever truly needed (it isn't).

## E-12. CRS-4535/4530/4534 — Clusterware outage the day after install ⭐ Real incident

**Symptom (chronological):**
```
crsctl check crs (rac1):
  CRS-4638: OHASD online
  CRS-4535: Cannot communicate with Cluster Ready Services      ← CRSD down
  (CSSD/EVMD initially online → after trying crsctl stop/start res ora.crsd -init:)
  CRS-4530: cannot contact CSSD        ← worse
  CRS-4534: cannot contact EVMD        ← worse
olsnodes -n -s → no response (expected: it depends on CRSD)
On rac2: crsctl query crs softwareversion → CRS-6749/6754
```

**Causes (compound; both real):**
1. **/boot (500 MB) nearly 100% full** — a 132 MB rescue initramfs plus four kernel sets (UEK 5.15.0-206/321, RHCK 4.18.0-553/553.137). "Low Disk Space on boot" warning.
2. **rac1's enp0s8 (interconnect) lost its IP** — `ifconfig` showed only the MAC, no inet line, while rac2 was fully healthy (HAIP 169.254.x.x alive). CSSD heartbeats over the interconnect, so only rac1's stack collapsed.

**Decisive diagnostic move:** compare `crsctl stat res -t -init` **on both nodes** — rac2 all ONLINE, rac1 broken → conclusion "cluster config is healthy; this is a rac1-local problem." Then `ifconfig -a` comparison exposed the missing enp0s8 IP.

**Fix:**
```bash
# (1) Clean /boot
dnf install -y yum-utils
package-cleanup --oldkernels --count=2
# rescue image if needed: rm /boot/initramfs-0-rescue-*.img → grub2-mkconfig -o /boot/grub2/grub.cfg
# ⚠️ NEVER delete the running kernel (uname -r)

# (2) Restore the interconnect IP
ip addr add 10.10.30.111/24 dev enp0s8
nmcli connection up enp0s8
# Permanent: verify ONBOOT=yes and IPADDR in ifcfg-enp0s8

# (3) Reboot and verify
reboot
crsctl check crs
crsctl stat res -t -init     # everything ONLINE on both nodes
```

**Lessons:**
1. **Poking individual daemons with crsctl stop/start res can make things worse.** When the stack is wedged, a reboot (or `crsctl stop crs -f` → `start crs`) rebuilds it in the correct order.
2. If a reboot doesn't fix it, it is a **configuration problem, not a transient one** — dig into logs and state comparisons.
3. **Comparing against the healthy node is the fastest diagnostic tool.**
4. `ora.diskmon OFFLINE` is always normal — it is an Exadata-only resource.

## E-13. X11 GUI won't launch (xhost/DISPLAY after su)

**Symptom:** X11 display errors when running gridSetup after `su - grid`; `xhost +` fails too.

**Cause:** With SSH X11 forwarding, the DISPLAY belongs to the login user. After su, the new user lacks the X auth cookie (~/.Xauthority). `export DISPLAY=:0.0` is wrong for SSH sessions.

**Fix:** **SSH in directly as grid (or oracle) via MobaXterm** — DISPLAY=localhost:10.0 is set automatically and the GUI just works. If su is unavoidable, xauth cookie copying is required, but direct login is far simpler.

## E-14. Cleaning zombie CVU/installer processes

After overlapping runs:
```bash
pkill -9 -f CluvfyDriver
pkill -9 -f runcluvfy
ps -ef | grep -i cvu | grep -v grep
```

---

# Part 3 — Concept Notes

## 3-1. RAC Networking: Public / Private / VIP / SCAN

```
Public (enp0s3, 10.10.20.0/24)
  ├─ Node physical IPs: rac1 .111, rac2 .112     ← admin access
  ├─ VIPs: rac1-vip .113, rac2-vip .114           ← virtual IPs that FAIL OVER to a surviving node
  └─ SCAN: .115/.116/.117 (one name, three IPs)   ← single client entry point
Private (enp0s8, 10.10.30.0/24)
  └─ Interconnect: heartbeat + Cache Fusion + (Flex ASM traffic)
```

- **Why VIPs exist:** If a client is connected to a physical IP and the node dies, the client waits out a multi-minute TCP timeout. A VIP instantly relocates to a surviving node and returns "connection refused," letting the client reconnect immediately.
- **SCAN:** Clients only ever know rac-scan. DNS round-robins the three IPs; SCAN listeners redirect to the least-loaded node VIP. Adding/removing nodes never changes client configs.
- **⭐ VIP/SCAN IPs NOT pinging before install is normal.** Clusterware raises them itself (post-install they appear as interface aliases like enp0s3:1–5 — currently observed piled on rac2). Before install, only name resolution matters. If they DO ping pre-install, that means an IP conflict.
- **"ASM & Private" on the Network Interface Usage screen:** the Flex ASM default of sharing the ASM network with the interconnect. `oifcfg getif` shows `cluster_interconnect,asm`. Production may separate the ASM network or use dual interconnects (HAIP).

## 3-2. Flex ASM and the meaning of "3 OFFLINE"

19c defaults to Flex ASM: ASM instances need not run on every node — only **cardinality (default 3)** instances anywhere in the cluster. DB instances can connect to a remote ASM.

In a 2-node cluster, ora.asmgroup in `crsctl stat res -t` shows three slots with one OFFLINE. That is **normal: cardinality 3, but only 2 nodes exist.**

## 3-3. Three ways to prepare disks: UDEV vs AFD vs ASMLib

| Method | Mechanism | Trade-offs | This lab |
|--------|-----------|------------|----------|
| **UDEV** | OS rules pin device names/ownership | No kernel dependency, works everywhere, hand-written rules | ✅ chosen |
| **AFD** | Oracle kernel filter driver, label-based, blocks non-ASM I/O | Best protection, but kernel-version sensitive | ❌ INS-41223 (unsupported on OL8.10) |
| **ASMLib** | Legacy kernel library (oracleasm) | Superseded by AFD | not used |

What disk prep really needs: (1) **consistent names** across reboots, (2) persistent **grid:asmadmin 0660** ownership, (3) a discovery path ASM can scan. UDEV delivers all three.

## 3-4. crsctl stat res -t -init vs -t: the two management layers

```
[OHASD layer]  crsctl stat res -t -init
  ora.cssd / ora.crsd / ora.evmd / ora.asm / ora.gipcd / ora.gpnpd /
  ora.mdnsd / ora.ctssd / ora.storage / ora.cluster_interconnect.haip
  = cluster foundation (a building's power & plumbing)

[CRSD layer]   crsctl stat res -t
  ora.*.dg (diskgroups) / ora.LISTENER / ora.orcl.db / VIPs / SCANs
  = actual services (the building's tenants)
```

Boot order: OHASD → (gpnpd, gipcd, mdnsd) → CSSD → ASM → CRSD → CRSD starts everything above it. **If CRSD dies, the entire upper layer becomes unmanageable**, and CRSD-dependent commands like `olsnodes` simply hang. In any outage, check `-init` first; only look upward once the foundation is healthy.

`ora.diskmon` is Exadata-only — OFFLINE is normal elsewhere.

## 3-5. Time sync: ntpd vs chronyd vs CTSS

- OL8 dropped ntpd; **chronyd** is standard.
- Clusterware's **CTSS** runs in **Observer mode** (watch only) when an external NTP client is detected, **Active mode** (sync nodes itself) when none is. Check with `crsctl check ctss`.
- RAC must never step (jump) the clock — run chronyd in **slew mode** (`OPTIONS="-x"`).
- CVU's PRVF-7590 (ntpd not running) is ignorable on OL8.
- On a closed network, `pool.ntp.org` names don't resolve — use IP-based servers, a local NTP source (local stratum 10), or CTSS-only.

## 3-6. CDB/PDB and the naming system (DB_NAME / DB_DOMAIN / SID Prefix)

```
Global database name: orcl.racdomain.com
  → DB_NAME   = orcl            (max 8 chars)
  → DB_DOMAIN = racdomain.com
SID Prefix: orcl                ← WITHOUT the domain!
  → instances: orcl1 (rac1), orcl2 (rac2)
CDB: orcl  /  PDB: orclpdb1
```

- In RAC there is **one database, N instances**. SID Prefix + node number = instance name.
- DBCA's title "Create 'orcl1' database" merely shows the local instance name; the database is orcl.
- CDB/PDB is the standard 19c architecture: the CDB (container) owns the infrastructure; PDBs (pluggables) hold the application data.

## 3-7. grid vs oracle users and groups (role separation)

| | grid | oracle |
|---|------|--------|
| Owns | Grid Infrastructure + ASM | Database |
| Primary group | oinstall | oinstall |
| Key secondary groups | asmadmin (SYSASM), asmdba, dba | dba (SYSDBA), oper, **asmdba** ⭐ |

**If oracle lacks asmdba**, the database cannot access ASM diskgroups, producing storage errors in DBCA and at startup. SSH trust must also be configured **separately** for grid and oracle.

## 3-8. orainstRoot.sh vs root.sh — why root?

- **orainstRoot.sh:** sets inventory (/u01/app/oraInventory) permissions. Once per node.
- **root.sh (Grid):** the real work — OS-level operations (init/systemd service registration, /etc/oracle creation, OCR/Voting Disk initialization, first full-stack startup) require root.
- **Ordering rule:** finish completely on rac1 (CLSRSC-325) before rac2. The first node **founds** the cluster; subsequent nodes **join** it. Running in parallel makes both try to found it and corrupts the setup.

## 3-9. OCR and the Voting Disk

- **OCR (Oracle Cluster Registry):** the cluster's configuration store (resource definitions, node info). Read by CRSD.
- **Voting Disk:** node-liveness ballots. Used by CSSD alongside heartbeats to prevent split-brain.
- In this lab both live in the **CRS diskgroup (sdc1)** — which is why, if the CRS diskgroup can't mount, CSSD/CRSD can't start. That's the reason diskgroup state is the first thing to check in a stack outage.

## 3-10. (Reference) Upgrade/patch roadmap — summary of earlier study

- 19c RUs are **cumulative** — 19.3 can go straight to the latest RU. GI/RAC patching uses `opatchauto`; OPatch (p6880880) is **release-specific** (a 21c OPatch cannot be used on 19c).
- 19c → 23ai/26ai is supported **only via AutoUpgrade**; upgrade GI to the higher version first.
- 23ai GI/DB binaries: edelivery.oracle.com (V1043786-01 / V1043785-01); OL8 requires `_exadata_feature_on=true`.
- RU downloads require a MOS account. Practice environments: Mike Dietrich's HOL OVA, Tim Hall's Vagrant RAC builds.

---

# Part 4 — Daily Health Checks

```bash
# ===== The daily five =====
crsctl check crs                          # all four lines online
crsctl stat res -t                        # DB/listeners/VIPs/SCANs all ONLINE
olsnodes -n -s                            # both nodes Active
srvctl status database -d orcl            # both instances running
asmcmd lsdg                               # CRS/DATA/FRA MOUNTED + free space

# ===== Deeper =====
crsctl stat res -t -init                  # lower stack (start here in outages)
crsctl check ctss                         # time-sync mode
crsctl query css votedisk                 # Voting Disk
ocrcheck                                  # OCR health (root)
oifcfg getif                              # registered network interfaces
srvctl config database -d orcl            # DB registration
df -h /boot /u01 /                        # ⭐ include /boot (real outage cause!)
ip addr show enp0s8                       # ⭐ interconnect IP present (real outage cause!)

# ===== SQL level =====
# sqlplus / as sysdba
#   SELECT inst_id, instance_name, status FROM gv$instance;
#   SELECT name, open_mode FROM v$pdbs;

# ===== Log locations =====
# Clusterware alert: $ORACLE_BASE(grid)/diag/crs/<node>/crs/trace/alert.log
# Find it: find /u01 -name "alert*.log" -path "*crs*"
# root.sh logs: find /u01 -name "rootcrs*log"
```

---

## Appendix — Final-State Record

> Paste the output of these commands here to complete the manual with a verified final state.

```bash
crsctl query crs activeversion
crsctl stat res -t
srvctl config database
asmcmd lsdg
sqlplus -V
```

*(paste results here)*
