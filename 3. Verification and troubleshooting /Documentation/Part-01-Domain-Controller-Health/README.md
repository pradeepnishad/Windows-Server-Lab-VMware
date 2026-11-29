# Part 01 – Domain Controller Health Validation

This practical validates the basic health of the domain controller `SERV-DC-01` for the `corp.lab` domain. A service being Running is only one signal; combine service state, DCDIAG, SYSVOL shares and event logs.

## Step 1 – Review Server Manager roles

Confirm that the expected server roles are installed before performing health checks. In this lab, Server Manager showed Active Directory Domain Services, DNS and File and Storage Services.

### Evidence

![Server Manager dashboard on SERV-DC-01 showing installed roles](../../Images/01-server-manager-dashboard.png)

*Server Manager dashboard on SERV-DC-01 showing installed roles*

## Step 2 – Check AD DS service

AD DS hosts the directory database and handles directory operations. If the service is unavailable, domain authentication and directory queries can be affected.

### Procedure

```powershell
Get-Service NTDS
```

### Evidence

![Active Directory Domain Services service status](../../Images/02-service-ad-ds.png)

*Active Directory Domain Services service status*

## Step 3 – Check DNS Server service

DNS is essential for Active Directory because clients locate domain controllers using DNS records, including LDAP service (SRV) records.

### Procedure

```powershell
Get-Service DNS
```

### Evidence

![DNS Server service status](../../Images/03-service-dns.png)

*DNS Server service status*

## Step 4 – Check Kerberos KDC

The Key Distribution Center supports Kerberos authentication by issuing tickets. Kerberos is the default authentication protocol in a typical AD domain.

### Procedure

```powershell
Get-Service KDC
```

### Evidence

![Kerberos Key Distribution Center service status](../../Images/04-service-kdc.png)

*Kerberos Key Distribution Center service status*

## Step 5 – Check Netlogon

Netlogon supports secure-channel operations and domain-controller locator functions used by domain members.

### Procedure

```powershell
Get-Service Netlogon
```

### Evidence

![Netlogon service status](../../Images/05-service-netlogon.png)

*Netlogon service status*

## Step 6 – Check DFS Replication

DFSR replicates SYSVOL content between domain controllers. In a single-DC lab, check service state and SYSVOL readiness; a Running state alone does not prove replication health.

### Procedure

```powershell
Get-Service DFSR
```

### Evidence

![DFS Replication service status](../../Images/06-service-dfsr.png)

*DFS Replication service status*

## Step 7 – Check Windows Time

Kerberos is sensitive to clock skew. Verify that Windows Time is running and that domain members use a reliable time source.

### Procedure

```powershell
Get-Service W32Time
```

### Evidence

![Windows Time service status](../../Images/07-service-windows-time.png)

*Windows Time service status*

## Step 8 – Run DCDIAG

DCDIAG runs tests against domain-controller functions. The initial run passed many tests but reported a DFSREvent failure and SystemLog warnings. The DNS summary and Advertising test passed.

### Procedure

```powershell
dcdiag
dcdiag /test:dns
dcdiag /test:advertising
```

### Evidence

![Initial DCDIAG output with DFSREvent and SystemLog findings](../../Images/08-dcdiag-full-run.png)

*Initial DCDIAG output with DFSREvent and SystemLog findings*

## Step 9 – Review DNS and Advertising test results

A passing DNS test indicates the tested DNS checks succeeded. Advertising checks whether the server advertises itself correctly as a domain controller. Do not interpret these two passing tests as proof that every DC component is healthy.

### Procedure

```powershell
dcdiag /test:dns
dcdiag /test:advertising
```

### Evidence

![DCDIAG DNS summary](../../Images/09-dcdiag-summary.png)

*DCDIAG DNS summary*

## Step 10 – Confirm DNS and Advertising evidence

The detailed DNS test and Advertising output were captured separately as supporting evidence.

### Procedure

```powershell
dcdiag /test:dns
dcdiag /test:advertising
```

### Evidence

![Detailed DCDIAG DNS test](../../Images/10-dcdiag-dns-test.png)

*Detailed DCDIAG DNS test*

## Step 11 – Confirm Advertising test

The Advertising test passed, confirming that the DC advertises itself as a domain controller in the tested conditions.

### Procedure

```powershell
dcdiag /test:advertising
```

### Evidence

![DCDIAG Advertising test](../../Images/11-dcdiag-advertising.png)

*DCDIAG Advertising test*

## Step 12 – Verify SYSVOL and NETLOGON

SYSVOL stores Group Policy and logon-script content. NETLOGON is a share used during domain logon. Confirm both shares exist and run the SYSVOL check.

### Procedure

```powershell
net share
dcdiag /test:sysvolcheck
```

### Evidence

![DFSR service and SYSVOL/NETLOGON shares](../../Images/19-dfsr-service-and-shares.png)

*DFSR service and SYSVOL/NETLOGON shares*

## Step 13 – Review SYSVOL replicated-folder state

The lab query returned replicated-folder state value 4. Interpret this together with DFSR service state, shares, DCDIAG and event logs rather than in isolation.

### Procedure

```powershell
Get-CimInstance -Namespace root\MicrosoftDFS -ClassName DfsrReplicatedFolderInfo | Format-Table ReplicationGroupName, ReplicatedFolderName, State
```

### Evidence

![SYSVOL replicated-folder state](../../Images/20-dfsr-replicated-folder-state.png)

*SYSVOL replicated-folder state*

## Step 14 – Run SYSVOL check

The dedicated SYSVOL check passed in the captured output.

### Procedure

```powershell
dcdiag /test:sysvolcheck
```

### Evidence

![DCDIAG SYSVOL check passed](../../Images/21-dcdiag-sysvolcheck.png)

*DCDIAG SYSVOL check passed*

## Step 15 – Record command typo correctly

A command was entered with the letters transposed (`dfsrdiag` rather than `dfsrdiag` is the intended tool name in the screenshot context). PowerShell returned CommandNotFoundException. A spelling error is not a server-side failure.

### Procedure

```text
dfsrdiag
```

### Evidence

![Command-not-found output caused by a mistyped command](../../Images/22-dfsrdiag-typo.png)

*Command-not-found output caused by a mistyped command*

## Verification notes

Warnings observed: DFSR Event IDs 2212, 6016 and 1202; Directory Service warning; NTDS ISAM Event 643; DNS Server Event 4013. These events should be correlated by timestamp and current service status. Do not claim they are resolved unless a subsequent verification confirms it.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
