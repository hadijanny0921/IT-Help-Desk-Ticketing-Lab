
# IT Help Desk Ticketing & Incident Management Lab

## Project Overview

As a cybersecurity and information assurance student, I wanted
to gain more hands-on experience with IT support, system
administration, and technical troubleshooting outside of my
college coursework.

I built a simulated IT help desk environment using osTicket
on Windows 11. My goal was to understand how IT departments
manage support requests, prioritize incidents, assign
permissions, troubleshoot technical issues, and escalate
tickets between different levels of support.

Throughout this project, I configured the help desk from
scratch and worked through three simulated support incidents
involving printer troubleshooting, network connectivity,
and Windows account administration.

## Technologies Used

- Windows 11
- osTicket v1.18.5
- XAMPP
- Apache
- PHP 8.4
- MariaDB / MySQL
- phpMyAdmin
- Windows Command Prompt
- Windows Services
- TCP/IP, DNS, and DHCP

## Project Accomplishments

| Configuration | Quantity |
|---|---:|
| IT Support Departments | 3 |
| Custom Access Control Roles | 3 |
| Technician Accounts | 3 |
| SLA Policies | 4 |
| Custom Help Topics | 7 |
| Simulated Support Incidents | 3 |
| Ticket Escalations | 2 |

## 1. Installation and Configuration

I started by installing XAMPP and configuring Apache and
MariaDB to host osTicket locally on my Windows 11 computer.

I created a dedicated database through phpMyAdmin and
configured a separate database account rather than using
the root administrator account. This allowed me to practice
the principle of least privilege.

During installation, I encountered missing PHP extensions.
I resolved this by modifying the php.ini configuration
file and enabling GD, Intl, and Zend OPcache.

After successfully installing osTicket, I removed the setup
directory and marked the configuration file as read-only
to prevent accidental modifications.

### PHP Configuration

![PHP Configuration](01-Installation/06-PHP-Configuration.png)

### Successful Installation

![osTicket Installation](01-Installation/07-Installation-Success.png)

## 2. Help Desk Administration

### Support Departments

I created three departments to simulate a multi-tier IT
support environment.

| Department | Responsibilities |
|---|---|
| Tier 1 - IT Support | Hardware, printers, software, and general technical support |
| Tier 2 - Network Support | Network connectivity, DNS, and TCP/IP troubleshooting |
| Tier 3 - System Administration | User accounts, authentication, and system permissions |

![Support Departments](02-Help-Desk-Configuration/01-Support-Departments.png)

### Roles and Permissions

I configured three custom roles to practice role-based
access control (RBAC).

Each support tier received different permissions based on
its responsibilities. Higher-level technicians received
additional ticket management permissions, while ticket
deletion was restricted across all three custom roles.

I also created three fictional technician accounts and
assigned each technician to the appropriate department
and role.

![RBAC Roles](02-Help-Desk-Configuration/02-RBAC-Roles.png)

![Agent Accounts](02-Help-Desk-Configuration/03-Agent-Provisioning.png)

### Service-Level Agreements (SLAs)

I created four custom SLA policies to establish different
resolution targets based on the urgency of an incident.

| Priority | Resolution Target |
|---|---|
| Critical | 1 Hour |
| High | 4 Hours |
| Medium | 8 Hours |
| Low | 24 Hours |

![SLA Policies](02-Help-Desk-Configuration/04-SLA-Policies.png)

### Help Topics and Ticket Routing

I configured seven help topics to categorize incoming
support requests and route them to the appropriate
departments.

- Hardware Failure
- Printer Issues
- Software Issues
- Network Connectivity
- Password & Account Issues
- System Outage
- General IT Request

Each topic was configured with a department, priority,
and SLA policy.

![Ticket Routing](02-Help-Desk-Configuration/05-Automatic-Ticket-Routing.png)

## 3. Tier 1 - Printer Troubleshooting

**Ticket #608213**

### Reported Issue

An employee reported that their print jobs were stuck
in the print queue and that restarting their workstation
and printer did not resolve the issue.

### Troubleshooting Process

I performed the following troubleshooting steps:

1. Opened Windows Services using services.msc.
2. Inspected the Print Spooler service.
3. Verified that the service was running automatically.
4. Stopped and restarted the Print Spooler service.
5. Reviewed Windows printer settings and the print queue.
6. Performed a test print using Microsoft Print to PDF.
7. Documented my findings in osTicket.

![Print Spooler](03-Tier-1-Printer-Troubleshooting/03-Print-Spooler-Diagnostics.png)

![Test Print](03-Tier-1-Printer-Troubleshooting/05-Successful-Test-Print.png)

### Results

The virtual printer successfully processed a one-page
test document. I documented the troubleshooting steps,
attached supporting screenshots, and closed the simulated
support ticket.

Although the original printer malfunction was not
reproduced, this exercise helped me practice Windows
service administration and printer diagnostics.

A physical network printer was not tested.

![Ticket Documentation](03-Tier-1-Printer-Troubleshooting/06-Troubleshooting-Documentation.png)

## 4. Tier 2 - Network Connectivity Troubleshooting

**Ticket #853649**

### Reported Issue

An employee reported being connected to the network
but unable to access websites or internal resources.

### Initial Troubleshooting

I started by checking the workstation's IP configuration,
external connectivity, and DNS resolution using Windows
Command Prompt.

```cmd
ipconfig /all
ping 8.8.8.8
nslookup google.com
```

These commands allowed me to review the workstation's
IP address, default gateway, DHCP configuration, DNS
settings, and external network connectivity.

![Connectivity Test](04-Tier-2-Network-Troubleshooting/02-Connectivity-Test.png)

### Ticket Escalation

After completing the initial diagnostics, I practiced
escalating the incident from Tier 1 to Tier 2.

I changed the ticket priority from Low to High,
updated its classification, transferred it to Network
Support, and reassigned it to the Tier 2 technician.

![Ticket Escalation](04-Tier-2-Network-Troubleshooting/05-Ticket-Escalation.png)

### Advanced Network Troubleshooting

As the Tier 2 technician, I performed additional
diagnostics using the following commands:

```cmd
ping <default-gateway>
tracert 8.8.8.8
route print
```

I inspected the local gateway connection, network hops,
and Windows routing tables to check for potential
connectivity or routing problems.

![Advanced Diagnostics](04-Tier-2-Network-Troubleshooting/07-Advanced-Network-Diagnostics.png)

### Results

- External connectivity was successful.
- Packet loss was 0%.
- Average external latency was approximately 11 ms.
- DNS resolution was successful.
- Traceroute completed successfully.
- The IPv4 default route was correctly configured.

The reported network failure was not reproduced on my
lab workstation. However, this exercise gave me experience
using networking commands, interpreting diagnostic results,
documenting findings, and escalating support incidents.

Internal company resources were not available for testing.

![Network Documentation](04-Tier-2-Network-Troubleshooting/09-Troubleshooting-Documentation.png)

## 5. Tier 3 - Windows Account Administration

**Ticket #834415**

### Reported Issue

An employee reported being unable to log in to their
Windows 11 workstation.

I escalated the ticket from Tier 1 to Tier 3 System
Administration to practice account management and
authentication troubleshooting.

### Account Diagnostics

I created a separate local Windows account named EmilyLab
so I could perform troubleshooting without modifying
my personal Windows account.

I inspected the account using:

```cmd
net user EmilyLab
```

During this process, I noticed that the account was not
configured to require a password.

![Initial Account Configuration](05-Tier-3-Account-Administration/03-Initial-Account-Diagnostics.png)

### Password Reset and Configuration

I reset the test account's password and enabled the
password requirement using an administrator Command
Prompt.

```cmd
net user EmilyLab *
net user EmilyLab /passwordreq:yes
net user EmilyLab
```

I verified that the changes were successful and that
the account remained a standard user.

![Password Reset](05-Tier-3-Account-Administration/04-Password-Reset-and-Remediation.png)

### Authentication Testing

I tested the new credentials without signing out of
my personal Windows account.

```cmd
runas /user:%COMPUTERNAME%\EmilyLab cmd.exe
whoami
whoami /groups
```

I initially encountered a password acquisition error
when using the runas command. After reopening Command
Prompt, using the computer-qualified username, and
entering the password manually, I successfully
authenticated as the test user.

I then verified the account identity and group memberships
to confirm that it did not have administrator privileges.

![Authentication Verification](05-Tier-3-Account-Administration/05-Authentication-and-Permission-Verification.png)

### Results

- Successfully reset the test account password.
- Enabled the password requirement.
- Verified successful local authentication.
- Confirmed standard user permissions.
- Documented the troubleshooting process.
- Closed the support ticket.
- Removed the temporary Windows account after testing.

This exercise helped me understand local Windows account
administration, authentication, access control, and the
importance of least privilege.

Active Directory and full desktop sign-in were not tested.

![Account Troubleshooting Documentation](05-Tier-3-Account-Administration/06-Troubleshooting-Documentation.png)

## 6. Challenges I Encountered

One of the most useful parts of this project was
troubleshooting problems that occurred while building
and configuring the lab.

| Challenge | How I Addressed It |
|---|---|
| Missing PHP extensions | Modified php.ini and restarted Apache to enable the required configuration changes. |
| Departments missing from the agent assignment dropdown | Investigated department visibility settings and changed the affected departments from Private to Public. |
| Incorrect technician department assignments | Reviewed agent access settings and corrected the department and role assignments. |
| osTicket session timeout | Started a fresh browser session and successfully authenticated again. |
| Windows runas authentication error | Retried authentication using the computer-qualified username and manual password entry. |
| Password requirement disabled | Enabled the password requirement and verified the updated account configuration. |

Working through these issues helped me become more
comfortable investigating configuration problems,
testing possible solutions, and verifying that changes
were successful.

## 7. Skills I Developed

### IT Support

- End-user technical support
- Hardware and software troubleshooting
- Windows service administration
- Printer diagnostics
- Technical documentation

### Networking

- TCP/IP configuration
- DNS and DHCP diagnostics
- Network connectivity testing
- Traceroute analysis
- Routing table inspection

### Cybersecurity and System Administration

- Role-Based Access Control (RBAC)
- Identity and Access Management (IAM)
- Principle of Least Privilege (PoLP)
- Database access control
- Basic application hardening
- Windows account provisioning
- Password resets and authentication
- Account deprovisioning

### IT Service Management

- Ticket lifecycle management
- Incident categorization
- Ticket prioritization
- SLA configuration
- Ticket routing and escalation
- Technician reassignment
- Incident documentation and closure

## What I Learned

Completing this project gave me a better understanding
of how IT help desks operate and how technical support
teams manage incidents from submission to resolution.

I was able to apply concepts from my cybersecurity
coursework in a practical environment, particularly
network troubleshooting, access control, authentication,
and least privilege.

This project also helped me build on my existing
technical support experience by introducing me to
structured ticket management, SLAs, incident escalation,
and technical documentation.

I plan to continue developing my skills in IT support,
networking, system administration, and cybersecurity
through additional hands-on projects.

## Lab Environment

This project was completed in a controlled local lab
environment using fictional employees and simulated
support incidents. The installation, configuration,
technical diagnostics, and Windows account administration
exercises were performed on my Windows 11 workstation.

No production systems or real employee records were used.
