# Project 002 - Windows User Account Management

### Objective
Learn how to create Windows user accounts,
manage permissions, and troubleshoot account problems.

### Environment
- Operating System: Windows 11
- Virtual Machine: Hyper-V
- Tools: Local Users and Groups, Command Prompt

## Tasks Completed

### 1. Virtual Machine Setup
Created a Windows 11 virtual machine using Hyper-V.

### Virtual Machine Configuration
- Created a Generation 2 virtual machine.
- Set memory to 4 GB.
- Created a 64 GB virtual hard drive.
- Created an isolated private network.
- Installed Windows 11 in the virtual machine.

### 2. User Account Creation
Created a local Windows account named LabUser.

### Account Management
- Used `lusrmgr.msc` to create a new user.
- Checked account information and settings.

### 3. Account Permissions
Learned the difference between standard users
and administrator accounts.

### Permission Troubleshooting
- Used `net user LabUser` to check account details.
- Used `whoami /groups` to check group membership.
- Confirmed LabUser had standard user permissions.

### 4. Account Commands
Used Command Prompt to inspect Windows accounts.

### Command Practice
- `whoami` to check the current user.
- `net user` to list local accounts.
- `net user LabUser` to check account information.
- `whoami /groups` to check user permissions.

### 5. Administrator Permissions
Learned how Windows handles administrator access.

### Permission Troubleshooting
- Tested what happens when a standard user
  attempts a protected action.
- Learned how Windows requests administrator approval.
- Learned why standard users should not have
  unnecessary administrator permissions.
