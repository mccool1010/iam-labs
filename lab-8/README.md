# Lab 8 — Active Directory Domain Services (AD DS) Administration

## Overview

In this lab, I configured an on-premises Active Directory environment using Windows Server 2022 in Oracle VirtualBox. I practiced fundamental identity and access management (IAM) operations, including user provisioning, organizational unit management, security group membership, account deactivation and reactivation, password resets, and PowerShell-based verification.

The goal was to understand how Windows domain identities are centrally managed and how administrators perform common identity lifecycle operations.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard Evaluation |
| Server name | DC01 |
| Server IP address | 10.0.2.15 |
| Active Directory domain | corp.example.test |
| NetBIOS domain name | CORP |
| Server roles | Active Directory Domain Services (AD DS), DNS Server |
| Administration tools | Active Directory Users and Computers (ADUC), Windows PowerShell |

This lab was performed in an isolated virtual environment using fictional user accounts.

## 1. Windows Server and Network Configuration

I configured Windows Server 2022 in VirtualBox and assigned a static IP address to the virtual server.

The static IP configuration provides a consistent network address for the domain controller.

**Evidence**

![Windows Server configuration](screenshots/01-server-configuration.png)

![Static IP configuration](screenshots/02-static-ip-configuration.png)

![Static IP verification](screenshots/03-static-ip-verification.png)

## 2. Active Directory Domain Services Installation

Using Server Manager, I installed the Active Directory Domain Services role and prepared the server for domain controller promotion.

I then created a new Active Directory forest with the domain name:

`corp.example.test`

The domain's NetBIOS name was configured as `CORP`.

After reviewing the installation settings and prerequisite checks, I promoted the server to a domain controller.

**Evidence**

![AD DS installation confirmation](screenshots/04-adds-installation-confirmation.png)

![AD DS installation success](screenshots/05-adds-installation-success.png)

![New forest configuration](screenshots/06-new-forest-configuration.png)

![Domain controller options](screenshots/07-domain-controller-options.png)

![Review installation options](screenshots/08-review-options.png)

![Prerequisites check](screenshots/09-prerequisites-check.png)

## 3. Domain Controller Verification

After promotion and restart, I verified that the server was operating as a domain controller.

I also opened Active Directory Users and Computers (ADUC) to confirm that the new domain was accessible.

**Evidence**

![Domain controller verification](screenshots/10-domain-controller-verification.png)

![ADUC domain verification](screenshots/11-domain-controller-aduc-verification.png)

## 4. Organizational Unit Creation

I created an Organizational Unit (OU) named:

`Lab-Users`

The OU was created under `corp.example.test`, with protection against accidental deletion enabled.

An OU provides a logical container for organizing Active Directory objects and can be used to scope administration and Group Policy.

**Evidence**

![Lab-Users organizational unit](screenshots/12-lab-users-ou.png)

## 5. Active Directory User Provisioning

Inside `Lab-Users`, I created two test user accounts:

| Display name | SAM Account Name | Domain |
|---|---|---|
| Alice Johnson | alice.johnson | corp.example.test |
| Bob Smith | bob.smith | corp.example.test |

The accounts were created using Active Directory Users and Computers.

This exercise demonstrated basic user provisioning and the difference between a user's display name and their logon account name.

**Evidence**

![Active Directory users](screenshots/13-ad-users-created.png)

## 6. Security Group Creation and Membership

I created a Global Security group named:

`Lab-Employees`

I added Alice Johnson and Bob Smith to the group.

Security groups allow administrators to manage access through group membership instead of assigning permissions separately to every user.

**Evidence**

![Security group creation](screenshots/14-ad-security-group-created.png)

![Security group membership](screenshots/15-ad-group-membership.png)

### PowerShell Membership Verification

I verified group membership using:

```powershell
Get-ADGroupMember -Identity "Lab-Employees" |
    Select-Object Name, SamAccountName, objectClass
```

The output confirmed that both Alice and Bob were members of the security group.

![PowerShell group membership verification](screenshots/16-ad-group-membership-powershell.png)

## 7. User Account Deactivation and Reactivation

I practiced account lifecycle administration by temporarily disabling Bob Smith's account.

### Disable account

```powershell
Disable-ADAccount -Identity "bob.smith"
```

I verified the account state using:

```powershell
Get-ADUser -Identity "bob.smith" -Properties Enabled |
    Select-Object Name, SamAccountName, Enabled
```

The result showed:

`Enabled = False`

![Disabled account verification](screenshots/17-ad-user-disabled-verification.png)

### Re-enable account

```powershell
Enable-ADAccount -Identity "bob.smith"
```

I ran the verification command again and confirmed:

`Enabled = True`

![Enabled account verification](screenshots/18-ad-user-enabled-verification.png)

This exercise demonstrated how an IAM administrator can disable an account without deleting its identity record or group memberships.

## 8. Administrative Password Reset

I performed an administrative password reset for Alice Johnson using PowerShell.

```powershell
Set-ADAccountPassword -Identity "alice.johnson" -Reset -NewPassword (Read-Host "Enter new password" -AsSecureString)
```

The `Read-Host` command accepted password input, while `-AsSecureString` prevented the password from being displayed in plain text during entry.

The initial password attempts were rejected because they did not satisfy the domain's password requirements. A subsequent password was accepted.

I verified the password reset using:

```powershell
Get-ADUser -Identity "alice.johnson" -Properties PasswordLastSet |
    Select-Object Name, SamAccountName, PasswordLastSet
```

The `PasswordLastSet` attribute provided evidence of the updated password timestamp.

No actual passwords are included in this repository.

**Evidence**

![Password reset verification](screenshots/19-ad-password-reset-verification.png)

## 9. Domain Password Policy Inspection

I inspected the Active Directory domain password policy using:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The observed settings were:

| Policy setting | Value |
|---|---|
| ComplexityEnabled | True |
| MinPasswordLength | 7 |
| PasswordHistoryCount | 24 |
| MaxPasswordAge | 42 days |
| MinPasswordAge | 1 day |
| LockoutThreshold | 0 |
| ReversibleEncryptionEnabled | False |

The domain required password complexity and maintained a password history.

The lockout threshold of `0` indicated that automatic account lockout was disabled in this lab configuration.

No password policy settings were modified during this exercise.

**Evidence**

![Domain password policy](screenshots/20-ad-domain-password-policy.png)

## 10. Final Active Directory Verification

### Verify user accounts

I queried the users in the `Lab-Users` OU:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Lab-Users,DC=corp,DC=example,DC=test" |
    Select-Object Name, SamAccountName, Enabled
```

Both accounts were returned with `Enabled = True`.

![Final user verification](screenshots/21-ad-users-powershell-verification.png)

### Verify group membership

I performed a final check using:

```powershell
Get-ADGroupMember -Identity "Lab-Employees" |
    Select-Object Name, SamAccountName, objectClass
```

The output confirmed that Alice Johnson and Bob Smith remained members of `Lab-Employees`.

![Final group membership verification](screenshots/22-ad-final-group-membership-verification.png)

## 11. Challenges and Troubleshooting

### Password complexity rejection

During the administrative password reset, Active Directory rejected two password attempts with a domain password policy error.

I resolved the issue by using a password that avoided the user's name and satisfied the configured complexity requirements.

I also inspected the domain password policy to understand its settings.

### Unexpected virtual machine shutdown

During the lab, I accidentally powered off the VirtualBox machine instead of performing a normal Windows shutdown.

After restarting the VM, I reopened Active Directory Users and Computers and verified that the domain, OU, user accounts, and security group were still accessible.

I subsequently used the normal Windows Server shutdown procedure.

## 12. Key Learnings

Through this lab, I gained practical experience with:

- Installing and configuring Windows Server Active Directory Domain Services.
- Creating a new Active Directory forest and domain controller.
- Understanding domains, organizational units, user objects, and security groups.
- Provisioning and managing Active Directory users.
- Managing security group membership.
- Using PowerShell for identity administration.
- Disabling and re-enabling user accounts.
- Performing administrative password resets.
- Inspecting domain password policies.
- Verifying identity objects and account states through PowerShell.

## Conclusion

This lab provided hands-on experience with foundational on-premises IAM administration using Microsoft Active Directory.

It helped me understand how organizations centrally manage employee identities, organize directory objects, maintain group memberships, and perform account lifecycle operations.

The environment was built and tested locally in Oracle VirtualBox, with screenshots documenting the configuration and verification steps.