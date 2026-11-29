# Part 03 – Organizational Units, Users and Security Groups

This practical reviews the departmental OU structure, the Anita Sharma user account and the `GG_HR_Users` security group. It also verifies that the user's current logon token contains the group.

## Step 1 – Review the Company OU structure

Open Active Directory Users and Computers (ADUC), expand `corp.lab` and inspect the Company OU and its departmental sub-OUs. The captured view shows Anita Sharma in the HR OU.

### Evidence

![ADUC Company OU structure and Anita Sharma in HR](../../Images/24-aduc-company-ou-user.png)

*ADUC Company OU structure and Anita Sharma in HR*

## Step 2 – Inspect the user account

Open Anita Sharma's properties and verify the logon name and UPN suffix. The captured account uses `anita.sharma` with `@corp.lab`.

### Evidence

![Anita Sharma account properties](../../Images/25-anita-user-account-properties.png)

*Anita Sharma account properties*

## Step 3 – Inspect group scope and type

Open `GG_HR_Users` properties. The group is configured as Global scope and Security type. Global groups commonly collect users with a similar job function for permission assignment.

### Evidence

![GG_HR_Users Global Security group properties](../../Images/27-global-security-group-properties.png)

*GG_HR_Users Global Security group properties*

## Step 4 – Verify user membership

In Anita Sharma's Member Of tab, verify membership in `Domain Users` and `GG_HR_Users`.

### Evidence

![Anita Sharma Member Of tab](../../Images/26-anita-member-of.png)

*Anita Sharma Member Of tab*

## Step 5 – Verify the group Members list

Open the group's Members tab and confirm Anita Sharma appears in the membership list.

### Evidence

![GG_HR_Users member list](../../Images/29-hr-group-members.png)

*GG_HR_Users member list*

## Step 6 – Verify the current logon token

On CLIENT01, run `whoami /groups`. The output includes `CORP\GG_HR_Users`, confirming that the group is represented in the current user's access token.

### Procedure

```powershell
whoami /groups
```

### Evidence

![whoami /groups includes CORP\GG_HR_Users](../../Images/28-whoami-groups.png)

*whoami /groups includes CORP\GG_HR_Users*

## Verification notes

Group membership changes made after a user signs in may not appear in the existing token. Sign out and sign in again before concluding that a membership change did not apply.

## Outcome

Record the observed result, timestamp and any remaining warning before closing this practical.
