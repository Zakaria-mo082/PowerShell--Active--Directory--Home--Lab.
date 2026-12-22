# PowerShell--Active--Directory--Home--Lab.

I built this lab to practice common help desk tasks: creating users, managing groups, setting folder permissions and removing access. It runs on Windows Server 2025 in VirtualBox.

## Setup
- One server, `DC01`, handling AD DS, DNS and file sharing
- Domain: `corp.local`
- OUs: `CorpUsers`, `CorpGroups`, `ServiceAccounts`
- Share: `\\DC01\Departments`, with folders for Finance, IT, Operations and Sales

| User | Name | Group |
|---|---|---|
| `arivera` | Alex Rivera | `GRP-IT-Admins` |
| `mpatel` | Maya Patel | `GRP-Sales` |
| `jchen` | Jordan Chen | `GRP-Operations` |
| `shassan` | Samira Hassan | `GRP-Finance` |

## Permissions
I turned off inheritance on each department folder. IT admins and SYSTEM get Full Control, and the department's group gets Modify. Access-Based Enumeration is enabled on the share.

## Removing access
`Revoke-DeptAccess.ps1` removes a user from a department group, deletes any permissions set directly for them on that folder, and logs the result to `access-audit.log`.

```powershell
# Give temporary access
Add-ADGroupMember -Identity "GRP-Sales" -Members "jchen"

# Remove it
& C:\Shares\Revoke-DeptAccess.ps1 -SamAccountName "jchen" -Department "Sales" -GroupName "GRP-Sales"

# Check the result
Get-ADPrincipalGroupMembership -Identity "jchen" | Select-Object Name
Get-Content "C:\Shares\access-audit.log" -Tail 5
```
I also checked Event Viewer for Security event 4729, which records a member being removed from a global group.

## What I learned
- **Removing access takes more than one step.** A user can have access through a group or directly on a folder, and an existing sign-in can keep it until they log off. I also learned to check Event ID 4729 to confirm a group removal.
- **Logging matters.** My script records each removal with a time, user and group, so I can show what changed and when.
