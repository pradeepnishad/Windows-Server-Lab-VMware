# Windows Server DHCP Lab

A practical, step-by-step record of configuring and validating the DHCP service on the Windows Server domain controller in the `corp.lab` lab environment.

## Lab at a glance

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation |
| Domain | `corp.lab` |
| DHCP server / domain controller | `SERV-DC-01.corp.lab` |
| DHCP server IPv4 | `192.168.50.10/24` |
| IPv4 network | `192.168.50.0/24` |
| VMware NAT gateway | `192.168.50.2` |
| DHCP scope name | `CORP-LAN-SCOPE` |
| DHCP scope ID | `192.168.50.0` |
| Address pool | `192.168.50.100` – `192.168.50.200` |
| Client | `CLIENT01.corp.lab` |
| Client reservation | `192.168.50.110` |
| Client MAC address | `00-0C-29-EF-01-62` |
| DNS server | `192.168.50.10` |

> `SERV-FS-01` is intentionally powered off because of host resource limitations. DHCP and client validation were completed using `SERV-DC-01` and `CLIENT01` only.

## Folder structure

```text
5. DHCP-Windows-Server-Lab/
├── README.md
├── images/
│   └── README.md
└── documentation/
    └── README.md
```

## What was completed

- Reviewed the DHCP Server role and DHCP management console on `SERV-DC-01`.
- Confirmed the DHCP server was authorized in Active Directory and the service was running.
- Created the IPv4 scope `CORP-LAN-SCOPE` for `192.168.50.0/24`.
- Configured the address pool `192.168.50.100`–`192.168.50.200` and an eight-day lease duration.
- Reviewed the exclusion wizard and left the exclusion list empty.
- Configured DHCP scope options 003 (router), 006 (DNS servers), and 015 (DNS domain name).
- Configured the scope's DNS dynamic update behavior.
- Verified the default route through the VMware NAT gateway.
- Released and renewed the client address, then verified the DHCP lease on the server.
- Created a DHCP reservation for `CLIENT01` at `192.168.50.110` using its MAC address.
- Verified the final client IP configuration and DNS name resolution.

## Detailed runbook

The full explanation, GUI procedure, PowerShell commands, expected results, troubleshooting notes, and embedded screenshots are in:

**[documentation/README.md](documentation/README.md)**

## Important lab notes

- The DHCP scope is an IPv4 scope. No IPv6 scope was configured in this exercise.
- The DHCP pool is `.100` through `.200`; the reservation for CLIENT01 is `.110`, which is inside that pool. The reservation ensures that the matching client identifier receives the reserved address rather than an arbitrary address from the pool.
- The DHCP client obtained `192.168.50.110`, with gateway `192.168.50.2`, DHCP server `192.168.50.10`, DNS server `192.168.50.10`, and DNS suffix `corp.lab`.
- An initial lease-query command contained a typo (`Get-DhcpServer4Lease`). The correct cmdlet is `Get-DhcpServerv4Lease`; the corrected query returned an active lease.
- `ipconfig /release` initially reported that no adapter was in a permissible state while the adapter was not yet configured as a DHCP client. After DHCP was enabled on CLIENT01, the release/renew sequence succeeded.
- The final `nslookup` checks confirmed that CLIENT01 used `SERV-DC-01.corp.lab` (`192.168.50.10`) and resolved both `corp.lab` and `SERV-DC-01.corp.lab` to `192.168.50.10`.
