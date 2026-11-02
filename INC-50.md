
# INC-050 — New Employee Onboarding: Active Directory and Microsoft Entra ID

**Category:** Identity and Access Management (IAM)  
**Subcategory:** User Provisioning / Hybrid Identity  
**Environment:** Windows Server 2022, Active Directory Domain Services, Microsoft Entra ID, Entra Connect Sync, PowerShell  
**Priority:** Medium — Simulated Service Request  
**Status:** Resolved — Core Hybrid Identity Provisioning  
**Date:** November 2, 2026

---

## 1. Ticket Summary

### Request

A new employee, Taylor Morgan, is joining the Sales department as a Sales Associate.

IT has been requested to provision an Active Directory account, assign appropriate departmental group membership, and ensure that the new identity is available in Microsoft Entra ID.

### Employee Information

| Attribute | Value |
|---|---|
| Employee | Taylor Morgan |
| Username | `tmorgan` |
| Department | Sales |
| Job Title | Sales Associate |
| AD Domain | `aden.local` |
| Organizational Unit | `OU=Users,OU=USA,DC=aden,DC=local` |
| Security Group | `AD-Local-Sales` |
| Cloud UPN | `tmorgan@adensvaygmail.onmicrosoft.com` |

**Scope:** This exercise focuses on hybrid identity provisioning. Microsoft 365 licensing, workstation deployment, MFA enrollment, and first-day sign-in were not completed.

---

## 2. Lab Environment

The environment consists of:

- Windows Server 2022 domain controller running AD DS
- On-premises domain: `aden.local`
- Organizational units organized by geographic region and object type
- Existing Sales security group
- Microsoft Entra tenant
- Microsoft Entra Connect Sync
- PowerShell Active Directory and ADSync modules

The goal was to simulate an IT technician responding to an approved new-hire provisioning request.

---

## 3. Initial Assessment

Before creating the user, I reviewed the existing Active Directory structure and searched for the required departmental group.

### Identify Available Organizational Units

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name,DistinguishedName
```

The intended destination was:

```text
OU=Users,OU=USA,DC=aden,DC=local
```

### Locate the Sales Group

```powershell
Get-ADGroup -Filter 'Name -like "*Sales*"' |
    Select-Object Name,GroupScope,DistinguishedName
```

The existing group was identified as:

```text
CN=AD-Local-Sales,OU=Users,OU=USA,DC=aden,DC=local
```

The group scope was Global.

### Check for an Existing Account

```powershell
Get-ADUser -Filter 'SamAccountName -eq "tmorgan"' |
    Select-Object Name,SamAccountName
```

No existing account was returned.

This helped avoid creating a duplicate username.

---

## 4. User Account Provisioning

Created the new employee account with PowerShell.

```powershell
$password = Read-Host "Enter temporary password for tmorgan" -AsSecureString

New-ADUser `
    -Name "Taylor Morgan" `
    -GivenName "Taylor" `
    -Surname "Morgan" `
    -SamAccountName "tmorgan" `
    -UserPrincipalName "tmorgan@aden.local" `
    -Path "OU=Users,OU=USA,DC=aden,DC=local" `
    -Department "Sales" `
    -Title "Sales Associate" `
    -AccountPassword $password `
    -Enabled $true `
    -ChangePasswordAtLogon $true
```

### Configuration Decisions

- **Username:** Used a consistent first-initial/last-name convention.
- **OU placement:** Placed the user within the USA Users OU.
- **Department and title:** Populated directory attributes used for identification and administration.
- **Account status:** Enabled the account.
- **Password:** Entered interactively as a SecureString rather than embedding it in the script.
- **Password change:** Configured the account to require a password change at next logon.

**Security note:** Temporary passwords should never be stored in tickets, scripts, screenshots, or public GitHub repositories.

---

## 5. Departmental Security Group Assignment

Attempted to assign the employee to the Sales security group:

```powershell
Add-ADGroupMember `
    -Identity "AD-Local-Sales" `
    -Members "tmorgan"
```

### Error Encountered

```text
Cannot find an object with identity: 'AD-Local-Sales'
under: 'DC=aden,DC=local'.
```

### Investigation

The group had previously been located using `Get-ADGroup -Filter`.

However, the value supplied to `-Identity` was not successfully resolved by `Add-ADGroupMember`.

A group's `Name` attribute is not necessarily identical to its `sAMAccountName`.

### Resolution

Used the group's full Distinguished Name:

```powershell
Add-ADGroupMember `
    -Identity "CN=AD-Local-Sales,OU=Users,OU=USA,DC=aden,DC=local" `
    -Members "tmorgan"
```

The command completed without an error.

### Verification

```powershell
Get-ADGroupMember `
    -Identity "CN=AD-Local-Sales,OU=Users,OU=USA,DC=aden,DC=local" |
    Where-Object SamAccountName -eq "tmorgan" |
    Select-Object Name,SamAccountName
```

Output:

```text
Name          SamAccountName
----          --------------
Taylor Morgan tmorgan
```

**Result:** Sales group membership was verified successfully.

---

## 6. Verify Active Directory Account Attributes

Queried the account using:

```powershell
Get-ADUser -Identity "tmorgan" `
    -Properties Enabled,Department,Title,UserPrincipalName,PasswordLastSet,PasswordExpired |
    Format-List Name,SamAccountName,Enabled,Department,Title,UserPrincipalName,PasswordLastSet,PasswordExpired
```

### Observed Output

```text
Name              : Taylor Morgan
SamAccountName    : tmorgan
Enabled           : True
Department        : Sales
Title             : Sales Associate
UserPrincipalName : tmorgan@aden.local
PasswordLastSet   :
PasswordExpired   : True
```

The account was enabled and the expected department and title attributes were present.

The password state was consistent with the configured requirement to change the password at next logon, although an interactive password change was not tested.

### Additional Password Policy Checks

```powershell
Get-ADUser "tmorgan" `
    -Properties PasswordNotRequired,PasswordNeverExpires |
    Select-Object Name,PasswordNotRequired,PasswordNeverExpires
```

Output:

```text
Name          PasswordNotRequired PasswordNeverExpires
----          ------------------- --------------------
Taylor Morgan               False                False
```

**Result:** The account was not configured to permit a blank password and was not exempted from password expiration.

These flags do not independently verify password strength or successful authentication.

---

## 7. Configure the Cloud User Principal Name

The initial user account was created with the UPN:

```text
tmorgan@aden.local
```

Because `aden.local` is an internal Active Directory namespace, I checked an existing hybrid user to identify the cloud UPN suffix used by the tenant.

### Identify the Existing UPN Convention

```powershell
Get-ADUser jsmith -Properties UserPrincipalName |
    Select-Object Name,UserPrincipalName
```

Output:

```text
Name       UserPrincipalName
----       -----------------
John Smith jsmith@adensvaygmail.onmicrosoft.com
```

### Update Taylor's UPN

```powershell
Set-ADUser `
    -Identity "tmorgan" `
    -UserPrincipalName "tmorgan@adensvaygmail.onmicrosoft.com"
```

### Verify the Change

```powershell
Get-ADUser tmorgan -Properties UserPrincipalName |
    Select-Object Name,UserPrincipalName
```

Output:

```text
Name          UserPrincipalName
----          -----------------
Taylor Morgan tmorgan@adensvaygmail.onmicrosoft.com
```

**Result:** The on-premises account was updated to use the intended cloud UPN.

### Lesson Learned

Hybrid identity deployments require attention to UPN suffixes.

Internal AD domains such as `.local` may not be valid cloud sign-in domains. Administrators should use a verified domain and follow the organization's established identity naming convention.

---

## 8. Trigger Microsoft Entra Connect Synchronization

After updating the UPN, initiated a delta synchronization.

```powershell
Import-Module ADSync

Start-ADSyncSyncCycle -PolicyType Delta
```

Output:

```text
Result
------
Success
```

### Explanation

A delta sync processes eligible changes since the previous synchronization cycle.

It is generally more efficient than initiating a full initial synchronization for routine account updates.

**Important:** The `Success` response indicates that the synchronization cycle was initiated successfully. It does not independently prove that an individual user object was successfully exported to Entra ID.

These commands apply to Microsoft Entra Connect Sync, not the separate Microsoft Entra Cloud Sync provisioning agent.

---

## 9. Verify User in Microsoft Entra ID

Opened the Microsoft Entra admin center:

https://entra.microsoft.com

Navigated to:

**Entra ID → Users → All users**

Searched for Taylor Morgan.

### Observed Cloud User Details

| Property | Observed Value |
|---|---|
| Display Name | Taylor Morgan |
| UPN | `tmorgan@adensvaygmail.onmicrosoft.com` |
| User Type | Member |
| Account Present in Entra | Yes |
| Group Memberships | 1 |
| Assigned Applications | 0 |
| Assigned Directory Roles | 0 |
| Assigned Licenses | 0 |

The user appeared in Entra ID with the expected display name and UPN.

### Verification Limitations

The Entra screenshot confirmed the presence of the user but did not show the on-premises synchronization source attribute.

The cloud group membership was not individually inspected to confirm its name or origin.

No cloud sign-in test was performed.

**Result:** The intended user was present in Entra ID following the provisioning and synchronization steps. Further verification of the synchronization source would strengthen the audit record.

---

## 10. Final Validation

| Check | Result |
|---|---|
| No pre-existing `tmorgan` account found | Passed |
| AD user created | Passed |
| Correct department | Passed |
| Correct job title | Passed |
| Account enabled | Passed |
| Sales AD group membership | Passed |
| Cloud UPN configured | Passed |
| Delta sync initiated successfully | Passed |
| Matching user found in Entra | Passed |
| On-premises sync source explicitly checked | Not verified |
| Microsoft 365 license assigned | Not performed |
| Mailbox provisioning | Not performed |
| MFA registration | Not performed |
| Endpoint enrollment | Not performed |
| First-day sign-in | Not performed |

---

## 11. Production Onboarding Considerations

This lab demonstrated the core identity-provisioning portion of onboarding. In a production environment, additional controls would be required.

### A. Request Intake and Authorization

- Confirm an approved HR or hiring-manager request.
- Verify the employee's legal name and unique employee identifier.
- Confirm start date, manager, department, location, and employment type.
- Determine the required access profile.
- Record approval for privileged or sensitive access.

### B. Identity and Access Provisioning

- Follow account naming standards.
- Validate that the username and UPN are unique.
- Create or activate the directory account.
- Assign the appropriate OU and role-based groups.
- Apply least-privilege access.
- Verify synchronization to Entra ID.
- Avoid copying all permissions from another employee without review.

### C. Microsoft 365 and Application Access

- Assign approved Microsoft 365 licenses.
- Verify Exchange Online mailbox provisioning when required.
- Configure Teams, SharePoint, and OneDrive access.
- Assign approved line-of-business applications.
- Configure or verify required MFA and Conditional Access policies.
- Test that the employee can access authorized resources.

### D. Endpoint Provisioning

- Assign an approved workstation.
- Record asset tag and device ownership.
- Enroll the device in Intune or another management platform.
- Apply security baselines and compliance policies.
- Deploy required applications.
- Confirm disk encryption, endpoint protection, and patch status.
- Test VPN, Wi-Fi, printing, and required internal services.

### E. Credential Handoff and First-Day Support

- Deliver initial credentials through an approved secure channel.
- Provide MFA enrollment instructions.
- Verify first sign-in and password-change behavior.
- Confirm access to email, applications, and shared resources.
- Provide help desk contact information.

### F. Documentation and Ticket Closure

- Record the request and approval references.
- Document the account and device identifiers.
- Record group and license assignments.
- Capture verification results.
- Record outstanding work or dependencies.
- Close the request only when the agreed scope is complete.

---

## 12. Troubleshooting Lessons Learned

### Lesson 1 — Name Resolution Matters in AD

`Get-ADGroup -Filter` can locate a group by its `Name` attribute, while `Add-ADGroupMember -Identity` expects a supported identifier such as a Distinguished Name or `sAMAccountName`.

Using the full DN resolved the group lookup issue.

### Lesson 2 — Hybrid Identity Requires Consistent UPNs

The initial internal UPN was not the intended cloud sign-in identity.

Checking a known existing user provided a reference for the tenant's UPN convention.

### Lesson 3 — Command Success Is Not End-to-End Verification

A successful `New-ADUser` or `Start-ADSyncSyncCycle` command does not prove that the entire onboarding process succeeded.

Verification should occur at each stage:

1. Confirm the AD object exists.
2. Confirm attributes and group memberships.
3. Confirm the intended cloud identity exists.
4. Confirm licensing and application access where in scope.
5. Confirm actual authentication and access when required.

### Lesson 4 — Separate Identity Provisioning from Full Onboarding

Creating an AD account is only one component of a larger employee lifecycle.

Complete onboarding also includes approvals, security controls, application access, endpoint provisioning, user handoff, and documentation.

---

## 13. Resolution Summary

Created an on-premises Active Directory account for Taylor Morgan, assigned the employee to the USA Users OU, populated department and title attributes, and added the account to the Sales security group.

Resolved a group identity lookup error by using the group's full Distinguished Name.

Updated the user principal name to the tenant's cloud domain, initiated an Entra Connect delta synchronization, and verified that the corresponding user appeared in Microsoft Entra ID.

**Final Status:** Resolved — Core hybrid identity provisioning completed.

**Outstanding / Out of Scope:** Microsoft 365 licensing, MFA enrollment, workstation provisioning, first-day authentication testing, and explicit confirmation of the on-premises synchronization source.

---

## 14. Skills Practiced

- Active Directory user account creation
- Organizational Unit administration
- Security group membership management
- PowerShell Active Directory module
- Distinguished Name troubleshooting
- User Principal Name configuration
- Microsoft Entra hybrid identity
- Microsoft Entra Connect delta synchronization
- Directory attribute verification
- Identity and Access Management fundamentals
- IT service request documentation

---

## 15. Future Improvements — V3

Expand this exercise into an automated Joiner–Mover–Leaver (JML) workflow.

Potential improvements:

- CSV-driven bulk onboarding
- Reusable PowerShell provisioning functions
- Input validation and duplicate detection
- Group assignment based on department or role
- Structured error handling and logging
- Microsoft Graph-based cloud verification
- Microsoft 365 license assignment
- Intune / Windows Autopilot endpoint provisioning
- MFA and Conditional Access verification
- Employee transfer and access modification
- Employee offboarding and access revocation
- Approval and audit trail simulation

The objective is to move from manually executing provisioning commands toward a repeatable, auditable, and least-privilege identity lifecycle.

---

**Lab Outcome:** INC-050 completed as the final core provisioning exercise of Homelab V2.
