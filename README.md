# Microsoft 365 Onboarding and Offboarding Automation

PowerShell scripts that onboard or offboard a Microsoft 365 user in one command
using Microsoft Graph. Built in a home lab on a Microsoft 365 Business Premium
trial tenant to practice M365 administration and automation.

## What it does

**Onboard-User.ps1** creates the Entra ID account, assigns a license, adds the
user to security groups and a Teams team, and logs every step.

**Offboard-User.ps1** blocks sign-in, revokes open sessions, records the user's
groups and licenses, removes them, and can delete the account.

## Demo

![Preview with -WhatIf](docs/screenshots/whatif.png)
![Onboarding run](docs/screenshots/onboard.png)
![Audit log in Entra](docs/screenshots/audit-log.png)

## How to run

1. Install PowerShell 7 and the Microsoft Graph submodules the scripts use:

   ```powershell
   Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Users, Microsoft.Graph.Users.Actions, Microsoft.Graph.Groups, Microsoft.Graph.Identity.DirectoryManagement -Scope CurrentUser
   ```

   This installs only the five submodules the scripts need instead of the full
   `Microsoft.Graph` module, which includes dozens of submodules and takes much
   longer to install.

2. Preview first:

   ```powershell
   ./scripts/Onboard-User.ps1 -FirstName Ana -LastName Rivera -Groups 'Lab-Sales' -WhatIf
   ```

3. Run without `-WhatIf` to make the changes.

4. To offboard, preview the same way, then run without `-WhatIf`. Add
   `-DeleteUser` to also delete the account (it can be restored for 30 days).

   ```powershell
   ./scripts/Offboard-User.ps1 -UserPrincipalName 'ana.rivera@<your-domain>.onmicrosoft.com' -WhatIf
   ```

## Design decisions

- Every check runs before the first change, so a typo can't leave a half-built user
- `-WhatIf` support on every change
- Offboarding blocks sign-in before revoking sessions, per Microsoft's guidance
- Every step is logged; passwords never are
- Least-privilege Graph scopes (listed below)

## Permissions

| Scope | Used for |
| --- | --- |
| User.ReadWrite.All | Create and update users, licenses, sessions |
| Group.ReadWrite.All | Add and remove group and team members |
| GroupMember.Read.All | Read a user's group memberships |
| Organization.Read.All | Read licenses and the default domain |

## What I'd add for production

- App-only sign-in with a certificate, run on a schedule from Azure Automation
- New hires read from an HR export (CSV)
- Temporary Access Pass instead of a temporary password
- Mailbox conversion and OneDrive handoff during offboarding

## What I learned

(Two or three sentences in your own words.)
