# Part 2 – ADUC, Organizational Units, users, and groups

## Objective
Use Active Directory Users and Computers (ADUC) to create a manageable OU structure, create sample department users, create security groups, and assign users to the appropriate groups.

## OU structure shown in the lab
The screenshots show this structure beneath `corp.lab`:

```text
corp.lab
└── Company
    ├── Finance
    ├── HR
    ├── IT
    ├── Operations
    ├── Security-Groups
    ├── Servers
    └── Workstations
```

## GUI procedure
1. Open **Server Manager** → **Tools** → **Active Directory Users and Computers**.
2. Expand `corp.lab`. Right-click the domain → **New** → **Organizational Unit**.
3. Create the `Company` OU and the department / resource OUs listed above.
4. Right-click the relevant department OU → **New** → **User**.
5. Create the sample users shown in the screenshots: Priya Patel in Finance, Anita Sharma in HR, and Rahul Verma in IT. Set an initial password according to the lab password policy.
6. In `Company\Security-Groups`, create the security groups shown: `GG_Finance_Users`, `GG_HR_Users`, and `GG_IT_Users`.
7. Open each group’s Properties → **Members** → **Add**, select the corresponding department user, and apply the change.

## Why use OUs and security groups?
- OUs organize directory objects and provide a scope for Group Policy and delegated administration.
- Security groups assign access permissions to users based on role or department.
- Keep user accounts in department OUs and groups in a dedicated group OU for easier administration.

## Screenshots
![ADUC displays the corp.lab domain and Company OU hierarchy.](../Images/04-aduc-domain-and-organizational-unit-structure.png)

*ADUC displays the corp.lab domain and Company OU hierarchy.*
![Active Directory Sites and Services is open alongside ADUC; Priya Patel is shown in Finance.](../Images/05-ad-sites-and-services-and-finance-user.png)

*Active Directory Sites and Services is open alongside ADUC; Priya Patel is shown in Finance.*
![Anita Sharma is shown in the HR OU.](../Images/06-hr-user-created.png)

*Anita Sharma is shown in the HR OU.*
![Rahul Verma is shown in the IT OU.](../Images/07-it-user-created.png)

*Rahul Verma is shown in the IT OU.*
![Three department security groups are visible in Security-Groups.](../Images/08-security-groups-created.png)

*Three department security groups are visible in Security-Groups.*
![GG_Finance_Users contains Priya Patel.](../Images/09-finance-group-membership.png)

*GG_Finance_Users contains Priya Patel.*
![GG_HR_Users contains Anita Sharma.](../Images/10-hr-group-membership.png)

*GG_HR_Users contains Anita Sharma.*
![GG_IT_Users contains Rahul Verma.](../Images/11-it-group-membership.png)

*GG_IT_Users contains Rahul Verma.*
