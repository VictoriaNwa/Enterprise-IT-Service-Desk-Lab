# INC0010004 - Ethernet Connectivity Issue

## Overview

I simulated an employee that had lost connection to the company network. Other employees' workstations connected to the network with no issues.

## 1. Receiving the Ticket

I reviewed the ticket, determined its priority, assigned it to the IT Service Desk, and changed the status to In Progress. 

![Incoming Ticket](screenshots/01-incident.png)

## 2. Troubleshooting

Initially checked the ethernet cable at the employee's workstation. Cable was securely connected. 
I then checked the network adapters on the employee workstation.
- Adapters are fine (including Internet network adapter)

![Proof](screenshots/02-network-adapters.png)

I then ran ipconfig /all on the employee's workstation to check network configurations. 
- IPv4 address began with 169.254, indicating an APIPA address.
  - Failed to grab an address through the DHCP server.

![Proof](screenshots/03-wrong-address.png)

## 3. Renewing the IP

Ran ipconfig /release and /renew in an attempt to have the DHCP assign a new address with the scope, but it failed. 

![Proof](screenshots/04-renew-error.png)

Checked if the DHCP client was running on the employee workstation. 
- Client is Running
  
![Proof](screenshots/05-dhcp-running.png)

Checked the DHCP Manager on domain controller.
- DHCP address pool still has available leases.

![Proof](screenshots/06-available-ip.png)

Checked the DHCP Manager on domain controller.
- DHCP deny filter includes the employee workstation's MAC address.

![Proof](screenshots/07-dhcp-deny.png)

Upon authorization, wiped out the deny filter. 

![Proof](screenshots/08-delete-deny.png)

Ran ipconfig /renew on the employee workstation to assign it a new IP. 

![Proof](screenshots/09-renew-ip.png)

## 4. Verifying the Fix

Verified network connectivity and DNS resolution using ping and nslookup. Network connectivity was successfully restored.

![Verify](screenshots/10-check.png)

## 5. Resolving the Ticket

I returned to ServiceNow, documented my findings and marked the incident as resolved.


