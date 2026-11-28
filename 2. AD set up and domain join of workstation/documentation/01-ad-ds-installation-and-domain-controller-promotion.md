# Part 1 – AD DS installation and Domain Controller promotion

## Objective
Install the Active Directory Domain Services role on `SERV-DC-01`, promote the server to the first Domain Controller in a new forest, and confirm that the promotion completed.

## Lab decisions
- Domain / forest DNS name: `corp.lab`
- Domain Controller hostname used in the completed lab: `SERV-DC-01`
- Domain Controller IPv4 address: `192.168.50.10` (as confirmed in later connectivity screenshots)
- DNS is installed with AD DS on the first Domain Controller.

## GUI procedure
1. Open **Server Manager** → **Add Roles and Features**.
2. Select role-based installation and choose `SERV-DC-01`.
3. Select **Active Directory Domain Services** and accept required management tools.
4. Complete the role installation.
5. In Server Manager, select the notification flag and choose **Promote this server to a domain controller**.
6. Select **Add a new forest** and enter `corp.lab` as the root domain name.
7. Review Domain Controller Options, DNS options, paths, and prerequisites. Set a strong Directory Services Restore Mode (DSRM) password.
8. Run the prerequisite check and select **Install** when it passes. The server restarts after promotion.

## Important observations
- The first prerequisite check failed because the local Administrator password was blank. A strong password was set before rerunning the check.
- The DNS delegation warning is expected for a new internal forest when no authoritative parent DNS zone exists in the lab. It does not prevent creation of the new forest.
- Promotion completed successfully and the machine restarted.

## Screenshots
![Prerequisite check reports that the local Administrator password is blank.](../Images/01-ad-ds-prerequisite-password-warning.png)

*Prerequisite check reports that the local Administrator password is blank.*
![Prerequisite check passes; DNS delegation warning is displayed for the new forest.](../Images/02-ad-ds-prerequisite-check-dns-delegation-warning.png)

*Prerequisite check passes; DNS delegation warning is displayed for the new forest.*
![AD DS Configuration Wizard confirms that the server was successfully configured as a Domain Controller.](../Images/03-domain-controller-promotion-success.png)

*AD DS Configuration Wizard confirms that the server was successfully configured as a Domain Controller.*
