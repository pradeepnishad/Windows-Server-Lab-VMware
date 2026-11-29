# Part 02 – Domain Membership and Client Authentication

This practical verifies that `CLIENT01` is joined to `corp.lab`, authenticates as the intended domain user and maintains a healthy secure channel with `SERV-DC-01`.

## Step 1 – Sign in with the domain account

Sign in to CLIENT01 using the test domain identity. The captured session identifies the user as `CORP\anita.sharma`.

### Procedure

```powershell
whoami
```

### Evidence

![CLIENT01 signed in as CORP\anita.sharma](../../Images/23-client-domain-membership.png)

*CLIENT01 signed in as CORP\anita.sharma*

## Step 2 – Verify the workstation domain

Confirm the workstation reports the expected AD DNS domain. This validates the computer's reported domain membership.

### Procedure

```powershell
systeminfo | findstr /B /C:"Domain"
```

### Evidence

![systeminfo confirms corp.lab](../../Images/23-client-domain-membership.png)

*systeminfo confirms corp.lab*

## Step 3 – Identify the authenticating domain controller

The LOGONSERVER environment variable shows the domain controller used for the current logon session.

### Procedure

```powershell
echo %LOGONSERVER%
```

### Evidence

![LOGONSERVER points to SERV-DC-01](../../Images/23-client-domain-membership.png)

*LOGONSERVER points to SERV-DC-01*

## Step 4 – Validate the secure channel

Run this cmdlet in Windows PowerShell. A True result indicates the workstation secure channel is in good condition at the time of the test. It is not a substitute for checking DNS and DC health.

### Procedure

```powershell
Test-ComputerSecureChannel -Verbose
```

### Evidence

![Test-ComputerSecureChannel returns True](../../Images/23-client-domain-membership.png)

*Test-ComputerSecureChannel returns True*

## Verification notes

Shell note: `Test-ComputerSecureChannel` is a PowerShell cmdlet. If entered directly in Command Prompt, it will not be recognized. Open PowerShell and run it there.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
