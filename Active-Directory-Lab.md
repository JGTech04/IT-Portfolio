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
- Used command `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` to install Active Directory Domain Services.
- Used command `Install-ADDSForest -DomainName "corp.example.com" -InstallDNS` to create a new Active Directory domain.
- Used command `Get-ADDomain` to inspect domain information.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 133848" src="https://github.com/user-attachments/assets/0b4ab8f2-41fe-4f58-ad60-fcf29a7e5440" />

### 3. Organizational Unit Management
Created Organizational Units (OUs) to organize domain users, computers, and security groups.

- Created an Employees OU.
- Created a Computers OU.
- Created a Security Groups OU.
- Practiced organizing domain objects into the correct OUs.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 135506" src="https://github.com/user-attachments/assets/d190912c-5c35-40ff-99ba-10446330e63e" />

### 4. Domain User Account Management
Created and managed domain user accounts using Active Directory Users and Computers.

- Created test user accounts.
- Modified user account information.
- Practiced enabling and disabling accounts.
- Reset user passwords.
- Verified user account status.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 140519" src="https://github.com/user-attachments/assets/17487c30-eb61-40b4-9891-3efa607f7c4e" />

### 5. Security Group Management
Created security groups to organize domain users and manage access permissions.

- Created security groups.
- Added and removed users from groups.
- Practiced managing group membership.
- Verified user permissions through group membership.
- Used Command `Get-ADGroupMember -Identity "HR-Employees"` to identify current members in that specific group.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 140809" src="https://github.com/user-attachments/assets/6cf9d49f-c18d-473d-9cca-7108bbacf241" />

### 6. Domain Joining and Authentication
Connected a Windows 11 virtual machine to the Active Directory domain.

- Configured the client computer to use the domain controller for DNS.
- Joined the computer to the domain.
- Signed in using a domain user account.
- Verified domain authentication.
- Used command `echo %USERDOMAIN%` to identify the user's domain.
- Used command `nltest /dsgetdc:corp.example.com` to locate the domain controller.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 143558" src="https://github.com/user-attachments/assets/b1ffc5ce-622f-41a1-9619-87a017614e0b" />

### 7. Group Policy Management
Created and managed Group Policy Objects (GPOs) to control domain users and computers.

- Created Group Policy Objects.
- Linked policies to Organizational Units.
- Practiced configuring user and computer restrictions.
- Updated Group Policy settings.
- Verified that policies were applied correctly.
- Used command `gpupdate /force` to update Group Policy settings.
- Used command `gpresult /r` to inspect applied Group Policies.
- Used command `gpresult /h gp-report.html` to generate a Group Policy report.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 145322" src="https://github.com/user-attachments/assets/da224f2c-8165-4e8c-8a49-7a9a5e681155" />

### 8. Password and Account Security
Practiced managing domain passwords and troubleshooting common account problems.

- Reviewed domain password requirements.
- Reset domain user passwords.
- Practiced unlocking locked accounts.
- Investigated disabled user accounts.
- Reviewed domain account policies.
- Used command `Unlock-ADAccount` to unlock a locked account.
- Used command `Enable-ADAccount` to enable a disabled account.
- Used command `net accounts /domain` to inspect domain password and account policies.

### 9. Shared Folder and Permission Management
Created shared folders and practiced controlling access for different domain users uisng network.

- Created shared folders that can be seen and edited by certain individuals in the same group.
- Configured folder sharing permissions.
- Practiced managing NTFS permissions.
- Assigned folder access through security groups.
- Tested access using different domain accounts on the network.
- Used `icacls` to inspect and manage NTFS permissions.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 152439" src="https://github.com/user-attachments/assets/298f03a0-a787-4056-911f-8b99a60f2b3b" />

### 10. Active Directory and Network Troubleshooting
Practiced identifying and troubleshooting common domain-related problems.

- Checked connectivity between virtual machines.
- Investigated DNS resolution problems.
- Troubleshot domain login failures.
- Checked user account and group membership.
- Investigated Group Policy problems.
- Verified domain controller health.
- Used `ping DC01` to test network connectivity to the domain controller.
- Used `nslookup corp.example.com` to test DNS resolution.
