# INC0010004 - Account Locked

## Overview

I simulated an employee needing access back into their locked account after entering their password multiple times.

## 1. Receiving the Ticket

I reviewed the ticket, determined its priority, assigned it to the IT Service Desk, and changed the status to In Progress. 

![Incoming Ticket](screenshots/01-incident.png)

## 2. Troubleshooting

I located the employee's account in Active Directory and reviewed their account status.
- Confirmed that the employee account existed.
- Account was currently locked. 

![Proof](screenshots/02-locked-proof.png)

I then checked Windows Event Viewer's security logs to find the locked event.

![Proof](screenshots/03-locked-proof.png)

I also looked into the prior events to confirm why the account was locked. 
- The employee had entered multiple incorrect password attempts, which locked their account due to the lockout policy.
  
![Proof](screenshots/04-failed-password.png)

## 3. Unlocking the Account 

Navigated to the employee's properties in active directory and unlocked their account.
- Password was not reset.

![Correction](screenshots/05-unlocked.png)

## 4. Verifying the Fix

The employee was able to successfully log back in. 

![Access Granted](screenshots/06-sign-in.png)

## 5. Resolving the Ticket

I returned to ServiceNow, documented my findings and marked the incident as resolved.

![Resolve](screenshots/07-resolution.png)


