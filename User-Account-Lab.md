# Project 002 - Windows User Account Management

### Objective
Learn how to create Windows user accounts,
manage permissions, and troubleshoot account problems.

### Environment
- Operating System: Windows 11
- Virtual Machine: Microsoft Hyper-V
- Tools: Local Users and Groups, Command Prompt, Powershell

## Tasks Completed

### 1. Virtual Machine Setup
Created a Windows 11 virtual machine using
Microsoft Hyper-V to practice IT support tasks
in a separate environment.

### Virtual Machine Configuration
- Created a Generation 2 virtual machine.
- Assigned 4 GB of startup memory and set a 64 GB virtual hard drive.
- Created a private virtual switch.
- Installed Windows 11 and completed the initial setup.

### 2. User Account Creation
Created two local Windows accounts to practice
managing different types of users.

### Account Management
- Created LabAdmin as the administrator account to give permissions.
- Created LabUser as the standard user account.
- Opened Local Users and Groups using `lusrmgr.msc`.
- Used the Users folder to create and manage accounts.
- Reviewed each account's properties and settings.

### 3. Account Permissions
Compared administrator and standard user
permissions to understand what each account
can do in Windows.

### Permission Troubleshooting
- Used `net user LabAdmin` to inspect the admin account.
- Used `net user LabUser` to inspect the standard account.
- Used `whoami /groups` to view security group membership.
- Learned how to recognize administrator membership
  and deny-only group entries.
<img width="1922" height="1184" alt="Screenshot 2026-12-24 121614" src="https://github.com/user-attachments/assets/74b1eece-c95d-4dfe-b821-161889379ca7" />

### 4. Account Commands
Practiced using Command Prompt to inspect
local Windows accounts and their permissions.

### Command Practice
- Used `whoami` to identify the currently signed-in user.
- Used `net user` to list all local Windows accounts.
- Used `net user LabUser` to inspect LabUser's account information and group memberships.
- Used `whoami /groups` to inspect the current user's security group memberships.
  
### 5. Administrator Permissions
Learned how Windows handles administrator
approval when a standard user attempts
to perform a protected action.

### Permission Troubleshooting
- Reviewed what happens when LabUser attempts
  an action that requires administrator access.
- Checked how User Account Control (UAC)
  requests administrator approval.
- Checked how an authorized administrator
  can approve a task without making LabUser
  a permanent administrator.
  <img width="1922" height="1184" alt="Screenshot 2026-12-24 124140" src="https://github.com/user-attachments/assets/65a175de-4441-4c8c-9770-bf1371042932" />


