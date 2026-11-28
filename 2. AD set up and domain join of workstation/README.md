# AD setup and domain join of workstation

This project documents a GUI-first Windows Server Active Directory Domain Services (AD DS) lab built in VMware Workstation. It includes domain-controller promotion, Active Directory object administration, domain joining of a member server and Windows client, verification, and VM snapshots.

## Lab inventory

| Machine | Role | IPv4 address | Domain status |
|---|---|---:|---|
| `SERV-DC-01` | Domain Controller and DNS | `192.168.50.10` | Hosts `corp.lab` |
| `SERV-FS-01` | Member/file-server VM | `192.168.50.20` | Joined to `corp.lab` |
| `CLIENT01` | Windows client | `192.168.50.30` | Joined to `corp.lab` |

Subnet mask: `255.255.255.0`. Member machines use `192.168.50.10` as preferred DNS. The lab VMs were connected to the same VMware virtual network. The screenshots show no default gateway configured on the member server; this is suitable for an isolated same-subnet lab, but a real gateway is required for routed networks.

## Folder structure

- `Images/` — all 32 screenshots supplied during the lab, renamed descriptively.
- `documentation/` — step-by-step README files for each project part.

## Documentation index

1. [AD DS installation and Domain Controller promotion](documentation/01-ad-ds-installation-and-domain-controller-promotion.md)
2. [ADUC, OUs, users, and groups](documentation/02-aduc-organizational-units-users-and-groups.md)
3. [User account administration](documentation/03-user-account-administration.md)
4. [Computer objects and OU placement](documentation/04-computer-objects-and-ou-placement.md)
5. [SERV-FS-01 network troubleshooting and domain join](documentation/05-serv-fs-01-network-troubleshooting-and-domain-join.md)
6. [CLIENT01 domain join and verification](documentation/06-client01-domain-join-and-verification.md)
7. [Final verification and VMware snapshots](documentation/07-final-verification-and-vmware-snapshots.md)

## Outcome

The supplied screenshots document successful AD DS promotion, creation and management of directory objects, successful domain joining of both `SERV-FS-01` and `CLIENT01`, successful secure-channel checks, and VMware snapshots for all three VMs.

> Lab note: Screenshots are evidence of the actions/results visible at capture time. Where a setting or outcome is not visible in a screenshot, this document identifies it as a recorded lab configuration rather than claiming screenshot proof.
