# Part 05 – Failed Login and Account Lockout Investigation

This practical uses Windows Security auditing to investigate the lockout of `CORP\anita.sharma`. The captured evidence is Event ID 4740, which identifies CLIENT01 as the caller computer.

## Step 1 – Open the Security log

On SERV-DC-01, open Event Viewer (`eventvwr.msc`) and navigate to Windows Logs → Security. Use Filter Current Log to narrow the search.

### Evidence

![Security log filtered to account lockout event](../../Images/37-security-event-4740.png)

*Security log filtered to account lockout event*

## Step 2 – Filter relevant authentication event IDs

Search for 4625, 4740, 4771 and 4776. These represent failed logon, account lockout, Kerberos pre-authentication failure and NTLM credential validation respectively. The available screenshot proves the 4740 event; it does not prove a matching 4625 event was found.

### Procedure

```text
Event Viewer → Windows Logs → Security → Filter Current Log → Event IDs: 4625, 4740, 4771, 4776
```

### Evidence

![Filtered Security log showing Event ID 4740](../../Images/37-security-event-4740.png)

*Filtered Security log showing Event ID 4740*

## Step 3 – Read Event ID 4740 details

The event states that a user account was locked out. The affected account is `CORP\anita.sharma`, and the Caller Computer Name is `CLIENT01`. This points to the workstation to investigate, but does not identify the exact application or process that supplied the bad password.

### Evidence

![Event ID 4740 details identify Anita Sharma and CLIENT01](../../Images/37-security-event-4740.png)

*Event ID 4740 details identify Anita Sharma and CLIENT01*

## Step 4 – Plan caller-computer investigation

On CLIENT01, check Windows services configured with the user's credentials, scheduled tasks, persistent mapped drives, saved credentials and applications that may still use an old password. Identify the source before changing credentials or services.

## Verification notes

Evidence limitation: a separate matching Event ID 4625 was not captured. Do not claim a 4625-to-4740 correlation. Event ID 4740 provides the caller computer name, not necessarily the exact process responsible.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
