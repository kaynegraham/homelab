# 09: Backups with Veeam Community Edition

[Back to README](../README.md) · Previous: [08](08-win11-client.md)

> Status: done. Nightly backups running, restore tested. Offsite copy next.

## Goal

Proper backups for the lab, done the way an MSP would do them:

- Image level backups of DC01, DC02 and docker01
- Application aware backups for the domain controllers
- A tested restore, not just a green tick
- An offsite copy (still to do)

Veeam Backup & Replication Community Edition is free and backs up Proxmox VE natively through its plug-in.

## Result

| Job | VMs | Size | Read | Transferred | Duration | Result |
|---|---|---|---|---|---|---|
| Lab - Domain Controllers | DC01, DC02 | 100GB | 7.9GB | 1.7GB (4.8x) | 9:23 | 2 success, 0 warnings |
| Lab - Linux Servers | docker01 | 45GB | 45GB | 10.6GB (4.2x) | 6:11 | 1 success, 0 warnings |

Both ran on their overnight schedule. File level restore tested by opening the docker01 backup and browsing into `/home/kayne/homelab`.

![Domain controller backup job](images/09-dc02.png)

## Final setup

| Part | Setup |
|---|---|
| Version | Veeam Backup & Replication 13.2, Community Edition |
| Backup server | VBR01, Windows Server 2025 (Desktop Experience) on pve01, `10.10.99.30` |
| Repository | `R:\Backups`, a 150GB ReFS (64KB) disk on `local-lvm` |
| Proxmox | pve01 and pve02 both added |
| Workers | One per node: `vbr-worker-pve01` (`10.10.99.31`), `vbr-worker-pve02` (`10.10.99.32`), 2 vCPU, 2GB each |
| Service account | `TWILIGHT\svc-veeam` in `Twilight\Service Accounts` |

**Note:** the repository is on the same SSD as the VMs. That protects against a broken VM or a bad change, not against losing pve01. It moves to separate storage once the NAS is in.

## Step 1: VBR01

| Setting | Value |
|---|---|
| OS | Windows Server 2025, Desktop Experience (the Veeam console needs a GUI) |
| CPU | 4 cores, `x86-64-v2-AES` |
| RAM | 6GB |
| Disk 0 | 120GB on `local-lvm` (started at 80GB, see Issues hit) |
| Disk 1 | 150GB on `local-lvm`, the repository |
| Network | vmbr0, VirtIO, `10.10.99.30/24` |
| DNS | `10.10.99.11`, `10.10.99.12` |
| Options | QEMU Guest Agent enabled |

Joined to the domain into `OU=Servers,OU=Twilight,DC=lab,DC=twilight`.

## Step 2: Repository disk

```powershell
Get-Disk | Where-Object PartitionStyle -eq 'RAW' |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter R -UseMaximumSize |
  Format-Volume -FileSystem ReFS -AllocationUnitSize 65536 -NewFileSystemLabel "VeeamRepo"
```

**Why ReFS with 64KB clusters:** Veeam uses ReFS block cloning. Building a new full backup from existing ones copies pointers instead of data, so it's faster and uses far less space.

Added in Veeam under Backup Infrastructure > Backup Repositories > Direct attached storage > Microsoft Windows. The configuration backup points here too.

## Step 3: Install Veeam

- Downloaded the "installable on Windows" build, not the Veeam Software Appliance (that's a separate Linux based VM).
- No licence file, so it runs as Community Edition.
- Catalog and instant recovery paths left on `C:`.

The ISO is best kept in Proxmox's ISO storage and attached as a CD drive. It survives snapshot rollbacks and doesn't take 16GB of `C:`.

## Step 4: Guest agent on every VM

Veeam needs the QEMU guest agent for application aware processing.

| VM | How |
|---|---|
| DC01, DC02, VBR01 | Installed with the VirtIO guest tools |
| docker01 | `sudo apt install qemu-guest-agent` then `sudo systemctl enable --now qemu-guest-agent` |

Then each VM > Options > QEMU Guest Agent > Enabled, followed by a full stop and start from Proxmox (a reboot from inside the guest doesn't add the device).

## Step 5: Proxmox and workers

Added pve01 and pve02 under Managed Servers, then a worker on each node: Backup Infrastructure > Backup Proxies > Add Proxy > Proxmox VE worker.

| Setting | Value |
|---|---|
| Resources | 2 vCPU, 2GB RAM |
| Network | vmbr0, static IP, gateway `10.10.99.1` |
| DNS | Set manually to `10.10.99.11` and `10.10.99.12` |

**Why one per node:** the VMs live on local storage, so the worker has to be on the same node as the VM it backs up. It attaches the VM's disks directly ("HotAdd" mode in the job log).

**Why static IPs:** the lab has no DHCP. A worker left on DHCP boots with no address.

## Step 6: Service account

```powershell
New-ADOrganizationalUnit -Name "Service Accounts" -Path "OU=Twilight,DC=lab,DC=twilight"
New-ADUser -Name "svc-veeam" -SamAccountName svc-veeam `
  -Path "OU=Service Accounts,OU=Twilight,DC=lab,DC=twilight" `
  -AccountPassword (Read-Host -AsSecureString "Password") `
  -Enabled $true -PasswordNeverExpires $true
Add-ADGroupMember "Domain Admins" -Members svc-veeam
```

A standard account for now. A gMSA is the better long term option once Veeam's Proxmox plug-in support for it is confirmed.

## Step 7: Backup jobs

Split by workload type instead of one job with exceptions:

| Job | VMs | Guest processing | Schedule | Retention |
|---|---|---|---|---|
| Lab - Domain Controllers | DC01, DC02 | Application aware, `TWILIGHT\svc-veeam` | Daily 1:00am | 7 restore points |
| Lab - Linux Servers | docker01 | Off | Daily 1:30am | 7 restore points |

**Why split:** each job has one guest processing mode, a failure in one doesn't mark the other red, and the 30 minute gap stops both hammering pve01's single SSD at once.

**Why application aware for the DCs:** Veeam has Windows flush Active Directory to disk before the snapshot, so a restored DC comes back consistent instead of "crash consistent".

## Step 8: Restore test

Home > Backups > Disk > docker01 > Restore guest files > Linux. Browsed into `/home/kayne/homelab` and confirmed the files and timestamps matched.

![Backup browser for docker01](images/09-restore.png)

## Step 9: Offsite copy (to do)

Veeam Community Edition **can't back up to object storage**. A Veeam product manager confirmed on the forums that it needs a paid edition. So Backblaze B2 through Veeam is out.

Plan: a scheduled `rclone` job copies `R:\Backups` to a Backblaze B2 bucket with Object Lock (immutability) turned on. It runs outside Veeam, costs only the storage, and still gives an offsite copy that can't be deleted or encrypted.

## Issues hit

| Problem | Cause | Fix |
|---|---|---|
| pve01 froze mid install, twice | The 960 EVO NVMe used for the repository had a temperature sensor stuck at 77°C, with the firmware's critical limit at 79°C. Under heavy writes the drive could drop off and freeze the host. | Pulled the drive. Repository moved to `local-lvm`. |
| Veeam half installed | pve01 froze 8 minutes into the install | Rolled VBR01 back to a snapshot and installed again |
| "Trust relationship failed" after the rollback | The snapshot held an old computer account password | `Test-ComputerSecureChannel -Repair` |
| Not enough space on `C:` | 80GB disk, Veeam wants about 45GB free | Grew the disk in Proxmox. A recovery partition sat after `C:`, so it was removed and `reagentc /enable` put recovery back on `C:`. |
| Setup.exe sat in Task Manager with no window | The downloaded ISO carried the "from the internet" flag | `Unblock-File` on the ISO before mounting |
| "No available worker was found" | No workers had been deployed. The VBR01 proxy can't back up Proxmox VMs. | Added a Proxmox VE worker on each node |
| Worker failed to start | Veeam's default worker is 6 vCPU and 6GB. pve01 has 4 cores: `MAX 4 vcpus allowed per VM on this node` | 2 vCPU, 2GB per worker |
| pve01 powered off with nothing logged | Heat. The SSD sat at 66 to 68°C (rated about 70°C), and the air inside the case was 39°C. The fans stay slow because Dell sets them from CPU temperature only. | Still to fix properly: Fan Control Override in the BIOS, fresh CPU paste, a fan for summer |
| Veeam services not running after a crash | They started before PostgreSQL was ready | `Start-Service postgresql*` then the Veeam services |
| DC01 showing 99% memory in Proxmox | The ballooning device wasn't reporting usage. Real usage was about 3GB. | Cosmetic. Kept the RAM at a sensible size. |

### Finding the crash cause

Proxmox keeps logs from earlier boots:

```
journalctl --list-boots | tail -3
journalctl -b -1 -n 40 --no-pager
journalctl -b -1 | grep -i -E "out of memory|oom|mce|thermal|panic|e1000e|hang"
smartctl -a /dev/nvme0 | grep -i -E "temperature|critical"
sensors
```

A log that stops dead with no errors means the box lost power or froze too hard to write anything. Temperatures and the Dell BIOS logs are the next place to look.

## Lessons

- A backup isn't real until it's been restored.
- Don't trust a drive that reports a critical warning, even when the warning looks wrong.
- Check the default resources in any wizard. Veeam's worker defaults were bigger than the whole host.
- No DHCP means every appliance needs a static IP, including ones a wizard builds for you.
- Rolling back a domain joined VM can break its trust with the domain.
- Community Edition can't write to object storage. Plan offsite copies around that.
- A small form factor PC in a cupboard in a Perth summer runs hot. Watch the drive temperatures, not just the CPU.

## Next

- Offsite copy with rclone and Backblaze B2
- Separate storage for the repository (NAS)
- Proper cooling for pve01
