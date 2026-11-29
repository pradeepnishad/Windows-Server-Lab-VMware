# Part 06 – Domain Join Troubleshooting Runbook

This part records the L2 diagnostic procedure for a workstation that cannot join `corp.lab`. The available screenshots confirm successful domain membership and secure-channel validation, but do not include a separate failed-join simulation. The steps below are a runbook, not a claim that a failure was reproduced.

## Step 1 – Check client IP and DNS configuration

Run ipconfig /all and confirm the client uses the domain controller DNS server for AD name resolution. In this lab, the expected DNS server is 192.168.50.10. A public DNS resolver should not be the client's only DNS server for AD discovery.

### Procedure

```powershell
ipconfig /all
```

## Step 2 – Resolve the domain name

Check that the client can resolve corp.lab using its configured DNS server.

### Procedure

```powershell
nslookup corp.lab
```

## Step 3 – Resolve the AD LDAP SRV record

Active Directory clients use service records to locate domain controllers. A missing or incorrect SRV response often indicates DNS configuration or registration problems.

### Procedure

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.lab
```

## Step 4 – Locate a domain controller

Use nltest to ask Windows to locate a DC for the domain.

### Procedure

```powershell
nltest /dsgetdc:corp.lab
```

## Step 5 – Check selected network ports

These checks test basic TCP reachability to common AD services. They are not a complete domain-join port validation; RPC endpoint mapper/dynamic RPC and other services may also be required.

### Procedure

```powershell
Test-NetConnection 192.168.50.10 -Port 53
Test-NetConnection 192.168.50.10 -Port 88
Test-NetConnection 192.168.50.10 -Port 389
Test-NetConnection 192.168.50.10 -Port 445
```

## Step 6 – Review NetSetup.log

When a domain join fails, inspect the client-side setup log for the detailed error and timestamp.

### Procedure

```text
C:\Windows\Debug\NetSetup.log
```

## Verification notes

Common causes include incorrect DNS, network reachability, wrong domain name, insufficient join permissions, time skew, firewall restrictions, existing computer-account/reuse restrictions and DC/DNS health. Capture the exact Windows error, timestamp, client IP, DNS server and account used. Attach screenshots of each diagnostic result when you reproduce a failed join.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
