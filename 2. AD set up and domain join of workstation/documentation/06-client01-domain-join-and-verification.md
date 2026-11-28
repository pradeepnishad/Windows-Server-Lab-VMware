# Part 6 – CLIENT01 domain join and verification

## Objective
Configure the Windows client to use the AD DNS server, validate network and Domain Controller discovery, join `corp.lab`, and verify domain authentication and secure-channel health.

## Client network settings
| Setting | Value |
|---|---|
| Computer name | `CLIENT01` |
| IPv4 address | `192.168.50.30` |
| Subnet mask | `255.255.255.0` |
| Preferred DNS | `192.168.50.10` |
| Default gateway | Blank for isolated same-subnet lab |

## Pre-join validation
On CLIENT01, configure IPv4 through `ncpa.cpl`, then run:

```cmd
ping 192.168.50.10
nslookup corp.lab
nltest /dsgetdc:corp.lab
```

The supplied screenshot shows successful ping with 0% packet loss, domain name resolution to `192.168.50.10`, and successful discovery of `SERV-DC-01.corp.lab`. The initial `nslookup` response displayed a timeout before returning the correct answer; investigate repeated timeouts if they continue.

## Domain join – GUI
1. Press `Win + R` → enter `sysdm.cpl`.
2. Open **Computer Name** → **Change**.
3. Select **Domain**, enter `corp.lab`, and click **OK**.
4. Provide authorized domain credentials.
5. Confirm the welcome message and restart CLIENT01.

## Post-join verification
Sign in using a domain account and run:

```cmd
whoami
nltest /sc_verify:corp.lab
```

The supplied screenshot shows `corp\administrator` and successful secure-channel verification with `SERV-DC-01.corp.lab`; both trusted DC connection status and trust verification status returned `NERR_Success`.

## Screenshots
![CLIENT01 successfully pings the Domain Controller, resolves corp.lab, and discovers SERV-DC-01.](../Images/27-client01-network-connectivity-and-dc-discovery.png)

*CLIENT01 successfully pings the Domain Controller, resolves corp.lab, and discovers SERV-DC-01.*
![Windows confirms CLIENT01 has joined the corp.lab domain.](../Images/28-client01-domain-join-welcome.png)

*Windows confirms CLIENT01 has joined the corp.lab domain.*
![CLIENT01 authenticates as corp\administrator and verifies its secure channel.](../Images/29-client01-domain-authentication-and-secure-channel.png)

*CLIENT01 authenticates as corp\administrator and verifies its secure channel.*
