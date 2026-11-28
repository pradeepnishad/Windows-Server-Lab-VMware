# Part 4 – Computer objects and OU placement

## Objective
Create / identify computer accounts in ADUC and place server and workstation computer objects in the appropriate OUs before joining the machines to the domain.

## GUI procedure
1. Open ADUC and expand `corp.lab` → `Company`.
2. Select `Servers` for server computer accounts and `Workstations` for client computer accounts.
3. If pre-staging an account, right-click the target OU → **New** → **Computer**, enter the computer name, and complete the wizard.
4. After a machine joins the domain, verify its computer account appears in the intended OU. If it was created in the default Computers container, move it to the appropriate OU.

## Objects used in this lab
- `SERV-FS-01` → `Company\Servers`
- `CLIENT01` → `Company\Workstations`

Pre-staging computer objects is optional. The important operational check is that the joined machine has a matching computer account and is located in the intended OU.

## Screenshots
![ADUC shows CLIENT01 and SERV-FS-01 computer objects.](../Images/17-computer-objects-in-active-directory.png)

*ADUC shows CLIENT01 and SERV-FS-01 computer objects.*
![SERV-FS-01 computer object is displayed in the Servers OU.](../Images/18-serv-fs-01-computer-object-in-servers-ou.png)

*SERV-FS-01 computer object is displayed in the Servers OU.*
![CLIENT01 computer object is displayed in the Workstations OU.](../Images/19-client01-computer-object-in-workstations-ou.png)

*CLIENT01 computer object is displayed in the Workstations OU.*
