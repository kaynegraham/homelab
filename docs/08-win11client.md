# 08: Windows 11 client, DHCP failover and first GPOs

[Back to README](../README.md) · Previous: [07](07-dc02.md) · Next: [09](09-veeam.md)

> Status: planned (next)

## Goal

Give the domain something to manage. A real client machine, getting its address from the DCs, picking up policy from the Twilight OU.

- DHCP on both DCs, with failover so clients still get addresses when one DC is down
- A Windows 11 client joined to `lab.twilight`
- First Group Policy Objects linked to the Twilight OU
- Windows LAPS so every machine has a unique, rotating local admin password stored in AD

## Plan

| Part | Choice | Why |
|---|---|---|
| DHCP | DC01 and DC02, failover in load balance mode | The lab has no DHCP today. Failover matches the two DC setup, so one DC going down doesn't stop new leases. |
| Scope | `10.10.99.100` to `10.10.99.199` | Keeps .1 to .99 for static servers and appliances |
| Client | CL01, Windows 11 Enterprise Evaluation on pve01 | pve01 has the RAM since the 24GB upgrade |
| Policy | GPOs linked to the Twilight OU | Built in containers can't have GPOs linked to them |

## Step 1: DHCP on both DCs

| Setting | Value |
|---|---|
| Scope | `10.10.99.100` to `10.10.99.199`, /24 |
| Router (003) | `10.10.99.1` |
| DNS servers (006) | `10.10.99.11`, `10.10.99.12` |
| DNS domain name (015) | `lab.twilight` |
| Failover | Load balance 50/50 between DC01 and DC02 |

To do.

## Step 2: CL01 VM

| Setting | Value |
|---|---|
| Node | pve01 |
| OS type | Microsoft Windows 11/2022/2025 |
| BIOS | OVMF (UEFI), EFI disk with keys pre-enrolled |
| TPM | v2.0 (Windows 11 won't install without it) |
| Machine | q35 |
| CPU | 2 cores, `x86-64-v2-AES` |
| RAM | 4GB |
| Disk | 64GB, VirtIO SCSI |
| Network | vmbr0, VirtIO, DHCP |
| ISOs | Windows 11 Enterprise Evaluation plus the VirtIO ISO |

To do.

## Step 3: Domain join

Joined machines land in `Twilight\Computers` automatically because of the `redircmp` set up in [07](07-dc02.md).

To do.

## Step 4: First GPOs

| GPO | Linked to | What it does |
|---|---|---|
| Time zone | Twilight | Sets W. Australia Standard Time on every machine |
| Account lockout | Domain | Locks an account after repeated failed passwords |
| Windows LAPS | Twilight\Computers | Unique local admin password per machine, rotated and stored in AD |

To do.

## Step 5: Check it works

- CL01 gets an address from DHCP, and still does with one DC off
- `gpresult /r` on CL01 shows the GPOs applied
- The LAPS password shows on CL01's computer object in AD

To do.

## Issues hit

| Problem | Cause | Fix |
|---|---|---|

## Lessons

## Next

[09: Backups with Veeam](09-veeam.md) (already done, built ahead of this step)
