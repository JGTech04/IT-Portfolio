# Project 003 - Active Directory and Domain Management

### Objective
Learn how to configure Active Directory, manage domain users and security groups, assign permissions, and troubleshoot common domain problems.

### Environment

- Operating Systems: Windows Server and Windows 11
- Virtualization: Microsoft Hyper-V
- Tools: Active Directory Users and Computers, Server Manager, Group Policy Management, PowerShell, Command Prompt

## Tasks Completed

### 1. Windows Server Configuration

Prepared a Windows Server virtual machine to function as a domain controller.

### Server Configuration

- Configured the server's network settings.
- Assigned a static IP address of `192.168.10.10`.
- Verified the network configuration.
- Used `hostname` to identify the computer name.
- Used `ipconfig /all` to inspect network settings, IP addresses, and DNS configuration.

### 2. Active Directory Installation

Installed Active Directory Domain Services (AD DS) and configured the server as a domain controller.

### Domain Controller Setup

- Used Server Manager to install the Active Directory Domain Services role.
- Promoted the server to a domain controller.
- Created the domain `corp.example.com`.
- Configured DNS during domain setup.
- Verified that the domain controller was configured.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 133848" src="https://github.com/user-attachments/assets/0b4ab8f2-41fe-4f58-ad60-fcf29a7e5440" />

### 3. Organizational Unit Management

Created Organizational Units (OUs) to organize domain users, computers, and security groups.

### OU Management

- Opened Active Directory Users and Computers.
- Created an Employees OU.
- Created a Computers OU.
- Created a Security Groups OU.
- Practiced organizing domain objects into the appropriate OUs.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 135506" src="https://github.com/user-attachments/assets/d190912c-5c35-40ff-99ba-10446330e63e" />

### 4. Domain User Account Management

Created and managed domain user accounts using Active Directory Users and Computers.

### User Account Management

- Created test domain user accounts.
- Modified user account information.
- Practiced enabling and disabling accounts.
- Reset domain user passwords.
- Reviewed account properties and settings.
- Verified user account status.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 140519" src="https://github.com/user-attachments/assets/17487c30-eb61-40b4-9891-3efa607f7c4e" />

### 5. Security Group Management

Created security groups to organize domain users and manage access permissions.

### Group Management

- Created security groups using Active Directory Users and Computers.
- Added and removed users from security groups.
- Practiced managing group membership.
- Organized security groups within the Security Groups OU.
- Reviewed group membership to understand how permissions are assigned.
- Used `Get-ADGroupMember -Identity "HR-Employees"` to identify current members in that specific group.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 140809" src="https://github.com/user-attachments/assets/6cf9d49f-c18d-473d-9cca-7108bbacf241" />

### 6. Domain Joining and Authentication

Connected a Windows 11 virtual machine to the Active Directory domain.

### Domain Configuration

- Configured the client computer to use the domain controller for DNS.
- Joined the Windows 11 computer to `corp.example.com`.
- Signed in using a domain user account.
- Verified domain authentication.
- Practiced identifying the domain account used to sign in.
- Verified that the client computer could communicate with the domain controller.
- Used `echo %USERDOMAIN%` to identify the user's domain.
- Used `nltest /dsgetdc:corp.example.com` to locate the domain controller.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 143558" src="https://github.com/user-attachments/assets/b1ffc5ce-622f-41a1-9619-87a017614e0b" />

### 7. Group Policy Management

Created and managed Group Policy Objects (GPOs) to control domain users and computers.

### Group Policy Configuration

- Opened Group Policy Management.
- Created Group Policy Objects.
- Linked policies to Organizational Units.
- Practiced configuring user and computer restrictions.
- Configured restrictions for domain users.
- Updated Group Policy settings.
- Verified policy configuration and application.
- Generated an HTML Group Policy report to review policy settings.
- Used `gpupdate /force` to update Group Policy settings.
- Used `gpresult /r` to inspect applied Group Policies.
- Used `gpresult /h gp-report.html` to generate a Group Policy report.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 145322" src="https://github.com/user-attachments/assets/da224f2c-8165-4e8c-8a49-7a9a5e681155" />

### 8. Password and Account Security

Practiced managing domain passwords and troubleshooting common account problems.

### Account Security Management

- Reviewed domain password requirements.
- Reset domain user passwords.
- Practiced unlocking locked domain accounts.
- Investigated disabled user accounts.
- Reviewed domain account policies.
- Practiced managing account security through Active Directory Users and Computers and Group Policy Management.
- Used `Unlock-ADAccount` to unlock a locked account.
- Used `Enable-ADAccount` to enable a disabled account.
- Used `net accounts /domain` to inspect domain password and account policies.

### 9. Shared Folder and Permission Management

Created a shared folder on the domain controller and configured access for members of a specific security group.

### Shared Folder Configuration

- Created a shared folder named `HR-Shared` on DC01.
- Enabled folder sharing so the folder could be accessed over the network.
- Added `CORP\HR-Employees` to the sharing permissions.
- Configured NTFS permissions to allow group members to read, modify, and create files.
- Practiced managing sharing permissions and NTFS permissions separately.
- Accessed the shared folder from the Windows 11 client using the domain account `CORP\amorgan`.
- Created a text file to verify that the account could access and modify the shared folder.
- Tested access using domain user credentials.
  <img width="1922" height="1184" alt="Screenshot 2026-12-25 152439" src="https://github.com/user-attachments/assets/298f03a0-a787-4056-911f-8b99a60f2b3b" />

### 10. Active Directory and Network Troubleshooting

Practiced using Windows tools and network commands to investigate common domain-related issues.

### Network and DNS Troubleshooting

- Checked connectivity between the Windows 11 client and the domain controller.
- Used `ping` to test network connectivity to DC01 and its IP address.
- Used `Resolve-DnsName` to investigate DNS resolution.
- Reviewed DNS configuration and domain records.
- Practiced identifying potential DNS, authentication, and Group Policy issues.
- Used Group Policy reports to review applied domain policies.
- Used `ping DC01` to test network connectivity to the domain controller.
- Used `nslookup corp.example.com` to test DNS resolution.
