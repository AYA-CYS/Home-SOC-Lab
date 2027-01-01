# Part 2: Group Policy Management and Implementation

## Overview
This lab uses Group Policy Objects (GPOs) in an Active Directory domain (`corp.example.com`) to enforce a password policy and apply department-based restrictions.

**Environment:** Windows Server 2019 (Domain Controller), Windows 10 (domain client), Group Policy Management Console (GPMC).

## Summary

| Scope | GPO | Settings |
|---|---|---|
| Domain | Default Domain Policy | Minimum length 12, complexity enabled, history 5, maximum age 30 days |
| HR OU | HR Restrictions | Command Prompt and Control Panel blocked |
| Finance OU | Finance Policy | All removable storage access denied |
| IT OU | None | No departmental restrictions |

## 1. OU Structure
**1. Finance, HR and IT OUs in Group Policy Management**

![Finance, HR and IT OUs in Group Policy Management](screenshots/01-ou-structure/01-ou-structure.png)

## 2. Domain Password Policy
**1. Open Group Policy Management from Server Manager**

![Open Group Policy Management from Server Manager](screenshots/02-password-policy/01-open-gpmc.png)

**2. Domain tree in GPMC**

![Domain tree in GPMC](screenshots/02-password-policy/02-domain-tree.png)

**3. Edit the Default Domain Policy**

![Edit the Default Domain Policy](screenshots/02-password-policy/03-edit-default-domain-policy.png)

**4. Computer Configuration > Policies > Windows Settings**

![Computer Configuration > Policies > Windows Settings](screenshots/02-password-policy/04-windows-settings.png)

**5. Security Settings**

![Security Settings](screenshots/02-password-policy/05-security-settings.png)

**6. Account Policies**

![Account Policies](screenshots/02-password-policy/06-account-policies.png)

**7. Password Policy**

![Password Policy](screenshots/02-password-policy/07-password-policy.png)

**8. Values before the change**

![Values before the change](screenshots/02-password-policy/08-before.png)

**9. Minimum password length: 12**

![Minimum password length: 12](screenshots/02-password-policy/09-min-length.png)

**10. Enforce password history: 5**

![Enforce password history: 5](screenshots/02-password-policy/10-history.png)

**11. Maximum password age: 30 days**

![Maximum password age: 30 days](screenshots/02-password-policy/11-max-age.png)

**12. Values after the change**

![Values after the change](screenshots/02-password-policy/12-after.png)

## 3. HR Restrictions
Path: `User Configuration > Policies > Administrative Templates`

**1. Create a GPO linked to HR**

![Create a GPO linked to HR](screenshots/03-hr-restrictions/01-create-gpo.png)

**2. Name it HR Restrictions**

![Name it HR Restrictions](screenshots/03-hr-restrictions/02-gpo-name.png)

**3. Edit the GPO**

![Edit the GPO](screenshots/03-hr-restrictions/03-edit-gpo.png)

**4. User Configuration**

![User Configuration](screenshots/03-hr-restrictions/04-user-configuration.png)

**5. Policies**

![Policies](screenshots/03-hr-restrictions/05-policies.png)

**6. Administrative Templates**

![Administrative Templates](screenshots/03-hr-restrictions/06-admin-templates.png)

**7. System**

![System](screenshots/03-hr-restrictions/07-system.png)

**8. Prevent access to the command prompt**

![Prevent access to the command prompt](screenshots/03-hr-restrictions/08-cmd-setting.png)

**9. Edit the setting**

![Edit the setting](screenshots/03-hr-restrictions/09-cmd-edit.png)

**10. State before: Not configured**

![State before: Not configured](screenshots/03-hr-restrictions/10-cmd-before.png)

**11. Select Enabled**

![Select Enabled](screenshots/03-hr-restrictions/11-cmd-enable.png)

**12. State after: Enabled**

![State after: Enabled](screenshots/03-hr-restrictions/12-cmd-after.png)

**13. Control Panel settings**

![Control Panel settings](screenshots/03-hr-restrictions/13-control-panel.png)

**14. Edit Prohibit access to Control Panel and PC settings**

![Edit Prohibit access to Control Panel and PC settings](screenshots/03-hr-restrictions/14-control-panel-edit.png)

**15. Select Enabled**

![Select Enabled](screenshots/03-hr-restrictions/15-control-panel-enable.png)

**16. State after: Enabled**

![State after: Enabled](screenshots/03-hr-restrictions/16-control-panel-after.png)

## 4. Finance Policy
Path: `User Configuration > Policies > Administrative Templates > System > Removable Storage Access`

**1. Create a GPO linked to Finance**

![Create a GPO linked to Finance](screenshots/04-finance-policy/01-create-gpo.png)

**2. Name it Finance Policy**

![Name it Finance Policy](screenshots/04-finance-policy/02-gpo-name.png)

**3. Finance Policy linked to the Finance OU**

![Finance Policy linked to the Finance OU](screenshots/04-finance-policy/03-linked.png)

**4. Edit the GPO**

![Edit the GPO](screenshots/04-finance-policy/04-edit-gpo.png)

**5. User Configuration > Policies**

![User Configuration > Policies](screenshots/04-finance-policy/05-user-configuration.png)

**6. Administrative Templates > System**

![Administrative Templates > System](screenshots/04-finance-policy/06-admin-templates.png)

**7. Removable Storage Access**

![Removable Storage Access](screenshots/04-finance-policy/07-removable-storage.png)

**8. Edit All Removable Storage classes: Deny all access**

![Edit All Removable Storage classes: Deny all access](screenshots/04-finance-policy/08-deny-all-edit.png)

**9. Select Enabled**

![Select Enabled](screenshots/04-finance-policy/09-deny-all-enable.png)

**10. State after: Enabled**

![State after: Enabled](screenshots/04-finance-policy/10-deny-all-after.png)

## 5. Verification

### Password policy
**1. Password change screen on the Windows 10 client**

![Password change screen on the Windows 10 client](screenshots/05-verify-password/01-change-form.png)

**2. A password that does not meet the policy is rejected**

![A password that does not meet the policy is rejected](screenshots/05-verify-password/02-rejected.png)

**3. Entering a new password**

![Entering a new password](screenshots/05-verify-password/03-new-password.png)

**4. The password is changed**

![The password is changed](screenshots/05-verify-password/04-changed.png)

### HR restrictions
**1. Command Prompt is blocked for the HR user**

![Command Prompt is blocked for the HR user](screenshots/06-verify-hr/01-cmd-blocked.png)

**2. Opening Control Panel from search**

![Opening Control Panel from search](screenshots/06-verify-hr/02-control-panel-launch.png)

**3. The restriction message**

![The restriction message](screenshots/06-verify-hr/03-control-panel-blocked.png)

### Finance policy
**1. gpresult shows Finance Policy applied**

![gpresult shows Finance Policy applied](screenshots/07-verify-finance/01-gpresult.png)

### IT (no restrictions)
**1. Signed in as an IT user**

![Signed in as an IT user](screenshots/08-verify-it/01-signed-in-user.png)

**2. Command Prompt opens normally**

![Command Prompt opens normally](screenshots/08-verify-it/02-cmd-open.png)

**3. Control Panel opens normally**

![Control Panel opens normally](screenshots/08-verify-it/03-control-panel-open.png)
