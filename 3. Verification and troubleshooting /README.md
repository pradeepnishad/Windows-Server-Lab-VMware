# Windows Server L2 Lab

A structured Windows Server lab portfolio built in VMware Workstation. The project keeps all captured evidence in one shared `Images` folder and separates each practical's step-by-step documentation under `Documentation`.

## Lab environment

| Component | Value |
|---|---|
| Domain | `corp.lab` |
| Domain Controller | `SERV-DC-01` |
| DC IP | `192.168.50.10` |
| Workstation | `CLIENT01` |
| Test user | `CORP\\anita.sharma` |
| HR security group | `GG_HR_Users` |

## Folder structure

```text
Windows_Server_L2_Lab/
├── README.md
├── Images/
│   ├── 01-server-manager-dashboard.png
│   ├── 02-service-ad-ds.png
│   └── ...
└── Documentation/
    ├── Part-01-Domain-Controller-Health/
    │   └── README.md
    ├── Part-02-Domain-Join-and-Client-Authentication/
    │   └── README.md
    ├── Part-03-OU-User-and-Group-Management/
    │   └── README.md
    ├── Part-04-Password-Policy-and-Account-Lockout/
    │   └── README.md
    ├── Part-05-Failed-Login-and-Lockout-Investigation/
    │   └── README.md
    └── Part-06-Domain-Join-Troubleshooting/
        └── README.md
```

## Practicals

1. [Part 01 – Domain Controller Health](Documentation/Part-01-Domain-Controller-Health/README.md)
2. [Part 02 – Domain Join and Client Authentication](Documentation/Part-02-Domain-Join-and-Client-Authentication/README.md)
3. [Part 03 – OU, User and Group Management](Documentation/Part-03-OU-User-and-Group-Management/README.md)
4. [Part 04 – Password Policy and Account Lockout](Documentation/Part-04-Password-Policy-and-Account-Lockout/README.md)
5. [Part 05 – Failed Login Investigation](Documentation/Part-05-Failed-Login-and-Lockout-Investigation/README.md)
6. [Part 06 – Domain Join Troubleshooting](Documentation/Part-06-Domain-Join-Troubleshooting/README.md)

## Evidence convention

Each practical README explains the purpose and procedure first, then embeds the relevant screenshot directly after the step it proves. Images are stored once in the root `Images` directory and referenced relatively, avoiding duplicate screenshot files.

## Evidence and accuracy

Screenshots are evidence of the results captured in this lab. Where a diagnostic run was discussed or marked complete but no screenshot exists, the documentation identifies it as a runbook or evidence gap instead of inventing a result.
