# Part 3 – User account administration

## Objective
Practice common L1/L2 user-account tasks in ADUC: reset a password, unlock an account, and disable / re-enable an account.

## Password reset – GUI
1. In ADUC, locate the user in the correct OU.
2. Right-click the user and select **Reset Password**.
3. Enter and confirm a compliant temporary password.
4. Select **User must change password at next logon** when appropriate.
5. If the account is locked, use the unlock option in the dialog if available.

## Unlock an account
Open the user’s **Properties** → **Account** tab. Select **Unlock account** (when the account is locked) and apply the change. A password reset and account unlock are separate administrative actions.

## Disable and enable a user
Right-click the user and choose **Disable Account**. To restore access, right-click the disabled user and choose **Enable Account**. Disabling prevents the account from authenticating; it does not delete the user or remove group memberships.

## Group Policy update
The lab ran `gpupdate /force` and received successful computer and user policy update messages. This requests an immediate refresh of applicable Group Policy settings; it does not prove that every policy setting is correctly configured.

## Screenshots
![Reset Password dialog for Anita Sharma, with the next-logon password change option selected.](../Images/12-domain-user-password-reset.png)

*Reset Password dialog for Anita Sharma, with the next-logon password change option selected.*
![The gpupdate /force command reports successful computer and user policy updates.](../Images/13-group-policy-update-command.png)

*The gpupdate /force command reports successful computer and user policy updates.*
![User account properties show the Account tab and unlock-account option.](../Images/14-user-account-unlock-options.png)

*User account properties show the Account tab and unlock-account option.*
![ADUC confirms that Anita Sharma has been disabled.](../Images/15-user-account-disabled.png)

*ADUC confirms that Anita Sharma has been disabled.*
![ADUC confirms that Anita Sharma has been enabled again.](../Images/16-user-account-enabled.png)

*ADUC confirms that Anita Sharma has been enabled again.*
