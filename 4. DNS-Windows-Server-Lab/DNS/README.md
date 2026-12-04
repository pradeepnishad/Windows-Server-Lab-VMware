# Windows Server DNS Lab

A practical, step-by-step record of the DNS lab built on VMware Workstation using Windows Server and PowerShell.

## Lab at a glance

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation |
| Domain / DNS zone | `corp.lab` |
| DNS server / domain controller | `SERV-DC-01` |
| DNS server IPv4 | `192.168.50.10/24` |
| File server | `SERV-FS-01` — `192.168.50.20` |
| Client | `CLIENT01` — `192.168.50.30` |
| Mail host | `mail.corp.lab` — `192.168.50.40` |
| Reverse zone | `50.168.192.in-addr.arpa` |
| VMware network | `vmnet2`, NAT, subnet `192.168.50.0/24` |
| NAT gateway observed | `192.168.50.2` |
| DNS forwarders | `1.1.1.1`, `8.8.8.8` |

> DHCP is intentionally outside the scope of this DNS exercise and will be documented separately.

## Folder structure

```text
DNS/
├── README.md
├── images/
│   ├── README.md
│   └── 01-...webp
└── documentation/
    └── README.md
```

## What was completed

- Inspected the DNS zones and resource records on the domain controller.
- Verified the forward lookup zone and host records for the domain controller, file server, and client.
- Inspected the Active Directory DNS service-location (SRV) records.
- Verified the reverse lookup zone and PTR records.
- Created and tested the `FILES` CNAME alias for the file server.
- Created and tested the `mail` A record and domain MX record.
- Diagnosed outbound connectivity from the DNS server.
- Changed the VMware `vmnet2` network from host-only to NAT, then verified the default route and outbound connectivity.
- Configured DNS forwarders and tested external name resolution through the internal DNS server.

## Detailed runbook

The complete procedure, explanations, PowerShell commands, expected results, troubleshooting notes, and embedded screenshots are in:

**[documentation/README.md](documentation/README.md)**

## Important notes

- The screenshots are evidence of the commands and results observed during this lab. Where an early command failed and was later corrected, the documentation records both the issue and the successful verification.
- The initial CNAME creation command reported that `FILES` already existed. The existing record was inspected and its target was verified as `SERV-FS-01.corp.lab`; it was not necessary to create a duplicate.
- The PTR lookup for `192.168.50.10` initially returned `DNS name does not exist`. A PTR record for host `10` was then added to the reverse zone and successfully queried.
- The first external connectivity test failed while the VM was on the earlier host-only network configuration. After `vmnet2` was changed to NAT, the gateway, public IP connectivity, TCP port 53 connectivity, and external DNS resolution were verified.
- DHCP configuration is not included here.
