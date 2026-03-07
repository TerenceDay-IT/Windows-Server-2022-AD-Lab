Full-Stack Windows Enterprise & Network Infrastructure Lab

📌 Overview This repository documents the ground-up build of a virtualized Enterprise network. The project covers the entire lifecycle: Virtual Hardware Provisioning, Network Layer Configuration, Identity Management, Security Hardening, and Disaster Recovery.

🛠️ Phase 1: Virtual Environment & Network Layer
Before installing services, the foundational networking was established to ensure communication between nodes.

Host Environment: VMware / VirtualBox using a "Host-Only" or "Internal" virtual switch to isolate the lab from the public internet.

Static IP Addressing: * DC-01 (Server): Assigned 192.168.1.1 | Subnet 255.255.255.0 | DNS 127.0.0.1.

WIN11-CL01 (Client): Assigned 192.168.1.10 | Gateway 192.168.1.1 | DNS 192.168.1.1.

Firewall Hardening: Identified and resolved "Request Timed Out" errors by enabling ICMPv4-In rules in Windows Defender Firewall to allow diagnostic Pings between nodes.

🏗️ Phase 2: Active Directory Domain Services (AD DS)
Forest Deployment: Promoted DC-01 to a Domain Controller for the YourDomain.local root forest.

DNS Configuration: Established Forward Lookup Zones to allow the Windows 11 Client to join the domain via its hostname.

Domain Join: Successfully joined the Windows 11 workstation to the domain, moving it from a "Workgroup" to a managed enterprise asset.

👥 Phase 3: Identity & File Server Architecture
OU Design: Created the "Employees" Organizational Unit (OU). This architectural choice allows for granular policy application, separating "Regular Staff" from "Domain Admins."

User Provisioning: Created Tony and Jane with standardized naming conventions.

File Server Setup: * Created C:\CompanyFiles on the Server.

Configured SMB Sharing and NTFS Permissions (Security tab) to allow the "Domain Users" group Read/Write access.

🔐 Phase 4: Group Policy Objects (GPO) & Security
Applied the Principle of Least Privilege (PoLP) to secure the environment.

Automated Drive Mapping: Created a GPO linked to the Employees OU to map the Z: Drive automatically using the UNC path \\DC-01\CompanyFiles.

Endpoint Hardening: * Disabled Command Prompt: Prevented users from running scripts or network discovery commands.

Disabled Registry Editor: Prevented unauthorized changes to the Windows OS kernel and software settings.

GPUpdate Verification: Forced policy updates using gpupdate /force on the client to confirm immediate enforcement.

Legal Acknowledgment Banner: Implemented a Logon Message GPO using Interactive logon: Message text for users attempting to log on.

The Goal: To ensure every user acknowledges the company’s "Acceptable Use Policy" before gaining access to the desktop.

The Result: A full-screen security warning appears on the Windows 11 client before the password prompt.

The "Troubleshooting" Note for the Login Warning

Note on Replication: After configuring the Logon Banner GPO, I noticed it didn't appear immediately. I performed a gpupdate /force and a full restart of the Windows 11 client. This is because "Interactive Logon" policies are processed during the boot-up/login phase, not while a user is already active.

💾 Phase 5: Disaster Recovery (DR)
Windows Server Backup: Installed the feature via Server Manager.

Redundant Backup Repository: Created a secondary "Landing Zone" folder and configured a Network-Based Backup to simulate off-site storage.

Restoration Drill: * Simulated Data Loss: Deleted critical files from the Company Files share.

Recovery: Successfully used the Windows Recovery Wizard to restore files to their original location, verifying a 100% data success rate.

📈 Technical Skills Demonstrated

Category                  Skills
Networking                "IPv4 Subnetting, DNS Resolution, ICMP/Firewall Management"
Administration            "Active Directory (AD DS), OU Hierarchy, User/Group Management"
Security                  "Group Policy (GPO), Principle of Least Privilege (PoLP), NTFS Permissions"
Storage                   "SMB Shares, UNC Paths, Data Redundancy, Recovery Procedures"

