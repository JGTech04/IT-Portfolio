# Project 003 - Active Directory and Domain Management

### Objective
Learn how to configure Active Directory, manage domain users and security groups, assign permissions, and troubleshoot common domain problems.

### Environment
- Operating System: Windows Server and Windows 11
- Virtualization: Hyper-V
- Tools: Active Directory Users and Computers, Server Manager, PowerShell, Command Prompt

## Tasks Completed

### 1. Windows Server Configuration
Prepared a Windows Server virtual machine to function as a domain controller.

- Configured the server's network settings.
- Assigned a static IP address.
- Verified the network configuration.
- Used command `hostname` to identify the computer name.
- Used command `ipconfig /all` to inspect network settings, IP addresses, and DNS configuration.

### 2. Active Directory Installation
Installed Active Directory Domain Services (AD DS) and configured the server as a domain controller.

- Installed the Active Directory Domain Services role.
- Promoted the server to a domain controller.
- Created the domain corp.example.com.
- Configured DNS during domain setup.

### Command Practice
- Used `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` to install Active Directory Domain Services.
- Used `Install-ADDSForest -DomainName "corp.example.com" -InstallDNS` to create a new Active Directory domain.
- Used `Get-ADDomain` to inspect domain information.

### 3. Organizational Unit Management
Created Organizational Units (OUs) to organize domain users, computers, and security groups.

- Created an Employees OU.
- Created a Computers OU.
- Created a Security Groups OU.
- Practiced organizing domain objects into the correct OUs.

### Command Practice
- Used `New-ADOrganizationalUnit` to create new Organizational Units.
- Used `Get-ADOrganizationalUnit -Filter *` to list existing Organizational Units.

### 4. Domain User Account Management
Created and managed domain user accounts using Active Directory Users and Computers.

- Created test user accounts.
- Modified user account information.
- Practiced enabling and disabling accounts.
- Reset user passwords.
- Verified user account status.

### Command Practice
- Used `New-ADUser` to create a new domain user account.
- Used `Get-ADUser -Filter *` to list domain user accounts.
- Used `Get-ADUser -Identity "LabUser"` to inspect a specific user account.
- Used `Disable-ADAccount` to disable a user account.
- Used `Enable-ADAccount` to enable a disabled account.

### 5. Security Group Management
Created security groups to organize domain users and manage access permissions.

- Created security groups.
- Added and removed users from groups.
- Practiced managing group membership.
- Verified user permissions through group membership.

### Command Practice
- Used `New-ADGroup` to create a security group.
- Used `Add-ADGroupMember` to add users to a security group.
- Used `Remove-ADGroupMember` to remove users from a security group.
- Used `Get-ADGroupMember` to inspect group membership.
- Used `Get-ADPrincipalGroupMembership` to check which groups a user belongs to.

### 6. Domain Joining and Authentication
Connected a Windows 11 virtual machine to the Active Directory domain.

- Configured the client computer to use the domain controller for DNS.
- Joined the computer to the domain.
- Signed in using a domain user account.
- Verified domain authentication.

### Command Practice
- Used `Add-Computer -DomainName "corp.example.com" -Credential (Get-Credential) -Restart` to join a computer to the domain.
- Used `whoami` to identify the currently signed-in user.
- Used `echo %USERDOMAIN%` to identify the user's domain.
- Used `nltest /dsgetdc:corp.example.com` to locate the domain controller.

### 7. Group Policy Management
Created and managed Group Policy Objects (GPOs) to control domain users and computers.

- Created Group Policy Objects.
- Linked policies to Organizational Units.
- Practiced configuring user and computer restrictions.
- Updated Group Policy settings.
- Verified that policies were applied correctly.

### Command Practice
- Used `New-GPO` to create a new Group Policy Object.
- Used `New-GPLink` to link a policy to an Organizational Unit.
- Used `gpupdate /force` to update Group Policy settings.
- Used `gpresult /r` to inspect applied Group Policies.
- Used `gpresult /h gp-report.html` to generate a Group Policy report.

### 8. Password and Account Security
Practiced managing domain passwords and troubleshooting common account problems.

- Reviewed domain password requirements.
- Reset domain user passwords.
- Practiced unlocking locked accounts.
- Investigated disabled user accounts.
- Reviewed domain account policies.

### Command Practice
- Used `Set-ADAccountPassword` to reset a domain user's password.
- Used `Unlock-ADAccount` to unlock a locked account.
- Used `Enable-ADAccount` to enable a disabled account.
- Used `net accounts /domain` to inspect domain password and account policies.

### 9. Shared Folder and Permission Management
Created shared folders and practiced controlling access for different domain users.

- Created shared folders.
- Configured folder sharing permissions.
- Practiced managing NTFS permissions.
- Assigned folder access through security groups.
- Tested access using different domain accounts.

### Command Practice
- Used `New-Item` to create a shared folder.
- Used `New-SmbShare` to share a folder over the network.
- Used `icacls` to inspect and manage NTFS permissions.

### 10. Active Directory and Network Troubleshooting
Practiced identifying and troubleshooting common domain-related problems.

- Checked connectivity between virtual machines.
- Investigated DNS resolution problems.
- Troubleshot domain login failures.
- Checked user account and group membership.
- Investigated Group Policy problems.
- Verified domain controller health.

### Command Practice
- Used `ping DC01` to test network connectivity to the domain controller.
- Used `ipconfig /all` to inspect network and DNS settings.
- Used `ipconfig /flushdns` to clear the DNS cache.
- Used `nslookup corp.example.com` to test DNS resolution.
- Used `dcdiag` to check domain controller health.

- PowerShell and Command Prompt
