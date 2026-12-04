# Windows Server DHCP Lab — Practical Runbook

This document explains what was configured, why each step matters, what the GUI settings and commands do, and how the results were verified. It follows the screenshots and observed results from the lab using `SERV-DC-01` and `CLIENT01`.

## 1. Lab topology and addressing

The DHCP server is the Windows Server domain controller for `corp.lab`. It provides IPv4 configuration to the Windows client on the private VMware network.

| System / component | Hostname or name | IPv4 address |
|---|---|---|
| Domain controller and DHCP/DNS server | `SERV-DC-01.corp.lab` | `192.168.50.10` |
| Windows client | `CLIENT01.corp.lab` | `192.168.50.110` (reserved) |
| VMware NAT gateway | — | `192.168.50.2` |
| IPv4 network | — | `192.168.50.0/24` |
| DHCP address pool | — | `192.168.50.100`–`192.168.50.200` |

`SERV-FS-01` (`192.168.50.20`) was kept powered off because of resource limitations. It was not required for the DHCP scope or the client lease tests in this exercise.

![DHCP role and Server Manager status](../images/01-dhcp-role-and-server-manager-status.webp)

## 2. Understand DHCP before configuring it

### What DHCP is

Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration to clients. Instead of manually entering an IP address, subnet mask, gateway, and DNS server on every workstation, a client requests a lease from a DHCP server.

### Why we need it in this lab

`CLIENT01` needs a valid address on `192.168.50.0/24`, a route to other networks, and the internal DNS server address so it can resolve names in `corp.lab`. DHCP distributes these settings consistently and makes client onboarding easier.

### The basic DHCP lease process (DORA)

1. **Discover** — the client broadcasts to find available DHCP servers.
2. **Offer** — a DHCP server offers an available address and configuration.
3. **Request** — the client requests the offered address.
4. **Acknowledge** — the server confirms the lease and its duration.

The successful lease and client configuration shown later in this runbook are evidence that the client obtained its settings from the lab DHCP server.

## 3. Check the DHCP server and authorization

### Why authorization matters

In an Active Directory domain, a Windows DHCP server must be authorized in AD before it can lease addresses. This is a security control that helps prevent an unauthorized DHCP server from distributing incorrect network settings to domain clients.

### GUI procedure

1. Open **Server Manager** on `SERV-DC-01`.
2. Open **Tools → DHCP**.
3. Expand the DHCP server and inspect the IPv4 and IPv6 nodes.
4. Confirm that the DHCP server is authorized. The DHCP server node should show a healthy/authorized state.
5. If it is not authorized, use the server context menu and select **Authorize**, then refresh the console. Do not select **Unauthorize** on a server that should be providing leases.

The console screenshot shows the server management context menu. The later scope tree and successful lease prove that the service was functioning for this lab.

![DHCP console server management](../images/02-dhcp-console-server-management.webp)

![DHCP server authorization management menu](../images/07-dhcp-server-authorization-management.webp)

### Service check

On the DHCP server, the service can be checked with:

```powershell
Get-Service DHCPServer
```

Expected state: `Running`. The Server Manager view captured during the lab showed the DHCP Server service running with an automatic startup type.

> The Server Manager event list initially displayed DHCP authorization-related errors (including an event message that the DHCP service failed to see a directory server for authorization). Treat those event entries as a troubleshooting clue, not as proof of the final state. Confirm the current authorization state and test an actual client lease. The later successful lease is the functional validation in this lab.

## 4. Create the IPv4 DHCP scope

### What is a scope?

A DHCP scope is the range of IPv4 addresses and related options that a DHCP server can lease to clients on a particular subnet. A scope also defines the subnet mask and lease duration.

### GUI procedure

1. In the DHCP console, expand the server.
2. Right-click **IPv4** and select **New Scope**.
3. Name the scope `CORP-LAN-SCOPE`.
4. Configure the subnet range:
   - Start IP: `192.168.50.100`
   - End IP: `192.168.50.200`
   - Subnet mask: `255.255.255.0`
5. Set the lease duration to **8 days**.
6. Continue to the exclusions page.

### Why this range?

The `.100`–`.200` range is the dynamic address pool selected for client devices in this lab. The server and infrastructure addresses are outside this range, for example `SERV-DC-01` uses the static address `.10` and the VMware gateway is `.2`.

![DHCP scope created in the IPv4 console](../images/06-dhcp-ipv4-scope-created.webp)

![DHCP scope general properties and lease duration](../images/08-dhcp-scope-general-properties-and-lease-duration.webp)

## 5. Configure exclusions and delay

### What exclusions do

An exclusion prevents the DHCP server from leasing one or more addresses from the scope. Exclusions are useful when addresses inside the subnet are reserved for devices configured with static IP addresses.

### What we did

The **Add Exclusions and Delay** page was reviewed. No exclusion range was entered in the captured configuration, so the exclusion list remained empty. The subnet delay was left at `0` milliseconds.

![DHCP scope exclusion configuration](../images/03-dhcp-scope-exclusion-configuration.webp)

> A DHCP reservation and an exclusion are different. A reservation maps a particular client identifier (usually its MAC address) to a specific address. An exclusion simply prevents dynamic allocation of an address or range. This lab used a reservation for CLIENT01 and did not configure an exclusion range.

## 6. Configure DHCP options 003, 006, and 015

DHCP options tell clients how to communicate on the network and which DNS namespace to use. These settings were configured at the scope level.

| Option | Name | Configured value | Purpose |
|---|---|---|---|
| 003 | Router | `192.168.50.2` | Default gateway used to reach destinations outside the local subnet |
| 006 | DNS Servers | `192.168.50.10` | Internal DNS server used to resolve `corp.lab` names |
| 015 | DNS Domain Name | `corp.lab` | DNS suffix associated with the client network |

### Option 003 — Router

The router option supplies the client's default gateway. In this VMware lab, `192.168.50.2` is the NAT gateway. The client's default route later confirmed this next hop.

### Option 006 — DNS Servers

The DNS server option points clients to `192.168.50.10`, where the `corp.lab` DNS zone is hosted. Domain clients should use the internal DNS server for Active Directory name resolution rather than a public DNS resolver.

### Option 015 — DNS Domain Name

The domain-name option supplies the DNS suffix `corp.lab`. This allows clients to use the domain's DNS namespace when resolving unqualified hostnames, depending on the client's DNS search configuration.

![DHCP scope DNS domain and DNS server wizard page](../images/04-dhcp-scope-dns-domain-and-dns-server-options.webp)

The WINS wizard page was left blank because this lab does not use WINS. WINS is a legacy NetBIOS name-resolution service and is not required for the DNS-based Active Directory environment built here.

![DHCP scope WINS options left unconfigured](../images/05-dhcp-scope-wins-options.webp)

The completed scope options were verified in the DHCP console:

![DHCP scope options 003, 006, and 015](../images/10-dhcp-scope-options-router-dns-and-domain.webp)

## 7. Configure DHCP DNS dynamic updates

### Why this matters

DHCP can work with DNS to register or update client DNS records. This helps keep DNS information aligned with the IP addresses leased to clients.

### Settings observed in the scope DNS properties

- **Enable DNS dynamic updates according to the settings below**: enabled.
- **Dynamically update DNS records only if requested by the DHCP clients**: selected.
- **Discard A and PTR records when lease is deleted**: enabled.
- **Dynamically update DNS records for DHCP clients that do not request updates**: not selected.
- **Disable dynamic updates for DNS PTR records**: not selected.
- DHCP name protection was shown as disabled.

These settings mean the DHCP server is configured to perform DNS updates when the client requests them, and to discard the associated A/PTR records when the lease is deleted. The screenshot records the configured policy; it does not by itself prove that a particular client A/PTR record was dynamically registered.

![DHCP scope DNS dynamic update settings](../images/09-dhcp-scope-dns-dynamic-update-settings.webp)

## 8. Verify the default route on the DHCP server

A DHCP option can be configured correctly while the underlying network route is still wrong. The server's route table was checked to confirm that the VMware NAT gateway is the next hop for the default route.

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

The observed result showed:

```text
DestinationPrefix : 0.0.0.0/0
NextHop           : 192.168.50.2
```

This is consistent with the router value configured in DHCP option 003.

![Default route through VMware NAT gateway](../images/11-dhcp-default-route-through-vmware-gateway.webp)

## 9. Obtain a DHCP lease on CLIENT01

### Why this matters

Creating a scope does not prove that clients can use it. The client must be configured to obtain an address automatically and must be able to reach the DHCP server.

### Release and renew the address

On `CLIENT01`, after enabling automatic IPv4 configuration, run PowerShell or Command Prompt as appropriate:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

- `ipconfig /release` releases the current DHCP IPv4 lease.
- `ipconfig /renew` asks the DHCP server for a lease.
- `ipconfig /all` displays detailed adapter configuration, including DHCP status, lease information, DHCP server, gateway, and DNS server.

An early `ipconfig /release` attempt reported that no adapter was in a state permissible for the operation. This occurred before the client adapter was ready to release a DHCP lease. After the client was configured for DHCP, the release/renew sequence succeeded and the client received `192.168.50.110`.

![Client DHCP release and renew process](../images/12-client-dhcp-release-and-renew-process.webp)

### Verify the received configuration

The captured `ipconfig /all` output showed:

| Parameter | Observed value |
|---|---|
| Host name | `CLIENT01` |
| Primary DNS suffix | `corp.lab` |
| DHCP Enabled | `Yes` |
| IPv4 address | `192.168.50.110` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.50.2` |
| DHCP server | `192.168.50.10` |
| DNS server | `192.168.50.10` |
| Connection-specific DNS suffix | `corp.lab` |

This confirms that the client received the intended network settings from `SERV-DC-01`.

![CLIENT01 received DHCP network configuration](../images/13-client-received-dhcp-network-configuration.webp)

## 10. Verify the DHCP lease on the server

### Correct PowerShell cmdlet

The first attempt used `Get-DhcpServer4Lease`, which PowerShell did not recognize. The cmdlet name was misspelled. The correct command uses `v4` in the name:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.50.0
```

To filter the output for CLIENT01:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.50.0 |
    Where-Object { $_.HostName -like "*CLIENT01*" }
```

### What the command does

- `Get-DhcpServerv4Lease` retrieves IPv4 leases from the DHCP server.
- `-ScopeId 192.168.50.0` selects the scope for the `192.168.50.0/24` subnet.
- `Where-Object` filters the returned leases by hostname.

The successful result showed:

| Field | Observed value |
|---|---|
| IPAddress | `192.168.50.110` |
| ScopeId | `192.168.50.0` |
| HostName | `CLIENT01.corp.lab` |
| AddressState | `Active` |

![DHCP lease command typo and troubleshooting](../images/14-dhcp-lease-command-typo-troubleshooting.webp)

![Active DHCP lease for CLIENT01](../images/15-active-dhcp-lease-for-client01.webp)

## 11. Create a DHCP reservation for CLIENT01

### What is a reservation?

A DHCP reservation associates a particular client identifier (normally the network adapter's MAC address) with a chosen IP address. The client still uses DHCP, but the server consistently offers the reserved address to that client.

### Client details used

| Field | Value |
|---|---|
| Reservation name | `CLIENT01-RESERVATION` |
| IP address | `192.168.50.110` |
| MAC address | `00-0C-29-EF-01-62` |
| Supported types | `Both` (as selected in the wizard) |

### GUI procedure

1. In the DHCP console, expand **IPv4 → CORP-LAN-SCOPE → Reservations**.
2. Right-click **Reservations** and select **New Reservation**.
3. Enter the reservation name, IP address, and client MAC address.
4. Keep the supported type as **Both**, as selected in the lab.
5. Select **Add**.

The reservation was created for the address the client had already received. The reservation makes that address assignment persistent for the matching client identity.

![CLIENT01 DHCP reservation creation dialog](../images/16-client01-dhcp-reservation-creation.webp)

![CLIENT01 DHCP reservation displayed in the console](../images/17-client01-dhcp-reservation-in-console.webp)

### Verify the client after reservation

The final client configuration continued to show `192.168.50.110`, DHCP enabled, and `192.168.50.10` as both DHCP and DNS server.

![CLIENT01 final IP configuration after reservation](../images/18-client01-final-ip-configuration-after-reservation.webp)

> The reservation is visible in the DHCP console and the client retained the reserved address. If you later change the client NIC or MAC address, update the reservation to match the new identifier.

## 12. Final client-side DNS validation

DHCP provides the DNS server address to the client, but a successful lease alone does not prove DNS queries are working. We therefore tested name resolution from CLIENT01.

### Commands

```powershell
nslookup corp.lab
nslookup SERV-DC-01.corp.lab
```

### What the results showed

For both queries, the DNS server reported by `nslookup` was:

```text
Server:  SERV-DC-01.corp.lab
Address: 192.168.50.10
```

The queried names both resolved to `192.168.50.10`:

- `corp.lab` → `192.168.50.10`
- `SERV-DC-01.corp.lab` → `192.168.50.10`

This confirms that CLIENT01 is using the internal DNS server supplied through its network configuration and that the two tested DNS names resolve successfully.

![Client-side DNS resolution after DHCP](../images/19-client-side-dns-resolution-after-dhcp.webp)

## 13. Final validation summary

| Validation | Expected / observed result | Status |
|---|---|---|
| DHCP Server service | Running | Passed |
| DHCP server authorization | Server operating as authorized domain DHCP server | Passed functionally through successful lease |
| IPv4 scope | `CORP-LAN-SCOPE`, `192.168.50.0/24` | Passed |
| Address pool | `.100`–`.200` | Configured |
| Lease duration | 8 days | Configured |
| Option 003 | `192.168.50.2` | Passed |
| Option 006 | `192.168.50.10` | Passed |
| Option 015 | `corp.lab` | Passed |
| Client DHCP lease | `192.168.50.110` | Passed |
| Server-side lease state | `Active` | Passed |
| Reservation | `CLIENT01-RESERVATION` → `.110` | Created and visible |
| Client-side DNS | Both tested names resolve to `.10` | Passed |

## 14. Troubleshooting notes and interview points

### DHCP server is not issuing addresses

Check the following in order:

1. Is the DHCP Server service running?
2. Is the DHCP server authorized in Active Directory?
3. Is the IPv4 scope activated?
4. Is the scope address pool exhausted?
5. Is the client adapter connected to the correct virtual network?
6. Is the client configured to obtain an IPv4 address automatically?
7. Are DHCP traffic and network connectivity permitted between the client and server?

Useful commands:

```powershell
Get-Service DHCPServer
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.50.0
ipconfig /all
```

### Client receives an address but cannot reach outside the subnet

Check DHCP option 003 and the client's default route:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

In this lab, the expected gateway is `192.168.50.2`.

### Client cannot resolve domain names

Check option 006, the DNS client configuration, and the DNS server itself:

```powershell
ipconfig /all
nslookup corp.lab
nslookup SERV-DC-01.corp.lab
```

The expected DNS server is `192.168.50.10`.

### DHCP lease cmdlet not recognized

Use the correct command spelling:

```powershell
Get-DhcpServerv4Lease
```

The `v4` portion is part of the cmdlet name; `Get-DhcpServer4Lease` is not the correct cmdlet.

### Interview concepts to explain

- DHCP DORA process.
- Difference between a scope, exclusion, reservation, and lease.
- Purpose of DHCP options 003, 006, and 015.
- Why an AD-domain DHCP server needs authorization.
- How DHCP can update DNS A and PTR records.
- How to identify the DHCP server and lease details using `ipconfig /all`.
- How to inspect leases using `Get-DhcpServerv4Lease`.

## 15. Scope and limitations of this practical

- This exercise configured and validated IPv4 DHCP only; IPv6 DHCP was not configured.
- No exclusion range was added to the scope.
- WINS values were left blank because WINS is not used in this lab.
- DNS dynamic update behavior was configured, but the evidence in this runbook does not claim a separate verification of a DHCP-created client A/PTR record.
- The file server was kept powered off to conserve host resources. It was not needed for the DHCP client lease and DNS tests.
