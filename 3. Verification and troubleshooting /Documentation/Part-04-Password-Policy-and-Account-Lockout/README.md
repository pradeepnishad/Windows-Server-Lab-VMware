# Part 04 – Password Policy and Account Lockout

This practical reads the domain lockout policy, records the test account's baseline state, reproduces an account lockout and unlocks the user through ADUC.

## Step 1 – Read the domain lockout policy

The policy output showed threshold 3, duration 15 minutes and observation window 15 minutes. Threshold is the number of qualifying bad-password attempts before lockout; duration is the timed lockout period; observation window is the period used to evaluate bad-password attempts.

### Procedure

```powershell
Get-ADDefaultDomainPasswordPolicy | Format-List LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

### Evidence

![Domain account lockout policy values](../../Images/30-domain-password-lockout-policy.png)

*Domain account lockout policy values*

## Step 2 – Capture the account baseline

Query the user's bad password count, lockout state and last bad-password timestamp before reproducing the issue. The screenshot shows count 0 and LockedOut False.

### Procedure

```powershell
Get-ADUser anita.sharma -Properties badPwdCount, LockedOut, LastBadPasswordAttempt | Format-List Name, badPwdCount, LockedOut, LastBadPasswordAttempt
```

### Evidence

![Anita Sharma baseline account state](../../Images/31-account-state-before-lockout.png)

*Anita Sharma baseline account state*

## Step 3 – Reproduce the lockout on CLIENT01

Attempt authentication with an incorrect password until the configured threshold is reached. In this controlled lab, Windows displayed the account-locked message.

### Evidence

![CLIENT01 account locked message](../../Images/32-client-account-locked-screen.png)

*CLIENT01 account locked message*

## Step 4 – Confirm the lockout on the domain controller

Query the user again. The captured result shows badPwdCount 3 and LockedOut True.

### Procedure

```powershell
Get-ADUser anita.sharma -Properties badPwdCount, LockedOut, LastBadPasswordAttempt | Format-List Name, badPwdCount, LockedOut, LastBadPasswordAttempt
```

### Evidence

![PowerShell confirms account lockout](../../Images/33-account-state-locked.png)

*PowerShell confirms account lockout*

## Step 5 – Unlock the user in ADUC

Open the user's properties, select the Account tab, select Unlock account, apply the change and close the dialog.

### Evidence

![Unlock account option selected in ADUC](../../Images/34-unlock-account-option.png)

*Unlock account option selected in ADUC*

## Step 6 – Confirm the account is unlocked in ADUC

Reopen or review the Account tab. The Unlock account checkbox is no longer selected.

### Evidence

![Unlock account checkbox cleared](../../Images/35-account-unlocked-in-aduc.png)

*Unlock account checkbox cleared*

## Step 7 – Verify the final account state

Run the same Get-ADUser query. The captured output shows badPwdCount 0 and LockedOut False. LastBadPasswordAttempt remains populated as a historical timestamp.

### Procedure

```powershell
Get-ADUser anita.sharma -Properties badPwdCount, LockedOut, LastBadPasswordAttempt | Format-List Name, badPwdCount, LockedOut, LastBadPasswordAttempt
```

### Evidence

![PowerShell confirms account is unlocked](../../Images/36-account-state-after-unlock.png)

*PowerShell confirms account is unlocked*

## Verification notes

Perform lockout testing only with a test account in a lab or with explicit authorization. Avoid repeatedly testing a production user's account.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
