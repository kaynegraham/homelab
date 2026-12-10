# Hardware

[Back to README](../README.md)

## pve01

| Part | Spec |
|---|---|
| Model | Dell OptiPlex 7040 SFF |
| CPU | Intel Core i5-6500, 4 cores @ 3.2GHz |
| RAM | 24GB DDR4-2133 (2x8GB + 2x4GB), all 4 slots used, max 64GB |
| Storage | 1TB Crucial BX500 SATA SSD |
| M.2 slot | Empty (960 EVO removed, see below) |
| NIC | 1x onboard gigabit |
| Boot mode | Legacy BIOS |

## pve02

| Part | Spec |
|---|---|
| Model | Desktop tower, Gigabyte H110 board |
| CPU | Intel Core i5, 3.0GHz (6th/7th gen) |
| RAM | 8GB DDR4 desktop |
| Storage | 250GB Samsung 850 EVO SATA SSD |
| M.2 slot | None |
| NIC | 1x onboard gigabit |
| Boot mode | UEFI |

See [06](06-pve02-cluster.md). The plan was to move RAM across from pve01, but it didn't fit, so pve02 stays on 8GB and pve01 kept all four sticks.

## Coming soon

| Part | Role |
|---|---|
| Small NUC | QDevice for the cluster, third vote. Low power, runs 24/7. |

## Backup drive (removed)

A Samsung 960 EVO went into pve01's M.2 slot (`SLOT3_M.2`, next to the RAM, under the drive cage) as backup storage. Its controller temperature sensor read a fixed 77°C, cool to the touch, against a critical limit of 79°C. The firmware trusts that sensor, and pve01 froze twice under heavy writes. Flash health was fine (15% used, 0 media errors), but 898 unsafe shutdowns and 10,480 logged errors were enough to retire it. See [09](09-veeam.md).

## Other gear

| Device | Role |
|---|---|
| FortiGate 60E | Lab firewall and router |
| Laptop | Management workstation |

## Current limits

- **Heat:** pve01's SSD runs at 66 to 68°C under load in summer, close to its limit. Dell sets fan speed from CPU temperature only.
- **RAM:** pve01 has room now at 24GB. pve02 is the tight one at 8GB with DC02 on it, so new VMs go on pve01 first.
- **Disk:** the BX500 has no DRAM cache, so it slows down under sustained writes. IO delay hit around 36% while installing Windows Server.

## Upgrade plan

| Priority | Upgrade | Why |
|---|---|---|
| Done | 2x8GB DDR4-2133 desktop RAM (Crucial CT8G4DFD8213) in the free slots, 24GB total | Room for DC01, a Windows 11 client, the Docker VM and Veeam. |
| Later | Swap the 2x4GB sticks for 2x8GB or 2x16GB | 32GB or 48GB once the lab grows |
| Next | Separate backup storage (NAS) | The 960 EVO failed, so backups currently share pve01's SSD |
| Next | Cooling for pve01 | Case air hit 39°C and the SSD 68°C in a Perth summer |
| Next | More RAM for pve02 | 8GB limits what can fail over to it. |
| Later | USB NIC (RTL8156B) or a box with two NICs | Needed for OPNsense |

## Buying notes

- The 7040 runs RAM at 2133MT/s and doesn't support XMP, so faster sticks just run slower. No point paying for speed or RGB.
- Avoid tall heatspreaders. Space around the RAM is tight in the SFF case.
- Must be non-ECC unbuffered desktop RAM (UDIMM). Registered or ECC server RAM (RDIMM) won't work.
