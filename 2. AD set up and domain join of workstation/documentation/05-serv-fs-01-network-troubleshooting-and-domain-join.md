# Part 5 – SERV-FS-01 network troubleshooting and domain join

## Objective
Configure the member server’s IPv4 and DNS settings, verify connectivity and Domain Controller discovery, join `SERV-FS-01` to `corp.lab`, and verify the secure channel.

## Final lab network settings
| Setting | SERV-DC-01 | SERV-FS-01 |
|---|---:|---:|
| IPv4 address | `192.168.50.10` | `192.168.50.20` |
| Subnet mask | `255.255.255.0` | `255.255.255.0` |
| Preferred DNS | Local DNS (`127.0.0.1` was shown on DC) | `192.168.50.10` |
| Default gateway | Not shown / not required for isolated same-subnet communication | Blank in final `ipconfig /all` |

Both machines must be connected to the same VMware virtual network for direct same-subnet communication. Use a real gateway only if the lab needs routed connectivity.

## GUI network configuration
1. On `SERV-FS-01`, press `Win + R`, enter `ncpa.cpl`, and press Enter.
2. Right-click Ethernet0 → **Properties** → **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
3. Select **Use the following IP address** and enter `192.168.50.20`, subnet mask `255.255.255.0`.
4. Set preferred DNS to `192.168.50.10`. Leave the gateway blank for an isolated lab with no router.
5. Confirm SERV-FS-01 and SERV-DC-01 use the same VMware VMnet.

## Troubleshooting lesson
An early ping targeted `192.168.10.10`, while the DC’s actual address in the later lab configuration was `192.168.50.10`. The FS server’s first configuration also showed a gateway in the `192.168.10.0/24` network, inconsistent with its `192.168.50.0/24` address. The configuration was corrected and the ping then succeeded.

## Pre-join validation commands
Run on SERV-FS-01:

```cmd
ipconfig /all
ping 192.168.50.10
nslookup corp.lab
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.lab
nltest /dsgetdc:corp.lab
```

Expected DC discovery: `SERV-DC-01.corp.lab` at `192.168.50.10`. The screenshot shows the first `nslookup` timed out before returning the correct answer; the SRV lookup and `nltest /dsgetdc` returned the Domain Controller. If DNS timeouts persist, inspect DNS service health, firewall rules, network adapter configuration, and DNS client settings. `Server: Unknown` in `nslookup` can indicate missing reverse lookup / PTR mapping for the DNS server IP; it does not by itself prove forward DNS is failing.

## Domain join – GUI
1. On SERV-FS-01, press `Win + R` → enter `sysdm.cpl`.
2. Open **Computer Name** → **Change**.
3. Under **Member of**, select **Domain** and enter `corp.lab`.
4. Authenticate with an authorized domain account (the lab used `CORP\Administrator`).
5. Confirm the welcome message and restart the server.

## Post-join verification
After restart, sign in with a domain account and run:

```cmd
whoami
systeminfo | findstr /B /C:"Domain"
nltest /sc_verify:corp.lab
```

The lab output showed `corp\administrator`, domain `corp.lab`, and `NERR_Success` for trusted Domain Controller connection and trust verification.

## Screenshots
![Initial IPv4 settings showed a 192.168.50.10 destination context mismatch and loopback DNS.](../Images/20-serv-fs-01-initial-ipv4-settings.png)

*Initial IPv4 settings showed a 192.168.50.10 destination context mismatch and loopback DNS.*
![Ping to 192.168.10.10 failed because the DC was using 192.168.50.10.](../Images/21-serv-fs-01-ping-failure-wrong-destination-subnet.png)

*Ping to 192.168.10.10 failed because the DC was using 192.168.50.10.*
![Corrected SERV-FS-01 IPv4 settings: 192.168.50.20/24 and DNS 192.168.50.10.](../Images/22-serv-fs-01-corrected-ipv4-and-dns-settings.png)

*Corrected SERV-FS-01 IPv4 settings: 192.168.50.20/24 and DNS 192.168.50.10.*
![SERV-FS-01 successfully pings 192.168.50.10 and resolves corp.lab / LDAP SRV records.](../Images/23-serv-fs-01-ping-and-dns-resolution.png)

*SERV-FS-01 successfully pings 192.168.50.10 and resolves corp.lab / LDAP SRV records.*
![nltest /dsgetdc:corp.lab discovers SERV-DC-01.corp.lab.](../Images/24-serv-fs-01-domain-controller-discovery.png)

*nltest /dsgetdc:corp.lab discovers SERV-DC-01.corp.lab.*
![Windows confirms: Welcome to the corp.lab domain.](../Images/25-serv-fs-01-domain-join-welcome.png)

*Windows confirms: Welcome to the corp.lab domain.*
![Post-join whoami, domain membership, and nltest secure-channel verification succeed.](../Images/26-serv-fs-01-domain-and-secure-channel-verification.png)

*Post-join whoami, domain membership, and nltest secure-channel verification succeed.*
