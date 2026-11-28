# Part 7 – Final verification and VMware snapshots

## Objective
Capture a known recovery point after the AD DS lab and domain joins are complete.

## Final environment status
| VM | Role | Address | Result |
|---|---|---:|---|
| `SERV-DC-01` | AD DS Domain Controller / DNS | `192.168.50.10` | Promotion successful |
| `SERV-FS-01` | Member server | `192.168.50.20` | Domain joined; secure channel verified |
| `CLIENT01` | Windows client | `192.168.50.30` | Domain joined; secure channel verified |

## Snapshot evidence
The screenshots show VMware Snapshot Manager for each of the three VMs. The existing snapshot labels visible include an AD-installed snapshot on the Domain Controller and Domain-joined snapshots on the member server and client.

Recommended naming convention for a future consistent checkpoint: `Day-1-ADDS-Completed`. Include a short description listing the domain, machine roles, and verification status.

## Snapshot safety notes
- A VMware snapshot is a short-term rollback point, not an independent backup.
- Avoid keeping a long chain of snapshots indefinitely; consolidate or remove snapshots according to the lab’s storage and recovery needs.
- For a multi-machine AD domain, restoring one VM to a much older point while leaving other domain members at a newer state can create time, computer-account, or trust inconsistencies. Restore a coordinated set when possible.
- For production AD, use supported system-state / VM-Generation ID-aware backup and recovery practices rather than relying on ordinary snapshots alone.

## Screenshots
![VMware Snapshot Manager for SERV-DC-01, showing AD-installed and current-state entries.](../Images/30-serv-dc-01-vmware-snapshot.png)

*VMware Snapshot Manager for SERV-DC-01, showing AD-installed and current-state entries.*
![VMware Snapshot Manager for SERV-FS-01, showing a Domain joined snapshot.](../Images/31-serv-fs-01-vmware-snapshot.png)

*VMware Snapshot Manager for SERV-FS-01, showing a Domain joined snapshot.*
![VMware Snapshot Manager for CLIENT01, showing a Domain joined snapshot.](../Images/32-client01-vmware-snapshot.png)

*VMware Snapshot Manager for CLIENT01, showing a Domain joined snapshot.*
