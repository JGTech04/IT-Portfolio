# Project 002 - Windows User Account Management

### Objective
Learn how to create and manage local Windows
accounts, understand permissions, and troubleshoot
basic account problems.

### Environment
- Operating System: Windows 11
- Virtualization: Microsoft Hyper-V
- Virtual Machine: IT-LAB-WIN11
- Tools: Local Users and Groups, Command Prompt, Powershell

## Tasks Completed

### 1. Virtual Machine Setup
Created a Windows 11 virtual machine using
Microsoft Hyper-V.

Configured an isolated virtual network to
practice IT tasks without affecting my
main computer or network.

### 2. User Account Creation
Created a local Windows account named LabUser.

### 3. Account Permissions
Learned the difference between standard users
and administrator accounts.

### 4. Command Prompt
Practiced:
- whoami
- net user
- net user LabUser
- whoami /groups

### 5. Group Memberships
Checked the groups assigned to LabUser.

Confirmed that LabUser belongs to the
BUILTIN\Users group and does not have
enabled administrator membership.

### 6. Administrator Permissions
Learned how Windows requests administrator
credentials when a standard user tries to
perform certain protected actions.

### 7. Software Installation
Learned how an authorized administrator can
approve an application installation without
making the employee a permanent administrator.

### 8. Least Privilege
Learned that employees should only have the
permissions they need to do their jobs.

## What I Learned
I learned how to create Windows accounts,
check group memberships, and understand
the difference between standard users
and administrators.

I also learned how to use Hyper-V to create
an isolated Windows environment for practicing
IT support tasks safely.

## Problems Encountered
Had trouble understanding the output of
whoami /groups and identifying administrator
group membership.

## Solutions
Used net user LabUser to check the account's
local group memberships.

Learned how to identify BUILTIN\Users and
understand the difference between enabled
administrator membership and deny-only entries.

## Verification
Confirmed that LabUser was created successfully,
could sign in, and had standard user permissions.

Confirmed that the virtual machine could run
independently from my main Windows environment.
