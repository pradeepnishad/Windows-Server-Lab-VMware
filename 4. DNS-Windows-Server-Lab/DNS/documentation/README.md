# Windows Server DNS Lab — Practical Runbook

This document explains what was configured, why each step matters, the commands used, what the commands do, and how the results were verified. It follows the lab evidence captured on `SERV-DC-01`.

## 1. Lab topology and addressing

The lab uses a private IPv4 subnet on VMware Workstation. The DNS server is also the domain controller for `corp.lab`.

| System / component | Hostname or name | IPv4 address |
|---|---|---|
| Domain controller and DNS server | `SERV-DC-01.corp.lab` | `192.168.50.10` |
| File server | `SERV-FS-01.corp.lab` | `192.168.50.20` |
| Domain client | `CLIENT01.corp.lab` | `192.168.50.30` |
| Mail host | `mail.corp.lab` | `192.168.50.40` |
| VMware NAT gateway | — | `192.168.50.2` |
| DNS forwarders | Cloudflare / Google DNS | `1.1.1.1`, `8.8.8.8` |

The subnet mask shown in the server configuration is `255.255.255.0` (`/24`). The DNS server has a static address. Its DNS client configuration points to loopback (`127.0.0.1`) and IPv6 loopback (`::1`), so the server can query its own DNS service.

![Domain controller hostname and initial IP configuration](../images/01-domain-controller-hostname-and-ip-configuration.webp)

![DNS server network configuration](../images/07-dns-server-network-configuration.webp)

## 2. Inspect the DNS service and zones

### Why this matters

Before changing DNS, an administrator should inspect the zones already hosted by the server. This confirms that the expected forward and reverse zones exist and helps avoid creating duplicate zones or records.

### Commands

```powershell
Get-DnsServerZone

Get-DnsServerResourceRecord -ZoneName "corp.lab" |
    Format-Table HostName, RecordType, RecordData -AutoSize

Get-DnsServerResourceRecord -ZoneName "50.168.192.in-addr.arpa" |
    Format-Table HostName, RecordType, RecordData -AutoSize
```

### What the commands do

- `Get-DnsServerZone` lists the DNS zones hosted by the DNS server.
- `Get-DnsServerResourceRecord` retrieves the records stored in a specified zone.
- `Format-Table` presents selected properties in a readable table.

The lab output showed the `corp.lab` forward lookup zone and the `50.168.192.in-addr.arpa` reverse lookup zone. The forward zone contains the domain's host and service records. The reverse zone maps IPv4 addresses back to hostnames.

![DNS zones inventory](../images/02-dns-zones-inventory.webp)

![Forward lookup zone records](../images/04-forward-lookup-zone-records.webp)

![Reverse lookup zone records](../images/05-reverse-lookup-zone-records.webp)

![AD DNS service records and host records](../images/08-ad-dns-service-records-and-host-records.webp)

> The `corp.lab` zone also contains Active Directory service-location records such as `_ldap`, `_kerberos`, and `_gc`. Domain-joined clients use SRV records to locate domain services such as LDAP and Kerberos on the domain controller.

## 3. Verify forward lookup records

### Why this matters

A forward lookup resolves a hostname to an IP address. Clients and servers rely on this to locate domain controllers, file servers, application servers, and other network resources by name.

### Records observed in this lab

| Hostname | Record type | Address / target |
|---|---|---|
| `SERV-DC-01.corp.lab` | A | `192.168.50.10` |
| `SERV-FS-01.corp.lab` | A | `192.168.50.20` |
| `CLIENT01.corp.lab` | A | `192.168.50.30` |

The zone apex (`@`) also has the zone's NS and SOA records. The SRV records are used by Active Directory service discovery.

### Verification commands

```powershell
Resolve-DnsName SERV-DC-01.corp.lab -Server 192.168.50.10
Resolve-DnsName SERV-FS-01.corp.lab -Server 192.168.50.10
Resolve-DnsName CLIENT01.corp.lab -Server 192.168.50.10
```

### How to read the result

- `-Server 192.168.50.10` explicitly queries the lab DNS server rather than relying on whichever DNS server is configured on the machine.
- `Type A` is an IPv4 host record.
- `Section Answer` indicates that the DNS server returned the requested record as an answer.

All three hostnames resolved to the expected addresses in the captured results.

![Forward and host name resolution tests](../images/09-forward-and-hostname-resolution-tests.webp)

## 4. Verify reverse lookup and PTR records

### Why this matters

A reverse lookup resolves an IP address to a hostname. PTR records are useful in diagnostics, logging, and some applications that perform reverse DNS checks.

For subnet `192.168.50.0/24`, the reverse lookup zone name is:

```text
50.168.192.in-addr.arpa
```

The octets of the network address are reversed in the zone name.

### Verification commands

```powershell
Resolve-DnsName 192.168.50.20 -Type PTR -Server 192.168.50.10
Resolve-DnsName 192.168.50.30 -Type PTR -Server 192.168.50.10
```

The observed results mapped `.20` to `SERV-FS-01.corp.lab` and `.30` to `CLIENT01.corp.lab`.

![PTR lookup results for file server and client](../images/10-ptr-record-resolution-for-file-and-client.webp)

### Troubleshooting: missing domain-controller PTR

An initial lookup for the DNS server's own address returned `DNS name does not exist`:

```powershell
Resolve-DnsName 192.168.50.10 -Type PTR -Server 192.168.50.10
```

The reverse zone was inspected and showed PTR records for host IDs `20` and `30`, but no PTR record for `10`.

![PTR lookup before the domain-controller PTR record existed](../images/12-ptr-lookup-before-dc-ptr-record.webp)

![Reverse zone record inventory showing the existing PTR records](../images/13-reverse-zone-record-inventory.webp)

### Create the missing PTR record

```powershell
Add-DnsServerResourceRecordPtr `
    -Name "10" `
    -ZoneName "50.168.192.in-addr.arpa" `
    -PtrDomainName "SERV-DC-01.corp.lab."
```

Then verify:

```powershell
Resolve-DnsName 192.168.50.10 -Type PTR -Server 192.168.50.10
```

The query subsequently returned `SERV-DC-01.corp.lab`, confirming that the PTR record was available.

![Domain-controller PTR record creation and successful lookup](../images/15-dc-ptr-record-created-and-verified.webp)

## 5. Configure and verify a CNAME alias for the file server

### Why this matters

A CNAME (canonical name) record creates an alias that points to another DNS name. It lets users or applications use a stable, friendly name without needing to know the target server's actual hostname.

In this lab, the alias is:

```text
FILES.corp.lab  ->  SERV-FS-01.corp.lab
```

### Check whether the alias already exists

The attempted creation command was:

```powershell
Add-DnsServerResourceRecordCName `
    -Name "FILES" `
    -HostNameAlias "SERV-FS-01.corp.lab" `
    -ZoneName "corp.lab"
```

The DNS server returned `ResourceExists` for `FILES`. This means a record with that owner name was already present; it should be inspected rather than blindly recreated.

![CNAME creation attempt reporting that the record already exists](../images/14-cname-creation-existing-record-error.webp)

### Inspect the existing record

```powershell
Get-DnsServerResourceRecord -ZoneName "corp.lab" -Name "FILES" |
    Format-List *
```

For a concise view of the alias target:

```powershell
Get-DnsServerResourceRecord -ZoneName "corp.lab" -Name "FILES" |
    Select-Object HostName, RecordType,
        @{Name="CNAME_Target"; Expression={$_.RecordData.HostNameAlias}}
```

The output confirmed that `FILES` is a CNAME pointing to `SERV-FS-01.corp.lab.`.

![CNAME record details](../images/16-files-cname-record-details.webp)

![CNAME target verification](../images/17-files-cname-target-verification.webp)

### Resolve the alias

```powershell
Resolve-DnsName FILES.corp.lab -Server 192.168.50.10
```

The DNS response returned the CNAME target `SERV-FS-01.corp.lab`, followed by the target's A record `192.168.50.20`. This confirms that the alias ultimately resolves to the file server's address.

![FILES alias resolving to the file server](../images/18-files-alias-resolution-to-file-server.webp)

## 6. Create and verify the mail host A record and MX record

### Why this matters

- An A record maps a hostname to an IPv4 address.
- An MX (mail exchanger) record identifies the mail server responsible for receiving email for a domain.
- The MX record points to a hostname, and that hostname must itself resolve to an address record.

### Create the mail host A record

```powershell
Add-DnsServerResourceRecordA `
    -Name "mail" `
    -ZoneName "corp.lab" `
    -IPv4Address "192.168.50.40"
```

This creates `mail.corp.lab` with address `192.168.50.40`.

### Create the domain MX record

```powershell
Add-DnsServerResourceRecordMX `
    -Name "@" `
    -ZoneName "corp.lab" `
    -MailExchange "mail.corp.lab" `
    -Preference 10
```

`-Name "@"` means the apex of the `corp.lab` zone. Preference `10` is the MX priority value; lower preference values are preferred when multiple MX records exist.

### Verify the MX record

```powershell
Resolve-DnsName corp.lab -Type MX -Server 192.168.50.10
```

The captured response showed `mail.corp.lab` as the mail exchanger with preference `10`, and the additional section resolved the mail host to `192.168.50.40`.

![Mail A and MX record creation](../images/19-mail-a-record-and-mx-record-creation.webp)

![MX record resolution and mail host address](../images/20-mx-record-resolution-and-mail-host-address.webp)

> This lab configures DNS records only. It does not install or configure a mail-transfer service.

## 7. Diagnose the DNS server's outbound network connectivity

### Why this matters

A DNS forwarder can only be used if the DNS server can reach it over the network. When external name resolution fails, check the server's adapter, IP configuration, default route, gateway reachability, and TCP/UDP DNS connectivity before assuming the DNS role is faulty.

### Inspect the adapter and IP settings

```powershell
Get-NetAdapter

Get-NetIPConfiguration

Get-NetIPConfiguration -Detailed

ipconfig /all
```

These commands display the adapter status, link speed, IPv4 address, subnet mask, gateway, DNS client settings, and other interface details.

The screenshots show the server with:
- IPv4 address `192.168.50.10`
- Subnet mask `255.255.255.0`
- Static IPv4 configuration
- DNS client entries `::1` and `127.0.0.1`
- Initially, no IPv4 default gateway

![Network adapter status and link speed](../images/23-network-adapter-status-and-link-speed.webp)

![Detailed network configuration before gateway fix](../images/24-detailed-network-configuration-before-gateway-fix.webp)

![ipconfig all output before gateway fix](../images/25-ipconfig-all-network-settings-before-gateway-fix.webp)

### Initial connectivity failure

The initial test to an external DNS service failed:

```powershell
Test-NetConnection 1.1.1.1 -Port 53
```

The result showed `TcpTestSucceeded : False`. The route query also initially returned no matching default route:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

![Initial external DNS connectivity test failure](../images/22-external-dns-connectivity-test-before-network-fix.webp)

## 8. Correct the VMware Workstation network mode

### Why this matters

The VM was using a custom VMware network (`vmnet2`). The earlier configuration showed `vmnet2` as host-only. A host-only network is intended for communication within the host/VM private network and does not, by itself, provide the VM with internet access.

For this lab, `vmnet2` was changed to NAT so the VM could use the host's network connection through VMware's NAT service.

### VMware settings observed

- Network: `vmnet2`
- Subnet: `192.168.50.0`
- Mask: `255.255.255.0`
- DHCP service: disabled
- Host virtual adapter: enabled in the initial screenshot
- Final network mode: NAT

![Initial vmnet2 host-only configuration](../images/26-vmware-vmnet2-initial-host-only-configuration.webp)

![VMware vmnet2 NAT settings window](../images/27-vmware-vmnet2-nat-settings-window.webp)

![vmnet2 confirmed in NAT mode](../images/28-vmware-vmnet2-confirmed-nat-mode.webp)

### Verify the default route

After the network mode was changed, the server had a default route through `192.168.50.2`:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

The `0.0.0.0/0` destination prefix represents the default route. `NextHop` identifies the gateway to which traffic for destinations outside the local subnet is sent.

![Default route through the VMware NAT gateway](../images/29-default-route-through-vmware-nat-gateway.webp)

### Verify gateway and external connectivity

```powershell
ping 192.168.50.2
ping 1.1.1.1
```

Both tests succeeded in the later screenshot. Then test TCP port 53:

```powershell
Test-NetConnection 1.1.1.1 -Port 53
```

The later result showed `TcpTestSucceeded : True`.

![Successful gateway and public IP ping tests](../images/30-gateway-and-public-ip-connectivity-ping-tests.webp)

![Successful TCP connectivity test to public DNS port 53](../images/31-public-dns-port-53-connectivity-test-success.webp)

> `ping` tests ICMP reachability. `Test-NetConnection -Port 53` tests TCP connectivity to port 53. DNS can also use UDP port 53, so a successful TCP test alone does not prove every DNS transport path is available.

## 9. Test external DNS resolution

### Test a public DNS server directly

```powershell
Resolve-DnsName www.microsoft.com -Server 1.1.1.1
```

This sends the DNS query directly to Cloudflare DNS (`1.1.1.1`). The captured response included CNAME records and returned IPv4/IPv6 address information.

![External name resolution directly against 1.1.1.1](../images/32-external-name-resolution-directly-against-1-1-1-1.webp)

![External DNS resolution IPv4 and IPv6 results](../images/33-external-dns-resolution-ipv4-and-ipv6-results.webp)

## 10. Configure DNS forwarders on the Windows DNS server

### Why this matters

A DNS forwarder is an upstream DNS server to which the internal DNS server forwards queries it cannot answer from its own zones or cache. This allows domain clients to use the internal DNS server for both internal names (`corp.lab`) and external names.

The lab uses:
- Cloudflare DNS: `1.1.1.1`
- Google Public DNS: `8.8.8.8`

### Add and inspect forwarders

```powershell
Add-DnsServerForwarder -IPAddress 1.1.1.1,8.8.8.8

Get-DnsServerForwarder
```

The `Add-DnsServerForwarder` command configures the upstream DNS server IP addresses. `Get-DnsServerForwarder` confirms the configured values and displays forwarder settings such as timeout and root-hint behavior.

The captured output showed both `1.1.1.1` and `8.8.8.8` in the forwarder list.

![DNS forwarders configured and verified](../images/34-dns-forwarders-configured-and-verified.webp)

### Test external resolution through the internal DNS server

```powershell
Resolve-DnsName www.microsoft.com -Server 192.168.50.10
```

This is the important end-to-end test: the client query is sent to the Windows DNS server at `192.168.50.10`. The internal server resolves the public name using its configured forwarding path (or cache).

The captured output returned external CNAME and address records, confirming that external name resolution through the lab DNS server was working.

![External resolution through the domain DNS server](../images/35-external-resolution-through-domain-dns-server.webp)

## 11. Troubleshooting summary

| Symptom | Finding | Resolution / verification |
|---|---|---|
| PTR lookup for `192.168.50.10` failed | No PTR record for host ID `10` was present in the reverse zone | Added the PTR record and queried it again |
| CNAME creation returned `ResourceExists` | `FILES` already existed | Inspected the existing record and verified its target |
| `Get-NetRoute` initially returned no default route | The VM had no usable default gateway route at that point | Changed `vmnet2` to NAT and verified the default route via `192.168.50.2` |
| TCP test to `1.1.1.1:53` initially failed | Outbound path was not working before the VMware network change | After NAT configuration, the TCP test succeeded |
| External name resolution needed to work for domain clients | The DNS server needed an upstream resolution path | Configured forwarders and queried an external name through `192.168.50.10` |

## 12. Final validation checklist

- [x] `corp.lab` forward lookup zone inspected.
- [x] `50.168.192.in-addr.arpa` reverse lookup zone inspected.
- [x] Domain controller, file server, and client A records resolved.
- [x] Active Directory SRV records inspected.
- [x] File server and client PTR records resolved.
- [x] Domain controller PTR record added and resolved.
- [x] `FILES.corp.lab` CNAME target inspected and alias resolved.
- [x] `mail.corp.lab` A record and `corp.lab` MX record resolved.
- [x] VMware NAT gateway and default route verified.
- [x] Public IP and TCP port 53 connectivity verified.
- [x] DNS forwarders configured and inspected.
- [x] External DNS resolution through the internal DNS server verified.
- [ ] DHCP scope, options, reservations, authorization, and client lease testing — **planned separately**.

## 13. DHCP scope of the next practical

DHCP has deliberately not been configured in this document. It will be a separate practical covering the DHCP Server role, Active Directory authorization, IPv4 scope creation, exclusions, reservations, scope options (router, DNS server, and DNS suffix), lease assignment, and client-side validation.
