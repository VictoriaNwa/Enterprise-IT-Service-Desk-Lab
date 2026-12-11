# INC0010002 - Shared Folder Access Failure

## Overview

I simulated a Finance employee experiencing issues accessing their department's shared network folder.
- Employee is a member of the Finance department.
- Previously had access to the shared folder.
- Now receives an error indicating insufficient permissions when attempting to access the folder.

## 1. Receiving the Ticket

I reviewed the ticket, determined its priority, assigned it to the IT Service Desk, and changed the status to In Progress. 

![Incoming Ticket](screenshots/01-incident.png)

## 2. Troubleshooting

I located the employee's account in Active Directory and reviewed their security group memberships.
- Confirmed that the employee was a member of the appropriate GG-Finance security group.

![Membership](screenshots/02-finance-group-membership.png)

I reproduced the reported issue by signing into Client1 using the employee's domain account and attempting to access the Finance shared folder.

![Error](screenshots/03-access-denied.png)

I then reviewed the folder's share and NTFS permissions on Windows Server.
- Confirmed that GG-Finance had the appropriate share permissions.

![Share Permissions](screenshots/04-finance-share-permissions.png)

- Identified that GG-Finance was missing from the folder's NTFS permissions.
  
![NTFS Permissions](screenshots/05-finance-ntfs-permissions.png)

## 3. Correcting Folder Permissions

Navigated to the Security tab within the Finance folder's properties.
- Added the GG-Finance security group.
- Granted Modify permissions instead of Full Control, following the principle of least privilege.

![Correction](screenshots/06-access-corrected.png)

## 4. Verifying the Fix

I returned to Client1 and successfully accessed the Finance shared folder using the employee's domain account.

![Access Granted](screenshots/07-access-granted.png)

## 5. Resolving the Ticket

I returned to ServiceNow, documented my findings and marked the incident as resolved.

![Resolve](screenshots/08-resolution.png)


