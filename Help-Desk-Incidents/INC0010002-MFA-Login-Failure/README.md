# INC0010002 - MFA Login Failure

## Overview

I simulated an employee having trouble getting signed in to their work account.
- Password is known
- No longer has access to their old phone
  - Cannot accept MFA requests. 

## 1. Receiving the Ticket

I reviewed the ticket, determined its priority, assigned it to the IT Service Desk, and changed the status to In Progress. 

![Incoming Ticket](screenshots/01-incident.png)

## 2. Troubleshooting
I located the employee's account in Microsoft Entra ID and reviewed their sign-in logs.
- Error code 500121, indicating a failure during the MFA verification process.
  
![Error](screenshots/02-MFA-error-log.png)

Attempted to review the employee's authentication methods
- Helpdesk Administrator account did not have the necessary permissions
  - Used Global Administrator account to assign the Authentication Administrator role to my Helpdesk Admin.

After signing back into my administrative account, I reviewed the employee's registered authentication methods and confirmed that Microsoft Authenticator was their only registered MFA method. Since the employee no longer had access to their old device, they were unable to complete the MFA verification process.

![Current Auth](screenshots/03-current-auth-methods.png)

## 3. Reregistration

- Navigated to the employee's authentication methods in Microsoft Entra ID
  - Selected Require re-register multifactor authentication.

This required the employee to register a new authentication method during their next sign-in, allowing them to configure Microsoft Authenticator on their new device.

![Reregister](screenshots/04-auth-reset.png)

## 4. Verifying the Fix

I checked the audit logs to confirm that the MFA registration was successful.

![Audit](screenshots/05-mfa-audit-log.png)

## 5. Resolving the Ticket

I returned to ServiceNow, documented my findings and marked the incident as resolved.

![Resolve](screenshots/06-resolution.png)

