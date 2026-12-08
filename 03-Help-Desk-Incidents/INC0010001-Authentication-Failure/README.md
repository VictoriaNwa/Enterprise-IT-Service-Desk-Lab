# INC0010001 - Unable to Sign In

## Overview

I simulated an employee having trouble signing into their work account and used ServiceNow and Microsoft Entra ID to investigate and resolve the issue.

## 1. Receiving the Ticket

The employee submitted a ticket stating that they were unable to sign into their work account.

![Ticket Submission](screenshots/01-incident-submission.webp)

I reviewed the ticket, determined its priority, assigned it to the IT Service Desk, and changed the status to In Progress.

![Incoming Ticket](screenshots/02-incoming-incident.webp)

## 2. Troubleshooting

I located the employee's account in Entra ID and attempted to review their sign-in logs.

My Helpdesk Administrator account did not have access to the logs, so I used the Global Administrator account to assign the Reports Reader role.

I reproduced the issue by entering an incorrect password and reviewed the failed sign-in attempts.

![Failed Sign-ins](screenshots/03-failed-sign-in-log.webp)

The logs showed error code 50126, indicating an invalid username or password.

![Error Analysis](screenshots/04-analysis.webp)

## 3. Password Reset

I reset the employee's password using the Helpdesk Administrator account.

![Password Reset](screenshots/04-reset-password.webp)

The employee was prompted to create a new password when signing in.

![Password Update](screenshots/05-update-password.webp)

## 4. Verifying the Fix

I reviewed the sign-in logs again to confirm that the employee was able to successfully sign in.

![Before and After](screenshots/06-before-and-after.webp)

I also checked the audit logs to confirm that the administrative password reset was successful.

![Audit Log](screenshots/07-admin-reset-confirmation.webp)

## 5. Resolving the Ticket

I returned to ServiceNow, documented my findings and marked the incident as resolved.

![Resolution Notes](screenshots/08-resolution-notes.webp)

![Resolved Ticket](screenshots/09-resolved.webp)

I then checked the ticket from the employee's perspective to confirm that the resolution was visible.

![Employee View](screenshots/10-employee-resolution.webp)
